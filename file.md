//NewEvaluation.tsx
import { Component, useEffect, useMemo, useRef, useState, type ErrorInfo, type ReactNode } from 'react';
import { useNavigate } from 'react-router-dom';
import {
  ChevronLeft,
  ChevronRight,
  Check,
  Minus,
  Timer,
  RotateCw,
  Cpu,
  Bot,
  Database,
  Tag,
  LayoutGrid,
  Gavel,
  Layers,
  Loader2,
  Waypoints,
  Lightbulb,
  Plus,
  Upload,
  FileText,
  HeartPulse,
  ShieldCheck,
  ShieldAlert,
  RefreshCw,
  Search,
  X,
  AlertTriangle,
  Info,
  Image as ImageIcon,
  type LucideIcon,
} from 'lucide-react';
import { useAppDispatch, useAppSelector } from '../../hooks/redux';
import { fetchProviders } from '../../store/slices/providersSlice';
import { fetchModels, checkModelHealth } from '../../store/slices/modelsSlice';
import { fetchDatasets, uploadDataset, resetUploadStatus } from '../../store/slices/datasetsSlice';
import { SUPPORTED_UPLOAD_EXTENSIONS } from '../../api/endpoints/datasets';
// `evaluationsApi.previewDataset` — GET /datasets/{id}/preview?limit={limit} —
// is a thin, one-off read used only by the Test Suite preview slider below.
// It lives in the evaluations API module (not datasets) and is called
// directly rather than round-tripped through Redux.
import { evaluationsApi } from '../../api/endpoints/evaluations';
import { fetchMetrics } from '../../store/slices/metricsSlice';
import {
  launchEvaluation,
  runAgentBenchmark,
  runAgentBenchmarkMulti,
  runAgentHarness,
  setDraft,
  setDraftType,
  setLaunching,
  setLaunchError,
} from '../../store/slices/evaluationsSlice';
// Document-agent harness (Workstream 2) — agent catalog + use-case list.
// The categories/launch calls themselves go through evaluationsApi.
import { HARNESS_AGENTS, HARNESS_USE_CASES, STATIC_HARNESS_SUITES } from '../../api/harnessConfig';
import type {
  CreateEvaluationRequest,
  EvaluationDraft,
  DatasetPreviewResponse,
  CustomMetric,
  ModelRetryConfig,
  Model,
  Dataset,
  HarnessAdapterId,
  HarborMetric,
} from '../../types';
import styles from './NewEvaluation.module.scss';

// ─────────────────────────────────────────────────────────────────────────
// This component is built against the REAL evaluationsSlice draft shape:
//   { name, type, providers, models, dataset, subgroup, runSamplesMode,
//     runSamples, metrics, judgeModelId, agentFramework }
// `type` is lowercase: 'model' | 'agent' | 'rag' | null.
// setDraftType(type) — clears metrics, and clears agentFramework unless
// type === 'agent' (handled in the slice itself).
// runSamplesMode is 'custom' (default) or 'full' — see runSamplesControl
// below and the `launch` function for how 'full' maps to run_samples: 0.
//
// Other slice assumptions this component depends on:
//
// providersSlice / modelsSlice / datasetsSlice / metricsSlice — lazy fetch:
//   - fetchProviders() is dispatched once, the first time Step 2 is opened.
//   - fetchModels() is dispatched once, the first time Step 3 is opened.
//   - fetchDatasets(type) is dispatched the first time Step 4 is opened for
//     a given dataset type/framework combination.
//   - fetchMetrics({ evalType, useCodeExecution }) — normally GET /metrics?
//     eval_type={type}, dispatched the first time Step 5 is opened for a
//     given draft.type/dataset combination. When eval_type is 'model' and
//     the selected Test Suite dataset's name is 'Livecodebench_code_generation_lite'
//     or 'MdEval' (see CODE_EXECUTION_DATASET_NAMES), useCodeExecution is
//     true and it calls GET /code-execution-metrics instead — same
//     response shape.
//     Response: { eval_type, metrics: string[], all_metrics: string[] }.
//     Only `all_metrics` is consumed (see metricsCatalog below).
//   - None of the above fire on mount or the instant their prerequisite
//     (e.g. draft.type) is set — only on actually navigating to the step.
//     Each step's "refresh" button bypasses this and calls the thunk
//     directly, any time it's clicked.
//
// modelsSlice — health checks:
//   - checkModelHealth(modelId: string) — GET /models/health/{model_id}
//     Response: { success, message, model_id, response }
//   - state.models.healthById: Record<string, 'idle'|'loading'|'success'|'failed'>
//   - Run automatically for every model in the current provider selection
//     once Step 3's model list is available, but through a small queue
//     (HEALTH_CONCURRENCY at a time, selected and on-screen models first —
//     see the health-check queue below) rather than all at once, so a long
//     model list doesn't flood the network or freeze the page. A model
//     can't be selected until its check resolves to 'success'. The badge
//     on each card still works too: it checks a queued model right away,
//     or retries a failure.
//
// datasetsSlice:
//   - fetchDatasets(type: string) — GET /datasets?eval_type={type}
//     `type` is one of: 'model' | 'rag' | 'agent_benchmark' | 'agent_custom'
//     (the last two both represent draft.type === 'agent', distinguished by
//     whether draft.agentFramework is set).
//   - Dataset items carry `dataset_type` (used to detect "custom" datasets)
//     and `dataset_categories: string[]` (used for the subgroup rail).
//
// Search (client-side only, no new endpoints):
//   - Providers/Models/Test Suite/Metrics steps each get a small toolbar
//     with a search box that filters the already-fetched list by name, and
//     a refresh button that re-dispatches that step's existing fetch thunk.
// ─────────────────────────────────────────────────────────────────────────

const STEPS = [
  { label: 'Name' },
  { label: 'Type' },
  { label: 'Providers' },
  { label: 'Models' },
  { label: 'Test Suite' },
  { label: 'Metrics' },
  { label: 'Review' },
];

const STAGE = [
  { title: 'Name your run', sub: 'A recognizable name makes this run easy to find later in your history.' },
  { title: 'What are you evaluating?', sub: 'The system under test shapes which datasets and metrics you can pick.' },
  { title: 'Select providers', sub: 'Choose which connected providers to draw candidate models from.' },
  {
    title: 'Choose models',
    sub: 'Tick a model to add it. Health is checked automatically, and only models that pass can join the run.',
  },
  { title: 'Pick a test suite', sub: 'Select a dataset to evaluate against, or upload your own.' },
  { title: 'Set up scoring', sub: 'Work top to bottom. Each part shows what is still missing.' },
  { title: 'Review and launch', sub: 'This is exactly what will run. Use Edit to change any part.' },
];

// `value` matches draft.type exactly (lowercase); `label` is for display.
const TYPE_OPTIONS: {
  value: EvaluationDraft['type'];
  label: string;
  icon: LucideIcon;
  sub: string;
  variant: string;
  disabled: boolean;
}[] = [
  {
    value: 'model',
    label: 'Model',
    icon: Cpu,
    sub: 'Benchmark a general-purpose LLM on standard tasks like reasoning, coding, and knowledge — ideal for comparing raw model quality across providers.',
    variant: '',
    disabled: false,
  },
  {
    value: 'agent',
    label: 'Agent',
    icon: Bot,
    sub: 'Test an autonomous agent that plans, calls tools, and completes multi-step tasks — measures task completion, not just single-turn output.',
    variant: 'agent',
    disabled: false,
  },
  {
    value: 'rag',
    label: 'RAG',
    icon: Database,
    sub: 'Evaluate a retrieval-augmented pipeline for grounding accuracy — checks how well answers stay faithful to your retrieved context.',
    variant: 'rag',
    disabled: false,
  },
];

// Only Hermes remains as a selectable framework once "Agent" is chosen.
// Models step: how many health checks run at once, how often their results
// are written to state, and how many model cards are added per batch.
const HEALTH_CONCURRENCY = 4;
const HEALTH_FLUSH_MS = 150;
const MODEL_PAGE_SIZE = 24;

const AGENT_FRAMEWORKS = [
  { id: 'hermes', title: 'Hermes', desc: 'Lightweight tool-calling agent runtime' },
];

// Per-model retry/timeout config (Models step) — bounds and defaults for
// the two fields shown on each selected model card.
const MIN_MAX_RETRIES = 1;
const MAX_MAX_RETRIES = 30;
const DEFAULT_MAX_RETRIES = 1;
const MIN_TIMEOUT = 60;
const MAX_TIMEOUT = 900;
const DEFAULT_TIMEOUT = 60;
const DEFAULT_MODEL_RETRY_CONFIG: ModelRetryConfig = { max_retries: DEFAULT_MAX_RETRIES, timeout: DEFAULT_TIMEOUT };
// Pure clamp helper — used both on blur (see updateModelRetryConfig/
// updateRetryConfigAll below) and as a final safety net in `launch()` in
// case the payload is built while a field is still mid-edit (e.g. the user
// clicks "Launch" without blurring the input first).
const clampRetryField = (field: keyof ModelRetryConfig, value: number): number => {
  const min = field === 'max_retries' ? MIN_MAX_RETRIES : MIN_TIMEOUT;
  const max = field === 'max_retries' ? MAX_MAX_RETRIES : MAX_TIMEOUT;
  return Math.min(max, Math.max(min, Number.isNaN(value) ? min : value));
};
const clampModelRetryConfigValue = (config: ModelRetryConfig): ModelRetryConfig => ({
  max_retries: clampRetryField('max_retries', config.max_retries),
  timeout: clampRetryField('timeout', config.timeout),
});

// Harness evaluation (POST /evaluations, eval_type 'harness') — Metrics step
// shows only n_tasks, timeout and the judge model. harbor_config values that
// are fixed for now are kept here in one place.
const DEFAULT_HARNESS_TIMEOUT = 7200;
const MIN_HARNESS_TIMEOUT = 60;
const MAX_HARNESS_TIMEOUT = 86400;
const clampHarnessTimeout = (value: number): number =>
  Math.min(MAX_HARNESS_TIMEOUT, Math.max(MIN_HARNESS_TIMEOUT, Number.isNaN(value) ? DEFAULT_HARNESS_TIMEOUT : value));
// 7200 -> "2 h", 5400 -> "1 h 30 min", 90 -> "1 min 30 s".
const humanizeSeconds = (total: number): string => {
  const t = Math.max(0, Math.round(total));
  const h = Math.floor(t / 3600);
  const m = Math.floor((t % 3600) / 60);
  const sec = t % 60;
  return [h ? `${h} h` : '', m ? `${m} min` : '', sec || (!h && !m) ? `${sec} s` : ''].filter(Boolean).join(' ');
};
const HARBOR_CONFIG_FIXED = {
  dataset_source: 'registry' as const,
  registry_dataset: 'bfcl',
  registry_version: '1.0',
  agent: 'hermes',
  n_concurrent_trails: 4,
};

// Model-only Metrics-step "Retest on Wrong" — bounds/default for Retest
// Max Rounds.
const MIN_RETEST_ROUNDS = 1;
const MAX_RETEST_ROUNDS = 30;
const DEFAULT_RETEST_ROUNDS = 3;
const clampRetestRounds = (value: number): number =>
  Math.min(MAX_RETEST_ROUNDS, Math.max(MIN_RETEST_ROUNDS, Number.isNaN(value) ? MIN_RETEST_ROUNDS : value));

// Model-type datasets whose `name` (GET /datasets?eval_type=model) selects
// GET /code-execution-metrics instead of the normal GET /metrics?eval_type=
// model for the Metrics step — same response shape, different metric set.
const CODE_EXECUTION_DATASET_NAMES = new Set(['Livecodebench_code_generation_lite', 'MdEval']);

// Preview is normally hidden for agent_benchmark (agent type, no framework
// selected — see isAgentBenchmarkNoFramework), since that endpoint (POST
// /agent-benchmark/run) doesn't use the dataset preview/question-browsing
// flow at all. These three datasets are the exception — Preview is shown
// for them even under agent_benchmark.
const AGENT_BENCHMARK_PREVIEWABLE_DATASETS = new Set(['ToolBench', 'BFCLv3', 'GAIA']);

// A preview question's `metadata` is usually flat (e.g. { level: "1",
// source: "..." }), but some datasets nest an object inside it (e.g.
// { level: "1", annotator: { steps: "...", number_of_steps: "4", tools:
// "..." } }). Rendered naively with String(value), a nested object would
// show up as the useless literal "[object Object]" — this flattens any
// such nesting into dot-notation key/value pairs (annotator.steps,
// annotator.number_of_steps, ...) so every field is still visible as its
// own chip. Arrays are joined into a single readable string rather than
// flattened by index.
function flattenMetadata(obj: Record<string, unknown>, prefix = ''): [string, string][] {
  const entries: [string, string][] = [];
  for (const [key, value] of Object.entries(obj)) {
    if (value === null || value === undefined) continue;
    const label = prefix ? `${prefix}.${key}` : key;
    if (Array.isArray(value)) {
      entries.push([
        label,
        value.map((v) => (v !== null && typeof v === 'object' ? JSON.stringify(v) : String(v))).join(', '),
      ]);
    } else if (typeof value === 'object') {
      entries.push(...flattenMetadata(value as Record<string, unknown>, label));
    } else {
      entries.push([label, String(value)]);
    }
  }
  return entries;
}

// Number inputs for retries/timeout/retest rounds: an emptied field is
// held as NaN in the draft (so backspacing to clear it shows an empty box
// instead of snapping to 0), and clamped back into range on blur and at
// launch time (clampRetryField / clampRetestRounds both map NaN -> min).
const parseNumInput = (s: string): number => (s === '' ? NaN : Number(s));
const displayNumInput = (v: number | undefined): number | string =>
  v === undefined || Number.isNaN(v) ? '' : v;

const SUGGESTED_NAMES = [
  'Q3 Model Selection',
  'Support Bot Regression',
  'RAG Accuracy v2',
  'GLM-4.6 vs Claude',
];

const NAMING_TIPS = [
  "Include what you're testing — a model, a product feature, or a use case.",
  'Add a date or version so you can track changes over time (e.g. "Q3", "v2").',
  'Keep it specific enough to tell apart from similar past runs later.',
];

function formatContextWindow(tokens: number | null | undefined): string {
  if (tokens === null || tokens === undefined || Number.isNaN(tokens)) return '—';
  if (tokens >= 1_000_000) return `${(tokens / 1_000_000).toLocaleString()}M`;
  if (tokens >= 1_000) return `${Math.round(tokens / 1000)}k`;
  return `${tokens}`;
}

function formatPrice(price: number | null | undefined): string {
  return price === null || price === undefined || Number.isNaN(price) ? '—' : `$${price.toFixed(2)}`;
}

function providerInitials(name: string | null | undefined): string {
  const safeName = name?.trim() || '';
  if (!safeName) return '??';
  const parts = safeName.replace(/[^a-zA-Z0-9 ]/g, '').split(' ').filter(Boolean);
  const letters = parts.slice(0, 2).map((w) => w[0]).join('');
  return (letters || safeName.slice(0, 2)).toUpperCase();
}

type HealthStatus = 'idle' | 'loading' | 'success' | 'failed';

// Pulls a displayable message out of a rejected createAsyncThunk action,
// regardless of whether that slice uses rejectWithValue (payload is a
// string, or an object with a `message`) or lets RTK's default serializer
// handle it (action.error.message).
function getThunkErrorMessage(action: any, fallback: string): string {
  const payload = action?.payload;
  if (typeof payload === 'string' && payload) return payload;
  if (payload && typeof payload === 'object' && typeof payload.message === 'string' && payload.message) {
    return payload.message;
  }
  return action?.error?.message || fallback;
}

// Preview slider (Change-2): user picks how many sample questions to pull,
// clamped server-side-friendly at 1–20 inclusive.
// Preview slider (Change-2, later moved to offset-based pagination): fixed
// page size of 20 questions per page, starting at offset 0. Total page
// count is derived from the selected dataset's own `question_count`
// (surfaced in the /datasets list) rather than from the preview response.
const PREVIEW_PAGE_SIZE = 20;

type DatasetTypeFilter = 'all' | 'custom' | 'deepeval';

// Load state of a harness suite's task categories
// (GET /harbour/datasets/{name}/categories), keyed by suite id.
type HarnessCategoryLoad = {
  status: 'loading' | 'loaded' | 'error';
  error?: string;
  taskCounts: Record<string, number>; // category name -> n_tasks
};

// Skeleton placeholder counts — just enough to plausibly fill the grid
// while a refresh is in flight, not meant to match the real result count.
const SKELETON_CARD_COUNT = 6;
const SKELETON_CHIP_COUNT = 8;

// ---------------------------------------------------------------------------
// StepErrorBoundary — catches render-time exceptions thrown while rendering
// a single wizard step (e.g. an unexpected null/undefined field from the
// API) and shows a small recoverable card in place of just that step's
// content, instead of the whole page going blank. Must be a class component
// — React only supports error boundaries via getDerivedStateFromError /
// componentDidCatch, there's no hook equivalent.
//
// Rendered with `key={step}-${retryKey}` by the caller, so navigating to a
// different step (or clicking "Try again", which bumps retryKey) always
// remounts a fresh instance with hasError reset — no manual reset wiring
// needed here.
// ---------------------------------------------------------------------------
interface StepErrorBoundaryProps {
  children: ReactNode;
  onRetry: () => void;
  onBack: () => void;
  canGoBack: boolean;
}
interface StepErrorBoundaryState {
  hasError: boolean;
}
class StepErrorBoundary extends Component<StepErrorBoundaryProps, StepErrorBoundaryState> {
  state: StepErrorBoundaryState = { hasError: false };

  static getDerivedStateFromError(): StepErrorBoundaryState {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    // eslint-disable-next-line no-console
    console.error('[NewEvaluation] step failed to render:', error, info.componentStack);
  }

  render() {
    if (!this.state.hasError) return this.props.children;
    return (
      <div className={styles.ev__error} style={{ flexDirection: 'column', alignItems: 'flex-start', gap: 10 }}>
        <div style={{ display: 'flex', alignItems: 'center', gap: 8 }}>
          <AlertTriangle size={16} />
          <strong>This step hit an unexpected error.</strong>
        </div>
        <p style={{ margin: 0, fontWeight: 400 }}>
          Your progress on earlier steps is safe. Try again, or go back and retry from there.
        </p>
        <div style={{ display: 'flex', gap: 10 }}>
          <button type="button" className={`${styles.ev__btn} ${styles['ev__btn--primary']}`} onClick={this.props.onRetry}>
            Try again
          </button>
          {this.props.canGoBack && (
            <button type="button" className={`${styles.ev__btn} ${styles['ev__btn--ghost']}`} onClick={this.props.onBack}>
              Back
            </button>
          )}
        </div>
      </div>
    );
  }
}

export default function NewEvaluation() {
  const dispatch = useAppDispatch();
  const navigate = useNavigate();
  const [step, setStep] = useState(0);
  // Bumped by StepErrorBoundary's "Try again" button to force a fresh
  // remount of the current step's content without changing `step` itself.
  const [stepRetryKey, setStepRetryKey] = useState(0);
  const [toast, setToast] = useState(false);
  const [datasetTab, setDatasetTab] = useState<'browse' | 'upload'>('browse');
  const [uploadName, setUploadName] = useState('');
  const [uploadDescription, setUploadDescription] = useState('');
  const [uploadFile, setUploadFile] = useState<File | null>(null);
  const [uploadFileError, setUploadFileError] = useState<string | null>(null);
  const totalSteps = STEPS.length;

  // ---- search (client-side filter) + refresh (re-fetch) state, one pair
  // per searchable step: Providers, Models, Test Suite, Metrics. ----------
  const [providerSearch, setProviderSearch] = useState('');
  const [modelSearch, setModelSearch] = useState('');
  // Models table: view-only provider filter (All / one provider). Doesn't
  // change draft.providers — that's still set on the Providers step.
  // RAG-only: one independent search box per category (Embedding/
  // Reranker/LLM) instead of the single global model search used by the
  // Model/Agent grid — see RAG_CATEGORIES below.
  const [ragCategorySearch, setRagCategorySearch] = useState<Record<string, string>>({
    Embedding: '',
    Reranker: '',
    LLM: '',
  });
  const [judgeSearch, setJudgeSearch] = useState('');
  const [datasetSearch, setDatasetSearch] = useState('');
  const [metricSearch, setMetricSearch] = useState('');

  const [providersLoading, setProvidersLoading] = useState(false);
  const [modelsLoading, setModelsLoading] = useState(false);
  // Which models have had a health check *complete during this visit* to
  // the page, and whether the model list itself has been (re)fetched this
  // visit. Redux keeps healthById/models/draft.models between visits, so a
  // model can come back already marked 'success' from last time — these
  // make sure Step 3 can't be continued on that stale result while this
  // visit's re-check/refetch is still in flight (see canGo / selectedModels
  // NotReady).
  const [verifiedModelIds, setVerifiedModelIds] = useState<Record<string, true>>({});
  const [modelsFetchedThisVisit, setModelsFetchedThisVisit] = useState(false);
  // True while GET /models is in flight — the health-check queue waits for
  // the fresh list instead of checking models that are about to be replaced.
  const modelsBusyRef = useRef(false);
  const [datasetsRefreshing, setDatasetsRefreshing] = useState(false);
  const [metricsRefreshing, setMetricsRefreshing] = useState(false);
  // Tracked locally rather than read from the datasets slice's own `error`
  // field — that field wasn't reliably cleared on a subsequent successful
  // fetch, so a stale error from an earlier failed attempt kept showing
  // even after Refresh (or renavigating) succeeded. Deriving this purely
  // from the outcome of our own dispatch calls below fixes that.
  const [datasetsErrorLocal, setDatasetsErrorLocal] = useState<string | null>(null);

  // ---- Test Suite: All/Custom/Deepeval filter (Change-1) -----------------
  const [datasetTypeFilter, setDatasetTypeFilter] = useState<DatasetTypeFilter>('all');

  // ---- Test Suite (Document-agent harness mode) --------------------------
  // The harness suite pool is STATIC: a single dataset, "BFCL v4"
  // (STATIC_HARNESS_SUITES in api/harnessConfig.ts). No API call is made
  // for the list — not through the datasets slice and not through
  // evaluationsApi.getHarnessSuites(). Selecting the suite loads its task
  // categories from GET /harbour/datasets/{name}/categories (see
  // loadHarnessCategories below). `useCaseFilter` replaces the
  // All/Custom/Deepeval chips in that mode.
  const [harnessSuites, setHarnessSuites] = useState<Dataset[]>(STATIC_HARNESS_SUITES);
  const [harnessCatLoad, setHarnessCatLoad] = useState<Record<string, HarnessCategoryLoad>>({});
  // Metrics step (harness): harbor_config.timeout in seconds. Default 7200.
  const [harnessTimeout, setHarnessTimeout] = useState<number>(DEFAULT_HARNESS_TIMEOUT);
  // Metrics step (harness): GET /harbor/metrics, multi-select. Names of the
  // ticked metrics go out as harbor_config.dimensions. always_computed
  // metrics are ticked and locked (and sent too).
  const [harborMetrics, setHarborMetrics] = useState<HarborMetric[]>([]);
  const [harborMetricsStatus, setHarborMetricsStatus] = useState<'idle' | 'loading' | 'loaded' | 'error'>('idle');
  const [harborMetricsError, setHarborMetricsError] = useState<string | null>(null);
  const [harborDimensions, setHarborDimensions] = useState<string[]>([]);
  const [useCaseFilter, setUseCaseFilter] = useState<string>('all');

  // ---- Test Suite: preview slider (Change-2, now paginated) --------------
  const [previewOpen, setPreviewOpen] = useState(false);
  const [previewDatasetId, setPreviewDatasetId] = useState<string | null>(null);
  const [previewDatasetName, setPreviewDatasetName] = useState<string>('');
  // Total known question count for the dataset being previewed — comes
  // from the dataset card (Dataset.question_count), not from the preview
  // response itself. Used only to compute how many pages to offer.
  const [previewQuestionCount, setPreviewQuestionCount] = useState(0);
  const [previewOffset, setPreviewOffset] = useState(0);
  const [previewLoading, setPreviewLoading] = useState(false);
  const [previewError, setPreviewError] = useState<string | null>(null);
  const [previewData, setPreviewData] = useState<DatasetPreviewResponse | null>(null);

  // ---- Test Suite: image lightbox (MinIO-backed question images) --------
  // A question's input.images[] holds MinIO object keys, not usable
  // directly as <img src> — each one is resolved to a blob URL on demand
  // via evaluationsApi.getImageBlobUrl (POST /datasets/image) when its
  // thumbnail button is clicked, mirroring MinIO's own object-preview UI.
  const [imagePreviewOpen, setImagePreviewOpen] = useState(false);
  const [imagePreviewPaths, setImagePreviewPaths] = useState<string[]>([]);
  const [imagePreviewIndex, setImagePreviewIndex] = useState(0);
  const [imagePreviewUrl, setImagePreviewUrl] = useState<string | null>(null);
  const [imagePreviewLoading, setImagePreviewLoading] = useState(false);
  const [imagePreviewError, setImagePreviewError] = useState<string | null>(null);

  // ---- Metrics step: "Generate Instruction" ------------------------------
  const [instructionGenerating, setInstructionGenerating] = useState(false);
  const [instructionError, setInstructionError] = useState<string | null>(null);

  const draft = useAppSelector((s) => s.evaluations.draft);
  const launching = useAppSelector((s) => s.evaluations.launching);
  const launchError = useAppSelector((s) => s.evaluations.launchError);

  const providers = useAppSelector((s) => s.providers.items) ?? [];
  const models = useAppSelector((s) => s.models.items) ?? [];
  const healthById = useAppSelector((s) => (s.models as any).healthById) as Record<string, HealthStatus> | undefined;

  const metricsState = useAppSelector((s) => s.metrics) ?? { allMetrics: [], customMetrics: [], status: 'idle' as const, error: null };
  // Only `all_metrics` from the API response is used for the built-in
  // catalog — it's the full list rendered as selectable chips. Loading
  // state for this step is tracked locally (metricsRefreshing) rather than
  // read from metricsState.status, for the same staleness reason as
  // datasets below.
  const metricsCatalog: string[] = (metricsState as any).allMetrics ?? [];
  // `custom` from the same response, normalized by metricsSlice into
  // state.metrics.customMetrics — richer objects (id/name/description/
  // required_judge/etc.), rendered as their own section below the built-in
  // metrics chips. Selection stores the metric's `id` (not its `name`) in
  // draft.metrics, alongside the plain metric-name strings from
  // metricsCatalog — both end up in the same selected_metrics array on
  // launch, the backend only cares that each entry resolves to a metric.
  const customMetricsCatalog: CustomMetric[] = (metricsState as any).customMetrics ?? [];
  const customMetricsForType = useMemo(
    () => customMetricsCatalog.filter((c) => !Array.isArray(c?.eval_types) || c.eval_types.length === 0 || (draft.type && c.eval_types.includes(draft.type))),
    [customMetricsCatalog, draft.type]
  );

  // Document-agent harness: Agent type + the "Document-agent harness" mode
  // switch on the Type step. Mutually exclusive with agentFramework. Every
  // harness-specific branch below is gated on this, so Model / RAG / Agent
  // (benchmark) / Agent (Hermes) behave exactly as before.
  const isHarness = draft.type === 'agent' && draft.agentHarness;

  const storeDatasets = useAppSelector((s) => s.datasets.items) ?? [];
  // In harness mode the Test Suite pool comes from the harness catalog
  // (local state) instead of the datasets slice.
  const datasets: Dataset[] = isHarness ? harnessSuites : (storeDatasets as Dataset[]);
  const datasetUploading = useAppSelector((s) => s.datasets.uploadStatus === 'loading');
  const datasetUploadError = useAppSelector((s) => s.datasets.uploadError);

  // ---- lazy fetch guards: each API is only called the first time the
  // user actually navigates to the step that needs it, not on mount and
  // not the moment its prerequisite (e.g. draft.type) is set. Refresh
  // buttons bypass these guards entirely (they call the thunk directly).
  const providersFetchedRef = useRef(false);
  const modelsFetchedRef = useRef(false);
  const datasetsFetchedForTypeRef = useRef<string | null>(null);
  const metricsFetchedForTypeRef = useRef<string | null>(null);

  // GET /providers — fetched once, the first time Step 2 is reached. If
  // that fetch fails, the marker is rolled back so leaving and coming back
  // to Step 2 retries it automatically, instead of silently reusing a
  // failed attempt forever (the Refresh button already bypasses this).
  useEffect(() => {
    if (step !== 2 || providersFetchedRef.current) return;
    providersFetchedRef.current = true;
    (async () => {
      setProvidersLoading(true);
      const result = await dispatch(fetchProviders());
      setProvidersLoading(false);
      if (fetchProviders.rejected.match(result)) {
        providersFetchedRef.current = false;
      }
    })();
  }, [step, dispatch]);

  // GET /models — fetched once, the first time Step 3 is reached (by then
  // providers are already selected, since Step 2 requires it to advance).
  // Same retry-on-failure behavior as providers above.
  useEffect(() => {
    if (step !== 3 || modelsFetchedRef.current) return;
    modelsFetchedRef.current = true;
    (async () => {
      modelsBusyRef.current = true;
      setModelsLoading(true);
      const result = await dispatch(fetchModels());
      modelsBusyRef.current = false;
      setModelsLoading(false);
      if (fetchModels.rejected.match(result)) {
        modelsFetchedRef.current = false;
      } else {
        setModelsFetchedThisVisit(true);
      }
    })();
  }, [step, dispatch]);

  // ---- (1) dataset "type" query param, split for Agent by framework -------
  // Model/RAG: type = draft.type
  // Agent, no framework chosen:  type = 'agent_benchmark'
  // Agent, framework chosen:     type = 'agent_custom'
  const datasetType = useMemo(() => {
    if (!draft.type) return '';
    if (draft.type === 'agent') {
      if (draft.agentHarness) return 'agent_harness';
      return draft.agentFramework ? 'agent_custom' : 'agent_benchmark';
    }
    return draft.type;
  }, [draft.type, draft.agentFramework, draft.agentHarness]);

  // GET /datasets?eval_type={type} — fetched the first time Step 4 is reached
  // for a given type/framework combination. If the user goes back and
  // changes type/framework, the pool is stale, so a different datasetType
  // triggers one refetch the next time Step 4 is (re)entered. If the fetch
  // itself fails, the marker is rolled back so re-selecting the *same*
  // type and coming back to Step 4 retries automatically — previously a
  // failed attempt permanently "used up" the marker for that type, so
  // going back and forward again silently reused the failure.
  useEffect(() => {
    if (step !== 4 || !datasetType) return;
    if (datasetsFetchedForTypeRef.current === datasetType) return;
    datasetsFetchedForTypeRef.current = datasetType;

    // Document-agent harness: the Test Suite is static (BFCL v4 only) —
    // no API call, no loading skeleton.
    if (datasetType === 'agent_harness') {
      setHarnessSuites(STATIC_HARNESS_SUITES);
      setHarnessCatLoad({});
      setDatasetsErrorLocal(null);
      setDatasetsRefreshing(false);
      return;
    }

    (async () => {
      setDatasetsRefreshing(true);

      const result = await dispatch(fetchDatasets(datasetType));
      setDatasetsRefreshing(false);
      if (fetchDatasets.rejected.match(result)) {
        datasetsFetchedForTypeRef.current = null;
        setDatasetsErrorLocal(getThunkErrorMessage(result, 'Failed to load test suites'));
      } else {
        setDatasetsErrorLocal(null);
      }
    })();
  }, [step, datasetType, dispatch]);

  // Any previously chosen dataset is invalid once the dataset "type" changes
  // (different type/framework combination = different dataset pool). Also
  // clear any in-progress dataset search since it applied to the old pool.
  // This is a pure UI-state reset, independent of the fetch timing above.
  useEffect(() => {
    if (!datasetType) return;
    dispatch(setDraft({ dataset: null, harnessSuiteIds: [] }));
    setDatasetSearch('');
    setDatasetTypeFilter('all');
    setUseCaseFilter('all');
    setDatasetsErrorLocal(null);
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [datasetType]);

  const suite = datasets.find((d) => d?.id === draft.dataset);

  // Model type + one of the two code-execution built-in datasets selected
  // in the Test Suite step -> Metrics step calls GET /code-execution-
  // metrics instead of the normal GET /metrics?eval_type=model.
  const isCodeExecutionDataset =
    draft.type === 'model' && Boolean(suite?.name) && CODE_EXECUTION_DATASET_NAMES.has(suite!.name);

  // GET /metrics?eval_type={type} (or GET /code-execution-metrics — see
  // isCodeExecutionDataset above) — fetched the first time Step 5 is
  // reached for a given draft.type/dataset combination. Only `all_metrics`
  // is consumed (see metricsCatalog below) — `metrics` is ignored
  // entirely. Same retry-on-failure rollback as datasets above.
  //
  // The cache key includes isCodeExecutionDataset (not just draft.type) —
  // switching between a code-execution dataset and a regular one without
  // changing draft.type would otherwise be treated as "already fetched"
  // and silently keep showing the wrong metric set.
  //
  // Harness mode fetches its own scorer list ('agent_harness' — metricsSlice
  // routes that to the harness endpoint, mocked for now), so it's part of
  // the key too.
  const metricsEvalType = isHarness ? 'agent_harness' : draft.type;
  const metricsCacheKey = `${metricsEvalType ?? ''}:${isCodeExecutionDataset}`;
  // Harness: load GET /harbor/metrics the first time the Metrics step opens
  // (and again via Retry after an error). always_computed ones start ticked.
  const loadHarborMetrics = async () => {
    setHarborMetricsStatus('loading');
    setHarborMetricsError(null);
    try {
      const list = await evaluationsApi.getHarborMetrics();
      setHarborMetrics(list);
      setHarborDimensions((prev) =>
        Array.from(new Set([...prev, ...list.filter((m) => m?.always_computed).map((m) => m.name)]))
      );
      setHarborMetricsStatus('loaded');
    } catch (err) {
      const detail = (err as any)?.response?.data?.detail;
      setHarborMetricsError((typeof detail === 'string' && detail) || (err as Error)?.message || 'Failed to load metrics');
      setHarborMetricsStatus('error');
    }
  };
  useEffect(() => {
    if (step === 5 && isHarness && harborMetricsStatus === 'idle') loadHarborMetrics();
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [step, isHarness, harborMetricsStatus]);
  const harborLocked = new Set(harborMetrics.filter((m) => m?.always_computed).map((m) => m.name));
  const toggleHarborDimension = (name: string) => {
    if (harborLocked.has(name)) return;
    setHarborDimensions((prev) => (prev.includes(name) ? prev.filter((n) => n !== name) : [...prev, name]));
  };
  // Only names that exist in the loaded list are sent, in the list's order.
  const selectedHarborDimensions = harborMetrics.map((m) => m.name).filter((n) => harborDimensions.includes(n));

  useEffect(() => {
    // Harness: its metrics come from GET /harbor/metrics (above), not the
    // metrics slice.
    if (step !== 5 || !draft.type || !metricsEvalType || isHarness) return;
    if (metricsFetchedForTypeRef.current === metricsCacheKey) return;
    metricsFetchedForTypeRef.current = metricsCacheKey;
    (async () => {
      setMetricsRefreshing(true);
      const result = await dispatch(fetchMetrics({ evalType: metricsEvalType, useCodeExecution: isCodeExecutionDataset }));
      setMetricsRefreshing(false);
      if (fetchMetrics.rejected.match(result)) {
        metricsFetchedForTypeRef.current = null;
      }
    })();
  }, [step, draft.type, metricsEvalType, metricsCacheKey, dispatch]);

  // ---- (6) auto-select every subgroup on dataset pick ----------------------
  useEffect(() => {
    const cats = (suite as any)?.dataset_categories ?? [];
    dispatch(setDraft({ subgroup: cats }));
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [draft.dataset]);

  const selectAllSubgroups = () => dispatch(setDraft({ subgroup: (suite as any)?.dataset_categories ?? [] }));
  const clearAllSubgroups = () => dispatch(setDraft({ subgroup: [] }));

  // ---- Run Samples default/max, driven by the selected dataset's size ----
  // More than 10 questions available: default to 10, cap the input at the
  // dataset's total. 10 or fewer available: default (and cap) at the
  // dataset's total, since there's nothing more to sample.
  //
  // Harness mode: Run Samples applies per suite, so the cap is the largest
  // selected suite (a smaller suite simply runs in full). The suite key
  // below re-derives the default whenever the set of picked suites changes.
  const selectedHarnessSuites = useMemo(
    () => harnessSuites.filter((s) => draft.harnessSuiteIds.includes(s.id)),
    [harnessSuites, draft.harnessSuiteIds]
  );
  const selectedDatasetQuestionCount = isHarness
    ? Math.max(0, ...selectedHarnessSuites.map((s) => s.question_count ?? 0))
    : suite?.question_count ?? 0;
  const maxRunSamples = Math.max(1, selectedDatasetQuestionCount);
  const defaultRunSamples = selectedDatasetQuestionCount > 10 ? 10 : maxRunSamples;
  const harnessSuiteKey = draft.harnessSuiteIds.join(',');

  // Harness: task categories for a selected suite come from
  // GET /harbour/datasets/{harbour_dataset_name}/categories (BFCL v4 ->
  // 'bfcl'). The response's category names fill the suite's
  // dataset_categories and its n_tasks fills question_count, so Run
  // Samples, the stats header and validation all use the real numbers.
  const loadHarnessCategories = async (s: Dataset) => {
    const name = s.harbour_dataset_name;
    if (!name) return;
    setHarnessCatLoad((prev) => ({ ...prev, [s.id]: { status: 'loading', taskCounts: {} } }));
    try {
      const res = await evaluationsApi.getHarbourDatasetCategories(name);
      const cats = (res?.categories ?? []).filter((c) => Boolean(c?.name));
      const totalTasks = res?.n_tasks ?? cats.reduce((n, c) => n + (c.n_tasks ?? 0), 0);
      setHarnessSuites((prev) =>
        prev.map((x) =>
          x.id === s.id ? { ...x, dataset_categories: cats.map((c) => c.name), question_count: totalTasks } : x
        )
      );
      setHarnessCatLoad((prev) => ({
        ...prev,
        [s.id]: { status: 'loaded', taskCounts: Object.fromEntries(cats.map((c) => [c.name, c.n_tasks ?? 0])) },
      }));
    } catch (err) {
      const detail = (err as any)?.response?.data?.detail;
      setHarnessCatLoad((prev) => ({
        ...prev,
        [s.id]: {
          status: 'error',
          error: (typeof detail === 'string' && detail) || (err as Error)?.message || 'Failed to load task categories',
          taskCounts: {},
        },
      }));
    }
  };

  // Fetch categories for every selected suite that hasn't been loaded yet
  // (one call per suite per visit; Retry in the rail after an error).
  useEffect(() => {
    if (!isHarness) return;
    selectedHarnessSuites.forEach((s) => {
      if (s.harbour_dataset_name && !harnessCatLoad[s.id]) loadHarnessCategories(s);
    });
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [isHarness, harnessSuiteKey, harnessCatLoad]);

  // A harness suite whose categories are still loading (or failed) isn't
  // "empty" yet — its question_count is only known once the call returns.
  const harnessCatsPending = (s: Dataset) =>
    Boolean(s.harbour_dataset_name) && harnessCatLoad[s.id]?.status !== 'loaded';
  const isHarnessSuiteEmpty = (s: Dataset) => !harnessCatsPending(s) && (s.question_count ?? 0) <= 0;
  const harnessCatsLoading = selectedHarnessSuites.some((s) => harnessCatLoad[s.id]?.status === 'loading');
  const harnessCatErrors = selectedHarnessSuites.filter((s) => harnessCatLoad[s.id]?.status === 'error');
  const harnessTaskCounts = useMemo(
    () => Object.assign({}, ...selectedHarnessSuites.map((s) => harnessCatLoad[s.id]?.taskCounts ?? {})) as Record<string, number>,
    [selectedHarnessSuites, harnessCatLoad]
  );

  // n_tasks on the Metrics step can't exceed the total n_tasks of the
  // categories ticked on the Test Suite step.
  const harnessMaxTasks = draft.subgroup.reduce((n, c) => n + (harnessTaskCounts[c] ?? 0), 0);

  // Task categories of the selected suite(s), stored in draft.subgroup like
  // the single-dataset subgroup rail. Every category is ticked whenever the
  // suite selection changes or the categories finish loading.
  const harnessCategories = useMemo(
    () => Array.from(new Set(selectedHarnessSuites.flatMap((s) => s.dataset_categories ?? []))),
    [selectedHarnessSuites]
  );
  const harnessCategoriesKey = harnessCategories.join('|');
  useEffect(() => {
    if (!isHarness) return;
    dispatch(setDraft({ subgroup: harnessCategories }));
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [harnessSuiteKey, harnessCategoriesKey, isHarness]);

  // Re-derive the default whenever the selected dataset itself changes
  // (not on every render) — matches the same trigger as the subgroup
  // auto-select effect above, and won't stomp on a value the user typed
  // in manually unless they've actually picked a different dataset since.
  // Harness: also re-derive once a suite's question_count arrives from the
  // categories call (it is 0 until then).
  useEffect(() => {
    if (isHarness ? draft.harnessSuiteIds.length === 0 : !draft.dataset) return;
    // Harness: n_tasks defaults to every task in the ticked categories.
    dispatch(setDraft(isHarness ? { runSamplesMode: 'custom', runSamples: harnessMaxTasks } : { runSamples: defaultRunSamples }));
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [draft.dataset, harnessSuiteKey, isHarness ? selectedDatasetQuestionCount : 0, isHarness ? harnessMaxTasks : 0]);

  const connectedProviders = providers.filter((p) => p?.status === 'connected');
  const filteredProviders = useMemo(
    () => connectedProviders.filter((p) => (p?.name ?? '').toLowerCase().includes(providerSearch.trim().toLowerCase())),
    [connectedProviders, providerSearch]
  );

  const availableModels = useMemo(
    () => models.filter((m) => draft.providers.includes(m?.provider_id)),
    [models, draft.providers]
  );
  // Model/Agent grid: LLM-category models only — Embedding and Reranker
  // models are only meaningful for RAG (which groups all three categories
  // into its own columns via modelsByCategory below, not through this).
  const filteredModels = useMemo(
    () =>
      availableModels
        .filter((m) => (m?.category ?? '').toLowerCase() === 'llm')
        .filter((m) => (m?.name ?? '').toLowerCase().includes(modelSearch.trim().toLowerCase())),
    [availableModels, modelSearch]
  );

  // RAG-only: exactly three model categories are possible — Embedding,
  // Reranker, LLM — always shown in that order (see STEP 3 — MODELS
  // below), regardless of what order the API returns models in.
  // modelsByCategory (full, unfiltered) drives category membership and
  // the per-category validation in canGo() below; filteredModelsByCategory
  // applies each column's own search box (ragCategorySearch) on top of
  // that — independent per column, unlike the Model/Agent grid's single
  // shared modelSearch.
  const RAG_CATEGORIES = ['Embedding', 'Reranker', 'LLM'] as const;
  const modelsByCategory = useMemo(() => {
    const map = new Map<string, Model[]>();
    RAG_CATEGORIES.forEach((cat) => map.set(cat, []));
    for (const m of availableModels) {
      if (m?.category && map.has(m.category)) map.get(m.category)!.push(m);
    }
    return map;
  }, [availableModels]);
  const filteredModelsByCategory = useMemo(() => {
    const map = new Map<string, Model[]>();
    RAG_CATEGORIES.forEach((cat) => {
      const term = (ragCategorySearch[cat] ?? '').trim().toLowerCase();
      map.set(cat, (modelsByCategory.get(cat) ?? []).filter((m) => (m?.name ?? '').toLowerCase().includes(term)));
    });
    return map;
  }, [modelsByCategory, ragCategorySearch]);

  // Counts per dataset_type, for the filter chip labels — computed off the
  // full (unsearched, unfiltered) list so the counts don't shift as the
  // user types in the search box.
  const datasetTypeCounts = useMemo(
    () => ({
      all: datasets.length,
      custom: datasets.filter((d) => (d as any)?.dataset_type === 'custom').length,
      deepeval: datasets.filter((d) => (d as any)?.dataset_type === 'deepeval').length,
    }),
    [datasets]
  );

  const filteredDatasets = useMemo(
    () =>
      datasets.filter((d) => {
        const matchesSearch = (d?.name ?? '').toLowerCase().includes(datasetSearch.trim().toLowerCase());
        // Harness mode filters by use case; every other mode by dataset_type.
        const matchesType = isHarness
          ? useCaseFilter === 'all' || d?.use_case === useCaseFilter
          : datasetTypeFilter === 'all' || (d as any)?.dataset_type === datasetTypeFilter;
        return matchesSearch && matchesType;
      }),
    [datasets, datasetSearch, datasetTypeFilter, useCaseFilter, isHarness]
  );

  // Harness suite selection: multi-select (harnessSuiteIds) instead of the
  // single draft.dataset used everywhere else.
  const isSuiteOn = (id: string) => (isHarness ? draft.harnessSuiteIds.includes(id) : draft.dataset === id);
  const pickSuite = (id: string) =>
    isHarness
      ? dispatch(setDraft({ harnessSuiteIds: toggle(draft.harnessSuiteIds, id) }))
      : dispatch(setDraft({ dataset: id }));

  // Use cases actually present in the fetched pool, in the spec's order.
  const harnessUseCases = useMemo(
    () => HARNESS_USE_CASES.filter((u) => harnessSuites.some((s) => s.use_case === u)),
    [harnessSuites]
  );

  const filteredMetrics = useMemo(
    () => metricsCatalog.filter((m) => (m ?? '').toLowerCase().includes(metricSearch.trim().toLowerCase())),
    [metricsCatalog, metricSearch]
  );

  const filteredCustomMetrics = useMemo(
    () => customMetricsForType.filter((c) => (c?.name ?? '').toLowerCase().includes(metricSearch.trim().toLowerCase())),
    [customMetricsForType, metricSearch]
  );

  // ---- refresh handlers: re-dispatch each step's existing fetch thunk ----
  // Each sets its own `*Refreshing` flag so the step can swap its grid for
  // skeleton placeholders while the request is in flight (Change-3).
  const refreshProviders = async () => {
    setProvidersLoading(true);
    await dispatch(fetchProviders());
    setProvidersLoading(false);
  };

  const refreshModels = async () => {
    modelsBusyRef.current = true;
    setModelsLoading(true);
    const result = await dispatch(fetchModels());
    modelsBusyRef.current = false;
    setModelsLoading(false);
    if (!fetchModels.rejected.match(result)) setModelsFetchedThisVisit(true);
  };

  const refreshDatasets = async () => {
    if (!datasetType) return;

    // Static harness suite (BFCL v4): "refresh" resets it (no list API
    // call) and clears the loaded categories, so a still-selected suite
    // re-fetches GET /harbour/datasets/{name}/categories.
    if (datasetType === 'agent_harness') {
      setHarnessSuites(STATIC_HARNESS_SUITES);
      setHarnessCatLoad({});
      datasetsFetchedForTypeRef.current = datasetType;
      setDatasetsErrorLocal(null);
      return;
    }

    setDatasetsRefreshing(true);

    const result = await dispatch(fetchDatasets(datasetType));
    setDatasetsRefreshing(false);
    if (fetchDatasets.rejected.match(result)) {
      datasetsFetchedForTypeRef.current = null;
      setDatasetsErrorLocal(getThunkErrorMessage(result, 'Failed to load test suites'));
    } else {
      datasetsFetchedForTypeRef.current = datasetType;
      setDatasetsErrorLocal(null);
    }
  };

  const refreshMetrics = async () => {
    if (!draft.type || !metricsEvalType) return;
    setMetricsRefreshing(true);
    const result = await dispatch(fetchMetrics({ evalType: metricsEvalType, useCodeExecution: isCodeExecutionDataset }));
    setMetricsRefreshing(false);
    if (fetchMetrics.rejected.match(result)) {
      metricsFetchedForTypeRef.current = null;
    } else {
      metricsFetchedForTypeRef.current = metricsCacheKey;
    }
  };

  // ---- preview slider (Change-2, paginated): GET /datasets/{id}/preview?
  // limit=20&offset={offset} ---------------------------------------------
  const previewTotalPages = Math.max(1, Math.ceil(previewQuestionCount / PREVIEW_PAGE_SIZE));
  const previewCurrentPage = Math.floor(previewOffset / PREVIEW_PAGE_SIZE) + 1;
  const previewHasPrevPage = previewOffset > 0;
  const previewHasNextPage = previewCurrentPage < previewTotalPages;

  const openPreview = (datasetId: string, datasetName: string, questionCount: number) => {
    setPreviewDatasetId(datasetId);
    setPreviewDatasetName(datasetName);
    setPreviewQuestionCount(questionCount || 0);
    setPreviewOffset(0);
    setPreviewData(null);
    setPreviewError(null);
    setPreviewOpen(true);
  };

  const closePreview = () => {
    setPreviewOpen(false);
  };

  const goToPreviewPrevPage = () => {
    setPreviewOffset((o) => Math.max(0, o - PREVIEW_PAGE_SIZE));
  };

  const goToPreviewNextPage = () => {
    setPreviewOffset((o) => {
      const maxOffset = Math.max(0, (previewTotalPages - 1) * PREVIEW_PAGE_SIZE);
      return Math.min(maxOffset, o + PREVIEW_PAGE_SIZE);
    });
  };

  // Fetches whatever page `previewOffset` currently points at. Called both
  // by the auto-fetch effect below (on open / page change) and by the
  // manual reload button (same page, fresh data).
  const fetchPreviewPage = async (datasetId: string, offset: number) => {
    setPreviewLoading(true);
    setPreviewError(null);
    try {
      const data = await evaluationsApi.previewDataset(datasetId, PREVIEW_PAGE_SIZE, offset);
      setPreviewData(data);
    } catch (err) {
      const detail =
        (err as { response?: { data?: { detail?: string } } })?.response?.data?.detail ||
        (err as Error)?.message ||
        'Failed to load preview';
      setPreviewError(detail);
    } finally {
      setPreviewLoading(false);
    }
  };

  // Auto-loads a page whenever the slider opens or the page changes — no
  // separate "Load preview" click needed, Prev/Next just work.
  useEffect(() => {
    if (!previewOpen || !previewDatasetId) return;
    fetchPreviewPage(previewDatasetId, previewOffset);
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [previewOpen, previewDatasetId, previewOffset]);

  // ---- Test Suite: image lightbox (MinIO-backed question images) --------
  const openImagePreview = (paths: string[], index: number) => {
    setImagePreviewPaths(paths);
    setImagePreviewIndex(index);
    setImagePreviewOpen(true);
  };

  const closeImagePreview = () => {
    setImagePreviewOpen(false);
    setImagePreviewError(null);
  };

  const showPrevImage = () => setImagePreviewIndex((i) => Math.max(0, i - 1));
  const showNextImage = () =>
    setImagePreviewIndex((i) => Math.min(imagePreviewPaths.length - 1, i + 1));

  // Resolves the object key at the current index to a blob URL whenever
  // the lightbox opens or the user navigates between images. Cleans up
  // (revokes) the previous blob URL both between images and on close, so
  // an abandoned in-flight request never leaks — or overwrites — the URL
  // for whatever image is now showing.
  useEffect(() => {
    if (!imagePreviewOpen) {
      setImagePreviewUrl(null);
      return;
    }
    const path = imagePreviewPaths[imagePreviewIndex];
    if (!path) return;

    let cancelled = false;
    let objectUrl: string | null = null;
    setImagePreviewLoading(true);
    setImagePreviewError(null);
    setImagePreviewUrl(null);

    evaluationsApi
      .getImageBlobUrl(path)
      .then((url) => {
        if (cancelled) {
          URL.revokeObjectURL(url);
          return;
        }
        objectUrl = url;
        setImagePreviewUrl(url);
      })
      .catch((err) => {
        if (cancelled) return;
        const detail =
          (err as { response?: { data?: { detail?: string } } })?.response?.data?.detail ||
          (err as Error)?.message ||
          'Failed to load image';
        setImagePreviewError(detail);
      })
      .finally(() => {
        if (!cancelled) setImagePreviewLoading(false);
      });

    return () => {
      cancelled = true;
      if (objectUrl) URL.revokeObjectURL(objectUrl);
    };
  }, [imagePreviewOpen, imagePreviewIndex, imagePreviewPaths]);

  // ---- Metrics step: "Generate Instruction" -------------------------------
  // POST /evaluations/generate-instruction — optional, pre-fills the
  // instruction textarea; the user can edit or overwrite it freely
  // afterward either way.
  const generateInstruction = async () => {
    if (!draft.type || !draft.dataset || draft.models.length === 0) return;

    setInstructionGenerating(true);
    setInstructionError(null);
    try {
      // 1. Model with the largest context window among the ones selected
      // in Step 3 — not necessarily the judge model, just whichever
      // selected model can hold the most context for this call.
      const selectedModelObjs = draft.models
        .map((id) => models.find((m) => m?.id === id))
        .filter(Boolean) as typeof models;
      let bestModel: (typeof models)[number] | null = null;
      for (const m of selectedModelObjs) {
        const mCtx = m.context_window ?? 0;
        const bestCtx = bestModel?.context_window ?? -1;
        if (mCtx > bestCtx) bestModel = m;
      }
      if (!bestModel) {
        setInstructionError('None of the selected models could be found — try reselecting them in Step 4.');
        return;
      }

      // 2. Always a fresh 5-question, offset-0 sample — independent of
      // whatever page the preview slider (if ever opened) last showed.
      const sample = await evaluationsApi.previewDataset(draft.dataset, 5, 0);
      const questions = (Array.isArray(sample?.questions) ? sample.questions : []).map((q) => ({
        input: q?.input,
        expected: q?.expected,
      }));

      // 3. eval_type is just draft.type, chosen back in Step 2.
      const response = await evaluationsApi.generateInstruction({
        model_id: bestModel.id,
        eval_type: draft.type,
        questions,
      });
      dispatch(setDraft({ instruction: response.instruction || '' }));
    } catch (err) {
      const detail =
        (err as { response?: { data?: { detail?: string } } })?.response?.data?.detail ||
        (err as Error)?.message ||
        'Failed to generate an instruction';
      setInstructionError(detail);
    } finally {
      setInstructionGenerating(false);
    }
  };

  // Manual, single-model health check — still available via the "Check
  // health" button on each card, alongside the automatic parallel check
  // below.
  // Every health check goes through here so we know when one has actually
  // *completed this visit* (verifiedModelIds) — a stale 'success' left in
  // Redux from an earlier visit doesn't count until it's re-confirmed.
  //
  // Completions are collected and written to state together (one render
  // for a burst of results instead of one per model).
  const mountedRef = useRef(true);
  useEffect(() => {
    mountedRef.current = true;
    return () => {
      mountedRef.current = false;
    };
  }, []);
  const verifiedBufferRef = useRef<string[]>([]);
  const verifiedFlushRef = useRef<ReturnType<typeof setTimeout> | null>(null);
  const trackedHealthCheck = (modelId: string): Promise<void> => {
    healthStartedRef.current.add(modelId);
    setVerifiedModelIds((prev) => {
      if (!prev[modelId]) return prev;
      const next = { ...prev };
      delete next[modelId];
      return next;
    });
    return Promise.resolve(dispatch(checkModelHealth(modelId)))
      .catch(() => undefined)
      .then(() => {
        verifiedBufferRef.current.push(modelId);
        if (verifiedFlushRef.current) return;
        verifiedFlushRef.current = setTimeout(() => {
          verifiedFlushRef.current = null;
          const ids = verifiedBufferRef.current;
          verifiedBufferRef.current = [];
          if (!mountedRef.current) return;
          setVerifiedModelIds((prev) => {
            const next = { ...prev };
            ids.forEach((id) => (next[id] = true));
            return next;
          });
        }, HEALTH_FLUSH_MS);
      });
  };

  // Manual check from a card's badge: runs right away, outside the queue.
  const runHealthCheck = (modelId: string) => {
    void trackedHealthCheck(modelId);
  };

  // Health-check queue. Every model in the current provider selection still
  // gets checked automatically while Step 3 is open, but only
  // HEALTH_CONCURRENCY at a time instead of all at once — a long model list
  // used to fire one request per model in the same tick, which flooded the
  // network and re-rendered the page for every response.
  //
  // There is no queue array: whenever a slot frees up, the next model is the
  // first one in healthPriorityRef that hasn't been started yet. That list
  // is rebuilt on every render (selected models, then the models on screen
  // in their current order, then everything else), so searching, filtering
  // or scrolling re-prioritises the remaining checks for free.
  const autoHealthCheckedForModelsRef = useRef<typeof models | null>(null);
  const healthStartedRef = useRef<Set<string>>(new Set());
  const healthActiveRef = useRef(0);
  const healthPriorityRef = useRef<string[]>([]);
  const healthStepRef = useRef(step);
  healthStepRef.current = step;
  const pumpHealthQueueRef = useRef<() => void>(() => undefined);
  pumpHealthQueueRef.current = () => {
    if (!mountedRef.current || healthStepRef.current !== 3 || modelsBusyRef.current) return;
    while (healthActiveRef.current < HEALTH_CONCURRENCY) {
      const nextId = healthPriorityRef.current.find((id) => !healthStartedRef.current.has(id));
      if (!nextId) return;
      healthActiveRef.current += 1;
      trackedHealthCheck(nextId).then(() => {
        healthActiveRef.current -= 1;
        pumpHealthQueueRef.current();
      });
    }
  };
  useEffect(() => {
    if (step !== 3 || availableModels.length === 0) return;
    // a fresh fetch (first visit to the step, or a manual refresh) re-checks everything
    if (autoHealthCheckedForModelsRef.current !== models) {
      autoHealthCheckedForModelsRef.current = models;
      healthStartedRef.current = new Set();
    }
    pumpHealthQueueRef.current();
  }, [step, models, availableModels, modelsLoading, dispatch]);

  // How far the automatic checks have got, for the progress strip.
  const healthProgress = useMemo(() => {
    let done = 0;
    let ok = 0;
    availableModels.forEach((m) => {
      const st = healthById?.[m.id];
      if (st === 'success' || st === 'failed') done += 1;
      if (st === 'success') ok += 1;
    });
    return { total: availableModels.length, done, ok };
  }, [availableModels, healthById]);

  // Model cards are added to the page in batches as the list is scrolled
  // (MODEL_PAGE_SIZE at a time), so a long list doesn't have to build
  // every card up front. Any change to what's listed starts again from
  // the first batch.
  const [modelsShown, setModelsShown] = useState(MODEL_PAGE_SIZE);
  useEffect(() => {
    setModelsShown(MODEL_PAGE_SIZE);
  }, [modelSearch, models, draft.providers]);
  const modelsMoreRef = useRef<HTMLDivElement | null>(null);
  const modelsHasMoreRef = useRef(false);
  useEffect(() => {
    const el = modelsMoreRef.current;
    if (!el || typeof IntersectionObserver === 'undefined') return;
    const io = new IntersectionObserver(
      (entries) => {
        if (entries.some((e) => e.isIntersecting) && modelsHasMoreRef.current) {
          setModelsShown((n) => n + MODEL_PAGE_SIZE);
        }
      },
      { rootMargin: '400px 0px' }
    );
    io.observe(el);
    return () => io.disconnect();
    // re-attach when the sentinel is (re)mounted: step change, loading, or a new batch
  }, [step, modelsLoading, modelsShown, modelSearch, draft.type]);

  const toggle = (list: string[], value: string) =>
    list.includes(value) ? list.filter((v) => v !== value) : [...list, value];

  // Built-in metrics (plain name strings) and custom metrics (ids) share
  // the same draft.metrics array, so "select all" / "clear" for one
  // section must only touch its own entries — otherwise selecting all
  // built-in metrics would silently wipe out any chosen custom metrics
  // (and vice versa).
  const customMetricIdSet = new Set(customMetricsForType.map((c) => c.id));
  const selectAllBuiltinMetrics = () => {
    const keptCustom = draft.metrics.filter((m) => customMetricIdSet.has(m));
    dispatch(setDraft({ metrics: [...keptCustom, ...metricsCatalog] }));
  };
  const clearBuiltinMetrics = () => {
    dispatch(setDraft({ metrics: draft.metrics.filter((m) => customMetricIdSet.has(m)) }));
  };
  const selectAllCustomMetrics = () => {
    const builtinSet = new Set(metricsCatalog);
    const keptBuiltin = draft.metrics.filter((m) => builtinSet.has(m));
    dispatch(setDraft({ metrics: [...keptBuiltin, ...customMetricsForType.map((c) => c.id)] }));
  };
  const clearCustomMetrics = () => {
    dispatch(setDraft({ metrics: draft.metrics.filter((m) => !customMetricIdSet.has(m)) }));
  };

  // Model-only "Retest on Wrong" — same free-typing-then-clamp-on-blur
  // pattern as the Models step's retry/timeout inputs, so clearing/
  // retyping the field isn't fought by immediate clamping.
  const updateRetestMaxRounds = (raw: number) => {
    dispatch(setDraft({ retestMaxRounds: raw }));
  };
  const clampRetestMaxRoundsOnBlur = () => {
    const clamped = clampRetestRounds(draft.retestMaxRounds);
    if (clamped !== draft.retestMaxRounds) dispatch(setDraft({ retestMaxRounds: clamped }));
  };

  const getFileExtension = (filename: string) => {
    const idx = filename.lastIndexOf('.');
    return idx >= 0 ? filename.slice(idx + 1).toLowerCase() : '';
  };

  const openUploadPanel = () => {
    dispatch(resetUploadStatus());
    setUploadName('');
    setUploadDescription('');
    setUploadFile(null);
    setUploadFileError(null);
    setDatasetTab('upload');
  };

  const handleUploadFileChange = (file: File | null) => {
    setUploadFile(file);
    if (!file) {
      setUploadFileError(null);
      return;
    }
    const ext = getFileExtension(file.name);
    if (!SUPPORTED_UPLOAD_EXTENSIONS.includes(ext)) {
      setUploadFileError('Unsupported file type. Please choose a .json, .jsonl, .arrow, or .parquet file.');
    } else {
      setUploadFileError(null);
    }
  };

  const canUpload =
    Boolean(uploadName.trim()) && Boolean(uploadFile) && !uploadFileError && Boolean(draft.type) && !datasetUploading;

  const submitUpload = async () => {
    if (!uploadFile || !canUpload) return;

    // Hermes uploads (Agent type, agentFramework selected) go through
    // /upload-jsonl (for .jsonl files, which also needs category: 'Agents')
    // or /upload (any other supported extension) — both variants expect
    // eval_type: 'agent' rather than the wizard's internal 'agent_custom'
    // dataset-type discriminator. Every other case (Model, RAG, Agent
    // benchmark with no framework) keeps sending datasetType unchanged.
    const isHermesUpload = isAgentWithFramework;
    const uploadFileExt = getFileExtension(uploadFile.name);

    const result = await dispatch(
      uploadDataset({
        file: uploadFile,
        name: uploadName.trim(),
        description: uploadDescription.trim(),
        evalType: isHermesUpload ? 'agent' : datasetType,
        ...(isHermesUpload && uploadFileExt === 'jsonl' ? { category: 'Agents' } : {}),
      })
    );
    if (uploadDataset.fulfilled.match(result)) {
      dispatch(setDraft({ dataset: result.payload.id }));
      setDatasetTab('browse');
    }
  };

  // ---- (5) Model type + non-custom dataset ⇒ hide metrics & judge ---------
  const isCustomDataset = (suite as any)?.dataset_type === 'custom';
  const modelHidesMetrics = draft.type === 'model' && Boolean(suite) && !isCustomDataset;

  // Agent type with no framework selected (draft.agentFramework null) maps
  // to POST /agent-benchmark/run, which only ever accepts dataset_id,
  // model_ids, evaluation_name, run_samples — there's no metrics or judge
  // concept for this path at all, so the Metrics step (and the Test
  // Suite step's Upload tab, further below) simplify down the same way
  // the Model + standard-dataset case does.
  // Harness mode (POST /evaluations, eval_type 'harness') has no metric
  // picker either: its Metrics step shows only n_tasks, timeout and judge.
  const isAgentBenchmarkNoFramework = draft.type === 'agent' && !draft.agentFramework && !draft.agentHarness;
  const hideMetricsStep = modelHidesMetrics || isAgentBenchmarkNoFramework || Boolean(isHarness);

  // RAG datasets are always pre-built retrieval corpora — there's no
  // "upload your own" flow for them (only Top K applies, further below).
  // Same for the harness: its suites are curated (the in-house set is
  // maintained by the team), so no upload there either.
  const isRag = draft.type === 'rag';
  const hideUploadTab = isAgentBenchmarkNoFramework || isRag || isHarness;

  // The Upload tab isn't offered for Agent benchmarks with no framework
  // selected, or for RAG (see Test Suite step below) — if the user had it
  // open and then goes back and changes type/framework into one of those
  // states, snap back to Browse so there's no dangling reference to a
  // hidden tab.
  useEffect(() => {
    if (hideUploadTab && datasetTab === 'upload') {
      setDatasetTab('browse');
    }
  }, [hideUploadTab, datasetTab]);

  // Clear any selected metrics the moment this simplified mode kicks in, so
  // neither the manifest nor the launch payload carries stale selections.
  useEffect(() => {
    if (hideMetricsStep && draft.metrics.length > 0) {
      dispatch(setDraft({ metrics: [] }));
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [hideMetricsStep]);

  const selectedModels = draft.models.map((id) => models.find((m) => m?.id === id)).filter(Boolean) as typeof models;
  const judgeModel = draft.judgeModelId ? models.find((m) => m?.id === draft.judgeModelId) : null;

  // Agent type WITH a framework selected (draft.agentFramework truthy, e.g.
  // Hermes) maps to POST /agent-benchmark/run-multi — used below to pick
  // the right upload payload shape, not for judge-related logic anymore
  // (see the always-on judge model requirement, further below).
  const isAgentWithFramework = draft.type === 'agent' && Boolean(draft.agentFramework) && !draft.agentHarness;

  const isModelSelectable = (modelId: string) => healthById?.[modelId] === 'success';

  // Selected models (that are still on screen in Step 3) whose health isn't
  // confirmed 'success' right now — e.g. a selection carried over from an
  // earlier visit to this step whose check is re-running, never ran, or
  // failed. Step 3 can't be continued past until this is empty, so a
  // stale selection doesn't let someone proceed with an unverified model.
  const selectedModelsNotReady = draft.models.filter(
    (id) =>
      availableModels.some((m) => m.id === id) && !(healthById?.[id] === 'success' && verifiedModelIds[id])
  );
  const selectedModelsChecking = selectedModelsNotReady.some((id) => healthById?.[id] !== 'failed');

  // Judge model options — every model that's actually usable (health check
  // passed) AND belongs to a currently-selected provider, regardless of
  // whether the model itself was picked in Step 3 for evaluation (judge
  // selection is independent of that). Scoped to availableModels
  // (draft.providers-filtered) rather than the full model list — a model
  // whose provider gets unselected back in Step 2 needs to disappear from
  // here too, not linger as a stale option.
  //
  // Only LLM-category models can act as a judge — Embedding and Reranker
  // models (which RAG's Models step lists alongside LLMs) can't grade
  // anything, so they're excluded here for every eval type.
  const judgeCandidateModels = useMemo(
    () =>
      availableModels.filter(
        (m) => (m?.category ?? '').toLowerCase() === 'llm' && isModelSelectable(m?.id)
      ),
    [availableModels, healthById]
  );

  const filteredJudgeModels = useMemo(
    () => judgeCandidateModels.filter((m) => (m?.name ?? '').toLowerCase().includes(judgeSearch.trim().toLowerCase())),
    [judgeCandidateModels, judgeSearch]
  );

  // Auto-scrolls down to the launch error message on the Review & Launch
  // step whenever a launch attempt fails — the error renders at the very
  // bottom of that step's content, below the whole review summary, so
  // without this the person has to notice it needs scrolling themselves.
  const launchErrorRef = useRef<HTMLParagraphElement | null>(null);
  useEffect(() => {
    if (launchError && step === totalSteps - 1) {
      launchErrorRef.current?.scrollIntoView({ behavior: 'smooth', block: 'end' });
    }
  }, [launchError, step, totalSteps]);

  useEffect(() => {
    if (draft.judgeModelId && !judgeCandidateModels.some((m) => m.id === draft.judgeModelId)) {
      dispatch(setDraft({ judgeModelId: null }));
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [judgeCandidateModels, draft.judgeModelId]);

  const toggleModel = (modelId: string) => {
    const alreadySelected = draft.models.includes(modelId);
    if (!alreadySelected && !isModelSelectable(modelId)) return;
    dispatch(setDraft({ models: toggle(draft.models, modelId) }));
    if (alreadySelected) {
      // Deselecting — drop its retry config so draft.modelRetryConfig
      // always mirrors draft.models exactly.
      const next = { ...draft.modelRetryConfig };
      delete next[modelId];
      dispatch(setDraft({ modelRetryConfig: next }));
    } else if (!draft.modelRetryConfig[modelId]) {
      // Selecting — seed defaults so the payload always has an entry for
      // every selected model, even if the user never touches the fields.
      dispatch(
        setDraft({
          modelRetryConfig: { ...draft.modelRetryConfig, [modelId]: { ...DEFAULT_MODEL_RETRY_CONFIG } },
        })
      );
    }
  };

  // RAG-only variant of toggleModel: models are grouped by category into
  // one column each (see modelsByCategory below), and exactly one model
  // per category is required — so selecting a model here also deselects
  // any other model already chosen from the SAME category (categoryIds),
  // while selections in every other category are left untouched. Clicking
  // the currently-selected model in a category deselects it, same as
  // toggleModel.
  const toggleModelForCategory = (modelId: string, categoryIds: string[]) => {
    const alreadySelected = draft.models.includes(modelId);
    if (!alreadySelected && !isModelSelectable(modelId)) return;

    const categoryIdSet = new Set(categoryIds);
    const nextModels = alreadySelected
      ? draft.models.filter((id) => id !== modelId)
      : [...draft.models.filter((id) => !categoryIdSet.has(id)), modelId];

    // Keep modelRetryConfig in sync with the new selection: drop entries
    // for anything this action removed from the category, seed a default
    // for the newly-picked model (if it doesn't already have one).
    const nextRetryConfig = { ...draft.modelRetryConfig };
    if (alreadySelected) {
      delete nextRetryConfig[modelId];
    } else {
      draft.models.filter((id) => categoryIdSet.has(id) && id !== modelId).forEach((id) => delete nextRetryConfig[id]);
      if (!nextRetryConfig[modelId]) nextRetryConfig[modelId] = { ...DEFAULT_MODEL_RETRY_CONFIG };
    }

    dispatch(setDraft({ models: nextModels, modelRetryConfig: nextRetryConfig }));
  };

  // Shared model-card renderer — used by both the normal grid (Model/Agent,
  // and RAG's own toggle behavior isn't baked in here) and the RAG
  // per-category columns below. `onToggle` is whichever selection rule
  // applies (toggleModel vs. toggleModelForCategory); everything else
  // about the card (health check, stats, retry/timeout panel) is
  // identical either way.
  // inlineRetry: show the per-model retry/timeout fields inside the card
  // (RAG columns). The Model/Agent view passes false — those fields live in
  // the "In this run" side panel instead.
  const renderModelCard = (m: Model, onToggle: () => void, inlineRetry = true) => {
    const on = draft.models.includes(m.id);
    const health: HealthStatus = healthById?.[m.id] ?? 'idle';
    const selectable = health === 'success';
    const caps = (m as any).capabilities as string[] | undefined;
    const inputPrice = (m as any).input_price as number | null | undefined;
    const outputPrice = (m as any).output_price as number | null | undefined;
    const accuracy = (m as any).accuracy_score as number | null | undefined;
    const providerName = providers.find((p) => p?.id === m.provider_id)?.name ?? m.provider_id;
    // Why this card can't be selected yet. Shown as a line inside the card in
    // the RAG columns; in the Model/Agent grid it's the card's tooltip
    // instead, so every card keeps the same content and the same size.
    const lockedHint =
      !selectable && !on
        ? health === 'loading'
          ? 'Waiting for health check to complete…'
          : health === 'failed'
            ? 'This model failed its health check and can\u2019t be selected.'
            : 'Waiting in the queue for its health check. Use the badge to check it now.'
        : undefined;

    // Health badge / action — shared by both card layouts below.
    const healthBadge = (
      <>
        {health === 'success' && (
          <span className={`${styles['ev__health-badge']} ${styles['ev__health-badge--success']}`}>
            <ShieldCheck size={12} /> Available
          </span>
        )}
        {health === 'failed' && (
          <button
            type="button"
            className={`${styles['ev__health-badge']} ${styles['ev__health-badge--failed']}`}
            onClick={(e) => {
              e.stopPropagation();
              runHealthCheck(m.id);
            }}
            title="Retry health check"
          >
            <ShieldAlert size={12} /> Unavailable
          </button>
        )}
        {health === 'loading' && (
          <span className={`${styles['ev__health-badge']} ${styles['ev__health-badge--loading']}`}>
            <Loader2 size={12} className={styles.ev__spin} /> Checking…
          </span>
        )}
        {health === 'idle' && (
          <button
            type="button"
            className={styles['ev__health-check-btn']}
            onClick={(e) => {
              e.stopPropagation();
              runHealthCheck(m.id);
            }}
          >
            <HeartPulse size={12} /> {step === 3 ? 'Queued · check now' : 'Check health'}
          </button>
        )}
      </>
    );

    // Model / Agent grid: same card design as the Test Suite step — header
    // (selection control, icon tile, name), tags, a labelled chip section,
    // and a footer of figures. Retries and timeout live in the side panel.
    if (!inlineRetry) {
      return (
        <div
          key={m.id}
          role="button"
          tabIndex={0}
          className={`${styles.ev__srow} ${styles['ev__srow--model']} ${on ? styles['ev__srow--on'] : ''} ${
            !selectable && !on ? styles['ev__srow--locked'] : ''
          } ${health === 'loading' ? styles['ev__mcard--checking'] : ''}`}
          onClick={onToggle}
          onKeyDown={(e) => {
            if (e.key === 'Enter' || e.key === ' ') {
              e.preventDefault();
              onToggle();
            }
          }}
          aria-pressed={on}
          aria-disabled={!selectable && !on}
          title={lockedHint}
        >
          <div className={styles['ev__srow-head']}>
            <span className={`${styles.ev__check} ${on ? styles['ev__check--on'] : ''}`}>
              {on && <Check size={11} strokeWidth={3} />}
            </span>
            <span className={styles['ev__srow-name']} title={m.name || 'Unnamed model'}>
              {m.name || 'Unnamed model'}
            </span>
          </div>

          <div className={styles['ev__srow-tags']}>
            <span className={`${styles.ev__pilltag} ${styles['ev__pilltag--muted']}`}>{providerName}</span>
            {m.category && <span className={`${styles.ev__pilltag} ${styles['ev__pilltag--muted']}`}>{m.category}</span>}
            <span className={styles['ev__srow-health']}>{healthBadge}</span>
          </div>

          <div className={styles['ev__srow-subs']}>
            <span className={styles['ev__srow-k']}>Capabilities</span>
            <div className={styles['ev__srow-chips']}>
              {caps && caps.length > 0 ? (
                <>
                  {caps.slice(0, 4).map((c) => (
                    <span key={c} className={styles.ev__cap}>
                      {c}
                    </span>
                  ))}
                  {caps.length > 4 && (
                    <span className={styles.ev__cap} title={caps.slice(4).join(', ')}>
                      +{caps.length - 4} more
                    </span>
                  )}
                </>
              ) : (
                <span className={styles['ev__srow-none']}>Not listed</span>
              )}
            </div>
          </div>

          <div className={styles['ev__srow-side']}>
            <div className={styles.ev__stat}>
              <span className={styles['ev__stat-k']}>Context</span>
              <span className={styles['ev__stat-v']}>{formatContextWindow(m.context_window)}</span>
            </div>
            <div className={styles.ev__stat}>
              <span className={styles['ev__stat-k']}>Input /1M</span>
              <span className={styles['ev__stat-v']}>{formatPrice(inputPrice)}</span>
            </div>
            <div className={styles.ev__stat}>
              <span className={styles['ev__stat-k']}>Output /1M</span>
              <span className={styles['ev__stat-v']}>{formatPrice(outputPrice)}</span>
            </div>
            {typeof accuracy === 'number' && Number.isFinite(accuracy) && (
              <div className={styles.ev__stat}>
                <span className={styles['ev__stat-k']}>Accuracy</span>
                <span className={styles['ev__stat-v']}>{accuracy.toFixed(1)}%</span>
              </div>
            )}
          </div>
        </div>
      );
    }

    return (
      // Not a <button> — it contains a nested "Check health" control, so
      // it's a clickable div with keyboard support instead (nested
      // interactive elements aren't valid HTML).
      <div
        key={m.id}
        role="button"
        tabIndex={0}
        className={`${styles.ev__mcard} ${on ? styles['ev__mcard--on'] : ''} ${
          !selectable && !on ? styles['ev__mcard--locked'] : ''
        } ${health === 'loading' ? styles['ev__mcard--checking'] : ''}`}
        onClick={onToggle}
        onKeyDown={(e) => {
          if (e.key === 'Enter' || e.key === ' ') {
            e.preventDefault();
            onToggle();
          }
        }}
        aria-pressed={on}
        aria-disabled={!selectable && !on}
      >
        <div className={styles['ev__mcard-top']}>
          <div className={styles['ev__mcard-name']}>{m.name || 'Unnamed model'}</div>
          {on && (
            <span className={styles['ev__mcard-mark']}>
              <Check size={12} strokeWidth={3} />
            </span>
          )}
        </div>

        {/* Provider name + health badge, same line, badge on the right */}
        <div className={styles['ev__mcard-provider-row']}>
          <span className={styles['ev__mcard-provider']}>{providerName}</span>
          {healthBadge}
        </div>

        {caps && caps.length > 0 && (
          <div className={styles.ev__caps}>
            {caps.slice(0, 3).map((c) => (
              <span key={c} className={styles.ev__cap}>
                {c}
              </span>
            ))}
          </div>
        )}
        <div className={styles['ev__mcard-stats']}>
          <span className={styles.ev__stat}>
            <span className={styles['ev__stat-k']}>Context</span>
            <span className={styles['ev__stat-v']}>{formatContextWindow(m.context_window)}</span>
          </span>
          {(inputPrice !== undefined || outputPrice !== undefined) && (
            <span className={styles.ev__stat}>
              <span className={styles['ev__stat-k']}>Price /1M</span>
              <span className={styles['ev__stat-v']}>
                {formatPrice(inputPrice)}/{formatPrice(outputPrice)}
              </span>
            </span>
          )}
          {typeof accuracy === 'number' && Number.isFinite(accuracy) && (
            <span className={styles.ev__stat}>
              <span className={styles['ev__stat-k']}>Accuracy</span>
              <span className={styles['ev__stat-v']}>{accuracy.toFixed(1)}%</span>
            </span>
          )}
        </div>

        {inlineRetry && lockedHint && <p className={styles['ev__mcard-hint']}>{lockedHint}</p>}

        {/* Per-model retry/timeout — only rendered once the card is
            selected AND the user has chosen "Individually" mode (in
            "Apply to all" mode, the shared config above the grid covers
            every selected model, so no per-card panel is needed at all).
            Unselected cards stay compact since this only exists in the
            DOM for selected ones — &__grid's align-items: start keeps the
            taller selected card from stretching its unselected neighbors
            in the same row. stopPropagation on the wrapper (and the
            inputs themselves) keeps clicks here from also toggling the
            card's selection via the outer onClick. */}
        {inlineRetry && on && draft.retryConfigMode === 'individual' && (
          <div
            className={styles['ev__mcard-retry']}
            onClick={(e) => e.stopPropagation()}
            onKeyDown={(e) => e.stopPropagation()}
          >
            <div className={styles['ev__mcard-retry-fields']}>
              <div className={styles['ev__mcard-retry-field']}>
                <label>Max retries</label>
                <input
                  type="number"
                  min={MIN_MAX_RETRIES}
                  max={MAX_MAX_RETRIES}
                  value={displayNumInput(draft.modelRetryConfig[m.id]?.max_retries ?? DEFAULT_MAX_RETRIES)}
                  onChange={(e) => updateModelRetryConfig(m.id, 'max_retries', parseNumInput(e.target.value))}
                  onBlur={() => clampModelRetryConfig(m.id, 'max_retries')}
                />
              </div>
              <div className={styles['ev__mcard-retry-field']}>
                <label>Timeout (s)</label>
                <input
                  type="number"
                  min={MIN_TIMEOUT}
                  max={MAX_TIMEOUT}
                  value={displayNumInput(draft.modelRetryConfig[m.id]?.timeout ?? DEFAULT_TIMEOUT)}
                  onChange={(e) => updateModelRetryConfig(m.id, 'timeout', parseNumInput(e.target.value))}
                  onBlur={() => clampModelRetryConfig(m.id, 'timeout')}
                />
              </div>
            </div>
            <p className={styles['ev__mcard-retry-hint']}>
              <Info size={11} /> Retries {MIN_MAX_RETRIES}–{MAX_MAX_RETRIES} · Timeout {MIN_TIMEOUT}
              –{MAX_TIMEOUT}s
            </p>
          </div>
        )}
      </div>
    );
  };

  // Update a selected model's retry config field while the user is typing —
  // stores exactly what's on screen (no clamping) so intermediate/out-of-
  // range values while typing (e.g. clearing the field, or typing "6" on
  // the way to "65") aren't immediately overwritten and don't fight the
  // user's keystrokes. Range is enforced on blur (see below). Clicks/
  // keystrokes inside the config panel call e.stopPropagation() so they
  // don't also toggle the card's selection (see the card's onClick).
  const updateModelRetryConfig = (modelId: string, field: keyof ModelRetryConfig, raw: number) => {
    const current = draft.modelRetryConfig[modelId] || { ...DEFAULT_MODEL_RETRY_CONFIG };
    const safe = raw;
    dispatch(
      setDraft({
        modelRetryConfig: { ...draft.modelRetryConfig, [modelId]: { ...current, [field]: safe } },
      })
    );
  };

  // Clamps a selected model's retry config field into its valid range —
  // called on blur, once the user has finished typing.
  const clampModelRetryConfig = (modelId: string, field: keyof ModelRetryConfig) => {
    const current = draft.modelRetryConfig[modelId] || { ...DEFAULT_MODEL_RETRY_CONFIG };
    const clamped = clampRetryField(field, current[field]);
    if (clamped === current[field]) return;
    dispatch(
      setDraft({
        modelRetryConfig: { ...draft.modelRetryConfig, [modelId]: { ...current, [field]: clamped } },
      })
    );
  };

  // Same pattern as above, but for the single shared "apply to all" config
  // used when retryConfigMode === 'all'.
  const updateRetryConfigAll = (field: keyof ModelRetryConfig, raw: number) => {
    const safe = raw;
    dispatch(setDraft({ retryConfigAll: { ...draft.retryConfigAll, [field]: safe } }));
  };

  const clampRetryConfigAll = (field: keyof ModelRetryConfig) => {
    const clamped = clampRetryField(field, draft.retryConfigAll[field]);
    if (clamped === draft.retryConfigAll[field]) return;
    dispatch(setDraft({ retryConfigAll: { ...draft.retryConfigAll, [field]: clamped } }));
  };

  // Why the current step can't be continued yet — null means good to go.
  // Same rules as the old canGo(), but each one carries its reason, shown
  // next to the (disabled) Next button.
  const stepBlocker = (): string | null => {
    if (step === 0) return draft.name.trim() ? null : 'Give the run a name.';
    if (step === 1) {
      if (!draft.type) return 'Choose a system under test.';
      if (isHarness && draft.harnessAgents.length === 0) return 'Select at least one agent.';
      return null;
    }
    if (step === 2) return draft.providers.length > 0 ? null : 'Select at least one provider.';
    if (step === 3) {
      if (modelsLoading || !modelsFetchedThisVisit) return 'Loading models…';
      if (draft.type === 'rag') {
        const countIn = (cat: string) =>
          (modelsByCategory.get(cat) ?? []).filter((m) => draft.models.includes(m.id)).length;
        if (countIn('Embedding') !== 1 || countIn('Reranker') !== 1 || countIn('LLM') === 0) {
          return 'Select one Embedding, one Reranker and at least one LLM.';
        }
      } else if (draft.models.length === 0) {
        return 'Tick at least one model.';
      }
      if (selectedModelsNotReady.length > 0) {
        const id = selectedModelsNotReady[0];
        const name = models.find((m) => m?.id === id)?.name || id;
        return healthById?.[id] === 'failed'
          ? `${name} failed its health check. Retry it or untick it.`
          : `Waiting for the health check on ${name}.`;
      }
      return null;
    }
    if (step === 4) {
      if (isHarness) {
        if (selectedHarnessSuites.length === 0) return 'Select at least one suite.';
        if (harnessCatErrors.length > 0) return "Couldn't load task categories. Retry from the Task categories panel.";
        if (selectedHarnessSuites.some(harnessCatsPending)) return 'Loading task categories…';
        if (selectedHarnessSuites.some(isHarnessSuiteEmpty)) {
          return 'Untick the suites that have no questions.';
        }
        if (harnessCategories.length > 0 && draft.subgroup.length === 0) return 'Select at least one task category.';
        return null;
      }
      if (!draft.dataset) return 'Select a test suite.';
      if ((suite?.question_count ?? 0) <= 0) return 'This suite has no questions. Pick another.';
      return null;
    }
    if (step === 5) {
      const metricsAvailable = !hideMetricsStep && (metricsCatalog.length > 0 || customMetricsForType.length > 0);
      if (metricsAvailable && draft.metrics.length === 0) {
        return isHarness ? 'Select at least one scorer.' : 'Select at least one metric.';
      }
      if (!isHarness && !draft.judgeModelId) return 'Select a judge model.';
      const retestApplies =
        draft.type === 'model' || draft.type === 'rag' || (draft.type === 'agent' && Boolean(draft.agentFramework));
      if (retestApplies && draft.retestOnWrong && !draft.retestVerifyMetric) {
        return 'Pick a verify metric for Retest on wrong.';
      }
      if (isHarness) {
        if (Number.isNaN(draft.runSamples) || draft.runSamples < 1) return 'Enter n_tasks (at least 1).';
        if (draft.runSamples > harnessMaxTasks) {
          return `n_tasks can't be more than ${harnessMaxTasks.toLocaleString()}, the tasks in the selected categories.`;
        }
        if (Number.isNaN(harnessTimeout) || harnessTimeout < MIN_HARNESS_TIMEOUT || harnessTimeout > MAX_HARNESS_TIMEOUT) {
          return `Timeout must be ${MIN_HARNESS_TIMEOUT} to ${MAX_HARNESS_TIMEOUT} seconds.`;
        }
        if (harborMetricsStatus === 'loading' || harborMetricsStatus === 'idle') return 'Loading metrics…';
        if (harborMetricsStatus === 'error') return 'Metrics failed to load. Retry to continue.';
        if (harborMetrics.length > 0 && selectedHarborDimensions.length === 0) return 'Select at least one metric.';
      }
      return null;
    }
    return null;
  };
  const blocker = stepBlocker();
  const canGo = () => blocker === null;

  const goNext = () => {
    if (!canGo()) return;
    setStep((s) => Math.min(totalSteps - 1, s + 1));
  };
  // Navigating backward away from the Metrics step clears any instruction
  // that was there — whether typed or generated — so coming back to it
  // later (after e.g. changing the dataset or models on an earlier step)
  // never shows a stale instruction that no longer matches the current
  // selections. Forward navigation (goNext, and reaching Review) leaves it
  // untouched, since that's the normal "continue with what I have" path.
  const goBack = () => {
    if (step === 5) dispatch(setDraft({ instruction: '' }));
    setStep((s) => Math.max(0, s - 1));
  };
  const goToStep = (target: number) => {
    if (target < step) {
      if (step === 5) dispatch(setDraft({ instruction: '' }));
      setStep(target);
    }
  };

  // ---- (3) & (4) launch: three different endpoints depending on type ------
  const launch = async () => {
    const dataset = datasets.find((d) => d?.id === draft.dataset);
    const judgeModelObj = draft.judgeModelId ? models.find((m) => m?.id === draft.judgeModelId) : undefined;

    // Multimodal pre-flight — only when the selected dataset carries
    // images (has_images, from GET /datasets?eval_type={type}). Checks
    // every selected model PLUS the judge model against POST /models/
    // check-multimodal before creating the evaluation at all: a non-2xx
    // response means at least one of them can't handle image input, so
    // the create/run call below is skipped entirely and the error is
    // surfaced the same way a launch failure normally is. Applies equally
    // to Model, Agent, and RAG — done once here, before branching into
    // whichever of the three endpoints this draft.type ends up calling.
    // Harness: any of the picked suites carrying images triggers the check.
    const selectedHasImages = isHarness
      ? selectedHarnessSuites.some((s) => s.has_images)
      : Boolean((dataset as any)?.has_images);
    if (selectedHasImages) {
      const multimodalModelIds = Array.from(
        new Set([...draft.models, ...(draft.judgeModelId ? [draft.judgeModelId] : [])])
      );
      dispatch(setLaunchError(null));
      dispatch(setLaunching(true));
      try {
        await evaluationsApi.checkMultimodal(multimodalModelIds);
      } catch (err) {
        const detail =
          (err as { response?: { data?: { detail?: string } } })?.response?.data?.detail ||
          (err as Error)?.message ||
          'One or more selected models cannot handle this dataset\u2019s images.';
        dispatch(setLaunchError(detail));
        dispatch(setLaunching(false));
        return;
      }
    }

    // Change: "Full" mode means "use the whole dataset" — for the agent
    // benchmark endpoints the backend contract for that is run_samples: 0.
    const effectiveRunSamples =
      draft.runSamplesMode === 'full' || Number.isNaN(draft.runSamples) ? 0 : draft.runSamples;
    // For POST /evaluations (Model/RAG) specifically, "Full" sends
    // run_samples as null — the backend's contract for "use the whole
    // dataset" on this endpoint, distinct from the agent-benchmark
    // endpoints above which use 0 for the same concept.
    const createEvalRunSamples: number | null =
      draft.runSamplesMode === 'full' ? null : Number.isNaN(draft.runSamples) ? 0 : draft.runSamples;

    let result: any;

    // Custom metrics (their `id`s) are a subset of whichever metrics list
    // applies — draft.metrics mixes built-in names and custom ids together
    // (see customMetricIdSet above), so this pulls out just the custom
    // ones to send as the additive selected_metric_ids field. Only added to
    // the payload when non-empty.
    const selectedMetricIdsFor = (effectiveMetrics: string[]): Pick<CreateEvaluationRequest, 'selected_metric_ids'> => {
      const ids = effectiveMetrics.filter((m) => customMetricIdSet.has(m));
      return ids.length > 0 ? { selected_metric_ids: ids } : {};
    };

    // Same "Apply to all" / "Individually" shape used for the Model/RAG
    // create-evaluation payload below — reused here for the two
    // agent-benchmark endpoints so retry/timeout behaves identically
    // regardless of which API call the Agent step ends up making.
    // Clamped defensively in case a field is still mid-edit when Launch
    // is clicked.
    const retryConfigPayload: Pick<CreateEvaluationRequest, 'max_retries' | 'timeout' | 'model_retry_config'> =
      draft.retryConfigMode === 'all'
        ? clampModelRetryConfigValue(draft.retryConfigAll)
        : {
            model_retry_config: draft.models.reduce<Record<string, ModelRetryConfig>>((acc, id) => {
              acc[id] = clampModelRetryConfigValue(draft.modelRetryConfig[id] || DEFAULT_MODEL_RETRY_CONFIG);
              return acc;
            }, {}),
          };

    // Retest on Wrong — Model and RAG always; Agent only when a framework
    // is selected (POST /agent-benchmark/run has no metrics-related
    // payload at all, so this stays {} there). retest_on_wrong is always
    // sent once applicable; retest_max_rounds/retest_verify_metric only
    // when it's true. Computed once here and reused for both the
    // Model/RAG create-eval payload and the run-multi payload below, so
    // the two stay in sync.
    const retestApplies =
      draft.type === 'model' || draft.type === 'rag' || (draft.type === 'agent' && Boolean(draft.agentFramework));
    const retestPayload: Pick<CreateEvaluationRequest, 'retest_on_wrong' | 'retest_max_rounds' | 'retest_verify_metric'> =
      retestApplies
        ? {
            retest_on_wrong: draft.retestOnWrong,
            ...(draft.retestOnWrong
              ? {
                  retest_max_rounds: clampRetestRounds(draft.retestMaxRounds),
                  ...(draft.retestVerifyMetric ? { retest_verify_metric: draft.retestVerifyMetric } : {}),
                }
              : {}),
          }
        : {};

    if (isHarness) {
      // POST /evaluations (then /evaluations/{id}/start) — harness evaluation.
      // Top-level fields are fixed as agreed with the backend; only name,
      // model_ids and harbor_config vary. harbor_config: dataset_source,
      // registry_*, agent and n_concurrent_trails are fixed for now
      // (HARBOR_CONFIG_FIXED); task_names = the BFCL categories ticked on the
      // Test Suite step; n_tasks and timeout come from the Metrics step.
      // The top-level timeout (120) is separate from harbor_config.timeout.
      const nTasks = Math.min(harnessMaxTasks, Math.max(1, Number.isNaN(draft.runSamples) ? 1 : draft.runSamples));
      result = await dispatch(
        runAgentHarness({
          name: draft.name,
          description: null,
          eval_type: 'harness',
          dataset_id: null,
          datasets_config: [],
          benchmark: null,
          model_ids: draft.models,
          selected_metrics: [],
          selected_metrics_ids: [],
          run_samples: null,
          selected_category: [],
          instruction: null,
          max_retries: 2,
          timeout: 120,
          model_retry_config: null,
          retest_on_wrong: false,
          retest_max_round: 3,
          retest_verify_metric: null,
          harbor_config: {
            ...HARBOR_CONFIG_FIXED,
            task_names: draft.subgroup.filter((c) => harnessCategories.includes(c)),
            n_tasks: nTasks,
            timeout: clampHarnessTimeout(harnessTimeout),
            dimensions: selectedHarborDimensions,
          },
        })
      );
    } else if (draft.type === 'agent' && !draft.agentFramework) {
      // POST /agent-benchmark/run
      result = await dispatch(
        runAgentBenchmark({
          dataset_id: dataset?.id || '',
          model_ids: draft.models,
          evaluation_name: draft.name,
          run_samples: effectiveRunSamples,
          ...retryConfigPayload,
        })
      );
    } else if (draft.type === 'agent' && draft.agentFramework) {
      // POST /agent-benchmark/run-multi
      result = await dispatch(
        runAgentBenchmarkMulti({
          dataset_id: dataset?.id || '',
          model_ids: draft.models,
          evaluation_name: draft.name,
          selected_metrics: draft.metrics,
          ...selectedMetricIdsFor(draft.metrics),
          selected_categories: draft.subgroup,
          run_samples: effectiveRunSamples,
          ...retryConfigPayload,
          ...retestPayload,
        })
      );
    } else {
      // POST /evaluations then /evaluations/{id}/start — Model or RAG

      // The Models step's "Apply to all" / "Individually" toggle decides
      // whether retry/timeout for the judge model comes from the shared
      // config or from that specific model's own entry (falling back to
      // defaults if the judge model was never one of the selected models,
      // so it never got its own individual entry). Clamped defensively in
      // case a field is still mid-edit (not yet blurred) when Launch is
      // clicked.
      const judgeRetryConfig: ModelRetryConfig = clampModelRetryConfigValue(
        draft.retryConfigMode === 'all'
          ? draft.retryConfigAll
          : (draft.judgeModelId && draft.modelRetryConfig[draft.judgeModelId]) || DEFAULT_MODEL_RETRY_CONFIG
      );

      // RAG-only — split draft.models (which holds the Embedding, Reranker,
      // AND LLM selections all together, same as any other type) back out
      // by category for the payload: model_ids carries only the LLM
      // selection(s), Embedding/Reranker each go in their own dedicated
      // field instead. canGo's step-3 check already guarantees exactly one
      // Embedding and one Reranker are selected by the time launch() runs.
      const ragEmbeddingId = isRag
        ? draft.models.find((id) => (modelsByCategory.get('Embedding') ?? []).some((m) => m.id === id))
        : undefined;
      const ragRerankerId = isRag
        ? draft.models.find((id) => (modelsByCategory.get('Reranker') ?? []).some((m) => m.id === id))
        : undefined;
      const ragLlmIds = isRag
        ? draft.models.filter((id) => (modelsByCategory.get('LLM') ?? []).some((m) => m.id === id))
        : draft.models;

      const payload: CreateEvaluationRequest = {
        name: draft.name,
        eval_type: draft.type || '',
        dataset_id: dataset?.id || '',
        // RAG doesn't use `benchmark` — omitted entirely for that type
        // rather than sent as the dataset name (or null), matching how
        // top_k is likewise only ever included for RAG below.
        ...(isRag ? {} : { benchmark: dataset?.name || undefined }),
        model_ids: ragLlmIds,
        ...(isRag ? { embedding_model_id: ragEmbeddingId, reranker_model_id: ragRerankerId } : {}),
        // Exactly one of these two shapes, matching retryConfigMode:
        //   'all'        -> shared top-level max_retries/timeout
        //   'individual' -> model_retry_config, one entry per model, seeded
        //                   with defaults as soon as a model is selected
        //                   (see toggleModel) so it's always fully populated.
        // Same retryConfigPayload used for the agent-benchmark endpoints
        // above, so retry/timeout behaves identically across all launch
        // paths (Model/RAG create-eval, and both agent-benchmark calls).
        ...retryConfigPayload,
        selected_metrics: hideMetricsStep ? [] : draft.metrics,
        ...selectedMetricIdsFor(hideMetricsStep ? [] : draft.metrics),
        run_samples: createEvalRunSamples,
        selected_category: draft.subgroup.length > 0 ? draft.subgroup : dataset ? [dataset.category] : undefined,
        // Judge model is mandatory now (see canGo's step-5 check), so
        // draft.judgeModelId is always set by the time launch() runs — the
        // {} fallback is just defensive. max_retries/timeout mirror
        // whichever value applies per judgeRetryConfig above.
        judge_config: draft.judgeModelId
          ? {
              model_id: draft.judgeModelId,
              base_url: judgeModelObj?.base_url || '',
              api_key: draft.judgeModelId,
              max_retries: judgeRetryConfig.max_retries,
              timeout: judgeRetryConfig.timeout,
            }
          : {},
        // RAG-only — how many retrieved documents to consider per query.
        // Omitted entirely for Model/Agent rather than sent as undefined,
        // so it doesn't show up as a spurious key in the request body.
        ...(isRag ? { top_k: draft.topK } : {}),
        // Optional — omitted entirely (rather than sent as an empty
        // string) when the user hasn't typed or generated one.
        ...(draft.instruction.trim() ? { instruction: draft.instruction.trim() } : {}),
        // Model and RAG — Metrics step's "Retest on Wrong" control (see
        // retestApplies above). Same retestPayload used for the run-multi
        // call above, so Agent-with-framework gets it too.
        ...retestPayload,
      };
      result = await dispatch(launchEvaluation(payload));
    }

    const succeeded =
      launchEvaluation.fulfilled.match(result) ||
      runAgentBenchmark.fulfilled.match(result) ||
      runAgentBenchmarkMulti.fulfilled.match(result) ||
      runAgentHarness.fulfilled.match(result);

    if (succeeded) {
      setToast(true);
      setTimeout(() => {
        setToast(false);
        navigate('/app/history');
      }, 2000);
    }
  };


  // ---- live Run Manifest values (one per step) ----------------------------
  const providerNames = draft.providers.map((id) => providers.find((p) => p?.id === id)?.name || id);
  const mf = (value: string, filled: boolean) => ({ value: filled ? value : 'Not set', empty: !filled });
  const typeLabel = TYPE_OPTIONS.find((o) => o.value === draft.type)?.label ?? '';
  const frameworkTitle = draft.agentFramework ? AGENT_FRAMEWORKS.find((f) => f.id === draft.agentFramework)?.title : null;
  const harnessAgentTitles = draft.harnessAgents.map((id) => HARNESS_AGENTS.find((a) => a.id === id)?.title || id);
  // Run matrix (Review step + manifest): every agent runs every selected
  // model on every selected suite — that's the scorecard's grain.
  const harnessRunCount = draft.harnessAgents.length * draft.models.length * draft.harnessSuiteIds.length;
  const typeManifestValue = isHarness
    ? `${typeLabel} · Harness${harnessAgentTitles.length > 0 ? ` (${harnessAgentTitles.join(', ')})` : ''}`
    : frameworkTitle
      ? `${typeLabel} · ${frameworkTitle}`
      : typeLabel;
  const scoringManifestValue = [
    hideMetricsStep || draft.metrics.length === 0
      ? null
      : `${draft.metrics.length} ${isHarness ? 'scorer' : 'metric'}${draft.metrics.length === 1 ? '' : 's'}`,
    isHarness
      ? Number.isNaN(draft.runSamples)
        ? null
        : `${draft.runSamples.toLocaleString()} tasks, ${clampHarnessTimeout(harnessTimeout).toLocaleString()}s timeout`
      : judgeModel
        ? `Judge: ${judgeModel.name || 'Unnamed model'}`
        : null,
  ]
    .filter(Boolean)
    .join(', ');
  const manifest = [
    mf(draft.name, Boolean(draft.name)),
    mf(typeManifestValue, Boolean(draft.type)),
    mf(providerNames.join(', '), draft.providers.length > 0),
    mf(`${draft.models.length} model${draft.models.length === 1 ? '' : 's'}`, draft.models.length > 0),
    isHarness
      ? mf(
          selectedHarnessSuites.length === 1 ? selectedHarnessSuites[0].name : `${selectedHarnessSuites.length} suites`,
          selectedHarnessSuites.length > 0
        )
      : mf(suite?.name || '', Boolean(suite)),
    mf(scoringManifestValue, scoringManifestValue !== ''),
    mf('Ready to launch', step === totalSteps - 1),
  ];

  const stageTitle = step === 4 && isHarness ? 'Pick test suites' : STAGE[step].title;
  const stageSub =
    step === 4 && isHarness
      ? 'Select BFCL v4, then narrow the task categories to run if needed.'
      : STAGE[step].sub;
  const scorerWord = isHarness ? 'scorers' : 'metrics';

  // ---- run size (Scoring step formula, Review banner + run matrix) ---------
  // sampleN null = every question. Per suite, a sample larger than the suite
  // simply runs the whole suite.
  const sampleN = draft.runSamplesMode === 'full' || Number.isNaN(draft.runSamples) ? null : draft.runSamples;
  const suiteQuestions = (count: number) => (sampleN === null ? count : Math.min(sampleN, count));
  const harnessQuestionsPerPass = selectedHarnessSuites.reduce((n, s) => n + suiteQuestions(s.question_count ?? 0), 0);
  const harnessTaskCount = isHarness
    ? (Number.isNaN(draft.runSamples) ? 0 : draft.runSamples) * draft.models.length
    : harnessQuestionsPerPass * draft.models.length * draft.harnessAgents.length;
  const coveredUseCases = harnessUseCases.filter((u) => selectedHarnessSuites.some((s) => s.use_case === u));
  const uncoveredUseCases = harnessUseCases.filter((u) => !coveredUseCases.includes(u));

  // ---- Models step (Model / Agent): table + "In this run" panel ------------
  const llmAvailable = availableModels.filter((m) => (m?.category ?? '').toLowerCase() === 'llm');
  const llmHealth = llmAvailable.reduce(
    (acc, m) => {
      const st = healthById?.[m.id];
      if (st === 'success') acc.ok += 1;
      else if (st === 'failed') acc.failed += 1;
      return acc;
    },
    { ok: 0, failed: 0 }
  );
  const tableModels = filteredModels;
  const shownTableModels = tableModels.slice(0, modelsShown);
  modelsHasMoreRef.current = tableModels.length > modelsShown;
  // Order for the health-check queue: selected models, then what's listed
  // right now (in the order it's shown), then every other model.
  healthPriorityRef.current = [
    ...draft.models.filter((id) => availableModels.some((m) => m.id === id)),
    ...(draft.type === 'rag' ? filteredModels : tableModels).map((m) => m.id),
    ...availableModels.map((m) => m.id),
  ];
  // ---- Name step: quick-add tokens ----------------------------------------
  // One-click suffixes for the run name: this quarter, a version, today's
  // date. Clicking a token that's already in the name takes it back out.
  const nameTokens = (() => {
    const now = new Date();
    return [
      `Q${Math.floor(now.getMonth() / 3) + 1} ${now.getFullYear()}`,
      'v1',
      now.toLocaleDateString(undefined, { day: 'numeric', month: 'short' }),
    ];
  })();
  const toggleNameToken = (token: string) => {
    const at = draft.name.toLowerCase().indexOf(token.toLowerCase());
    const next =
      at === -1
        ? `${draft.name.trim()} ${token}`.trim()
        : `${draft.name.slice(0, at)}${draft.name.slice(at + token.length)}`.replace(/\s{2,}/g, ' ').trim();
    dispatch(setDraft({ name: next }));
  };

  // Search field of whichever list header is on screen (one step at a time).
  // Pressing "/" anywhere outside a text field jumps to it.
  const listSearchRef = useRef<HTMLInputElement>(null);
  useEffect(() => {
    const onKey = (e: KeyboardEvent) => {
      if (e.key !== '/' || e.metaKey || e.ctrlKey || e.altKey) return;
      const t = e.target as HTMLElement | null;
      if (t && (t.tagName === 'INPUT' || t.tagName === 'TEXTAREA' || t.isContentEditable)) return;
      if (!listSearchRef.current) return;
      e.preventDefault();
      listSearchRef.current.focus();
    };
    window.addEventListener('keydown', onKey);
    return () => window.removeEventListener('keydown', onKey);
  }, []);

  // Header of a side pane: icon tile, eyebrow, title, and an optional status
  // on the right. Same standard as the RAG panel in the Test Suite Library
  // (RagPanel's header), so side panes read the same across the app.
  const panelHead = (o: { icon: ReactNode; eyebrow: string; title: string; action?: ReactNode }) => (
    <div className={styles.ev__phdr}>
      <div className={styles['ev__phdr-info']}>
        <span className={styles['ev__phdr-icon']}>{o.icon}</span>
        <div>
          <p className={styles['ev__phdr-eyebrow']}>{o.eyebrow}</p>
          <h2>{o.title}</h2>
        </div>
      </div>
      {o.action && <div className={styles['ev__phdr-actions']}>{o.action}</div>}
    </div>
  );

  // ---- list header ---------------------------------------------------------
  // Shared header for the Providers, Models and Test Suite lists: a title
  // with a live count on the left, search + refresh on the right, an optional
  // row of filter chips underneath, and a rule separating it from the list.
  const listHead = (o: {
    title: string;
    meta: ReactNode;
    // how many items the list is showing right now (drives the result chip)
    count: number;
    search: { placeholder: string; value: string; onChange: (v: string) => void };
    refresh: { onClick: () => void; busy: boolean; title: string };
    filters?: ReactNode;
    sticky?: boolean;
    // Rich variant (Models step): the header becomes a card with a row of
    // figures, labelled filters and a progress footer.
    rich?: {
      stats: { label: string; value: number; tone?: 'ok' | 'bad' | 'signal' | 'sky' | 'violet' | 'amber'; icon: ReactNode }[];
      filtersLabel?: string;
      // fixed-width figure cards from the left instead of sharing the full row
      compactStats?: boolean;
      progress?: { done: number; total: number } | null;
    };
  }) => {
    const hasQuery = o.search.value.trim() !== '';
    return (
      <div
        className={`${styles.ev__lhead} ${o.sticky ? styles['ev__lhead--sticky'] : ''} ${
          o.rich ? styles['ev__lhead--rich'] : ''
        }`}
      >
        <div className={styles['ev__lhead-row']}>
        <div className={styles['ev__lhead-title']}>
          <h3>{o.title}</h3>
          <span>{o.meta}</span>
        </div>

        {/* Search bar: one compact control holding the icon, the field, a
            live result count, the "/" hint or clear button, and refresh. */}
        <div
          className={`${styles.ev__sbar} ${hasQuery ? styles['ev__sbar--active'] : ''}`}
          onMouseDown={(e) => {
            // clicking anywhere on the bar (not on its buttons) focuses the field
            if ((e.target as HTMLElement).closest('button, input')) return;
            e.preventDefault();
            listSearchRef.current?.focus();
          }}
        >
          <span className={styles['ev__sbar-icon']}>
            <Search size={15} strokeWidth={2.2} />
          </span>
          <input
            ref={listSearchRef}
            type="text"
            placeholder={o.search.placeholder}
            aria-label={o.search.placeholder}
            value={o.search.value}
            onChange={(e) => o.search.onChange(e.target.value)}
            onKeyDown={(e) => {
              // Esc clears first, then leaves the field
              if (e.key !== 'Escape') return;
              if (o.search.value) o.search.onChange('');
              else e.currentTarget.blur();
            }}
          />
          {hasQuery && (
            <span
              className={`${styles['ev__sbar-count']} ${o.count === 0 ? styles['ev__sbar-count--none'] : ''}`}
              aria-live="polite"
            >
              {o.count === 0 ? 'No matches' : `${o.count} result${o.count === 1 ? '' : 's'}`}
            </span>
          )}
          {o.search.value ? (
            <button
              type="button"
              className={styles['ev__sbar-clear']}
              onClick={() => {
                o.search.onChange('');
                listSearchRef.current?.focus();
              }}
              aria-label="Clear search"
            >
              <X size={12} strokeWidth={2.5} />
            </button>
          ) : (
            <kbd className={styles['ev__sbar-kbd']} title="Press / to search">
              /
            </kbd>
          )}
          <span className={styles['ev__sbar-sep']} />
          <button
            type="button"
            className={styles['ev__sbar-refresh']}
            onClick={o.refresh.onClick}
            disabled={o.refresh.busy}
            title={o.refresh.title}
            aria-label={o.refresh.title}
          >
            <RefreshCw size={14} className={o.refresh.busy ? styles.ev__spin : ''} />
          </button>
        </div>
        </div>

        {o.rich && (
          <div
            className={`${styles['ev__lhead-stats']} ${o.rich.compactStats ? styles['ev__lhead-stats--compact'] : ''}`}
          >
            {o.rich.stats.map((st) => (
              <div
                key={st.label}
                className={`${styles['ev__lhead-stat']} ${st.tone ? styles[`ev__lhead-stat--${st.tone}`] : ''}`}
              >
                <span className={styles['ev__lhead-stat-icon']}>{st.icon}</span>
                <span className={styles['ev__lhead-stat-text']}>
                  <b>{st.value.toLocaleString()}</b>
                  <span>{st.label}</span>
                </span>
              </div>
            ))}
          </div>
        )}

        {o.filters && (
          <div className={styles['ev__lhead-filters']}>
            {o.rich?.filtersLabel && <span className={styles['ev__lhead-flabel']}>{o.rich.filtersLabel}</span>}
            {o.filters}
          </div>
        )}

        {/* progress footer: automatic availability checks (gone once done) */}
        {o.rich?.progress && o.rich.progress.done < o.rich.progress.total && (
          <div className={styles['ev__lhead-progress']} role="status">
            <Loader2 size={13} className={styles.ev__spin} />
            <span className={styles['ev__lhead-progress-text']}>
              Checking availability · <b>{o.rich.progress.done}</b> of {o.rich.progress.total} models
            </span>
            <span className={styles['ev__lhead-progress-bar']}>
              <span style={{ width: `${Math.round((o.rich.progress.done / o.rich.progress.total) * 100)}%` }} />
            </span>
            <span className={styles['ev__lhead-progress-pct']}>
              {Math.round((o.rich.progress.done / o.rich.progress.total) * 100)}%
            </span>
            <span className={styles['ev__lhead-progress-note']}>Pick models as they turn Available</span>
          </div>
        )}
      </div>
    );
  };

  // One − / value / + control. The buttons step by `step` and clamp to the
  // field's range straight away; typing still works as before (free typing,
  // clamped on blur).
  const retryStepper = (
    field: keyof ModelRetryConfig,
    label: string,
    icon: ReactNode,
    step: number,
    value: ModelRetryConfig | undefined,
    onChange: (field: keyof ModelRetryConfig, raw: number) => void,
    onBlur: (field: keyof ModelRetryConfig) => void
  ) => {
    const min = field === 'max_retries' ? MIN_MAX_RETRIES : MIN_TIMEOUT;
    const max = field === 'max_retries' ? MAX_MAX_RETRIES : MAX_TIMEOUT;
    const fallback = field === 'max_retries' ? DEFAULT_MAX_RETRIES : DEFAULT_TIMEOUT;
    const raw = value?.[field] ?? fallback;
    const current = Number.isNaN(raw) ? fallback : raw;
    const bump = (dir: 1 | -1) => onChange(field, clampRetryField(field, current + dir * step));
    return (
      <div className={styles.ev__stepfield}>
        <span className={styles['ev__stepfield-label']}>
          {icon} {label}
        </span>
        <div className={styles.ev__stepper}>
          <button type="button" onClick={() => bump(-1)} disabled={current <= min} aria-label={`Decrease ${label}`}>
            <Minus size={13} />
          </button>
          <input
            type="number"
            min={min}
            max={max}
            aria-label={label}
            value={displayNumInput(raw)}
            onChange={(e) => onChange(field, parseNumInput(e.target.value))}
            onBlur={() => onBlur(field)}
          />
          <button type="button" onClick={() => bump(1)} disabled={current >= max} aria-label={`Increase ${label}`}>
            <Plus size={13} />
          </button>
        </div>
      </div>
    );
  };

  const retryFields = (
    value: ModelRetryConfig | undefined,
    onChange: (field: keyof ModelRetryConfig, raw: number) => void,
    onBlur: (field: keyof ModelRetryConfig) => void
  ) => (
    <div className={styles.ev__stepfields}>
      {retryStepper('max_retries', 'Max retries', <RotateCw size={12} />, 1, value, onChange, onBlur)}
      {retryStepper('timeout', 'Timeout (s)', <Timer size={12} />, 30, value, onChange, onBlur)}
    </div>
  );

  const modelsTableView = (
    <div className={styles.ev__split}>
      <div className={styles['ev__split-main']}>
        {listHead({
          title: 'Available models',
          meta: (
            <>
              Showing {tableModels.length} of {llmAvailable.length} from {draft.providers.length} provider
              {draft.providers.length === 1 ? '' : 's'}
            </>
          ),
          rich: {
            progress: modelsLoading ? null : { done: healthProgress.done, total: healthProgress.total },
            stats: [
              { label: 'Models', value: llmAvailable.length, tone: 'sky', icon: <Layers size={14} /> },
              { label: 'Available', value: llmHealth.ok, tone: 'ok', icon: <ShieldCheck size={14} /> },
              { label: 'Unavailable', value: llmHealth.failed, tone: 'bad', icon: <ShieldAlert size={14} /> },
              { label: 'Selected', value: draft.models.length, tone: 'signal', icon: <Check size={14} strokeWidth={3} /> },
            ],
          },
          count: tableModels.length,
          search: { placeholder: 'Search models', value: modelSearch, onChange: setModelSearch },
          refresh: { onClick: refreshModels, busy: modelsLoading, title: 'Refresh models' },
        })}

        {/* Model cards (original card design). Retries and timeout for the
            selected models are managed in the side panel, so the cards
            don't carry those fields here. */}
        <div className={styles['ev__models-scroll']}>
          {modelsLoading ? (
            <div className={`${styles.ev__grid} ${styles['ev__grid--wide']}`} aria-busy="true" aria-label="Refreshing models">
              {Array.from({ length: SKELETON_CARD_COUNT }).map((_, i) => (
                <div key={i} className={styles['ev__skel-mcard']}>
                  <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--line']}`} style={{ width: '60%', height: 14 }} />
                  <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--line']}`} style={{ width: '35%' }} />
                  <span className={styles['ev__skel-caps']}>
                    <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--tag']}`} />
                    <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--tag']}`} />
                  </span>
                  <span className={styles['ev__skel-stats']}>
                    <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--stat']}`} />
                    <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--stat']}`} />
                  </span>
                </div>
              ))}
            </div>
          ) : (
            <div className={`${styles.ev__grid} ${styles['ev__grid--wide']}`}>
              {shownTableModels.map((m) => renderModelCard(m, () => toggleModel(m.id), false))}
              {tableModels.length === 0 && (
                <p className={styles.ev__empty}>
                  {modelSearch ? `No models match "${modelSearch}".` : 'No models to show.'}
                </p>
              )}
            </div>
          )}
          {/* scrolling this into view adds the next batch of cards */}
          {!modelsLoading && tableModels.length > modelsShown && (
            <div ref={modelsMoreRef} className={styles['ev__models-more']}>
              <Loader2 size={13} className={styles.ev__spin} /> Showing {shownTableModels.length} of {tableModels.length} · scroll for more
            </div>
          )}
        </div>
      </div>

      {/* Retries and timeout stay pinned at the top of the panel; the list
          of selected models scrolls underneath. */}
      <aside className={`${styles.ev__panel} ${styles['ev__panel--pinned']}`}>
        <div className={styles['ev__panel-fixed']}>
          {panelHead({
            icon: <Timer size={15} />,
            eyebrow: 'Run settings',
            title: 'Retries and timeout',
            action: (
              <span className={styles['ev__panel-chip']}>
                {selectedModels.length} model{selectedModels.length === 1 ? '' : 's'}
              </span>
            ),
          })}
          <section className={styles.ev__psec}>
          <div className={styles['ev__psec-hdr']}>
            <h3>Applies to</h3>
            <span className={styles['ev__psec-hint']}>
              {draft.retryConfigMode === 'individual' ? 'set per model' : 'every model'}
            </span>
          </div>
          <div className={`${styles.ev__segctl} ${styles['ev__segctl--full']}`}>
            {[
              { v: 'all' as const, l: 'Same for all' },
              { v: 'individual' as const, l: 'Per model' },
            ].map((o) => (
              <button
                key={o.v}
                type="button"
                className={`${styles.ev__segbtn} ${draft.retryConfigMode === o.v ? styles['ev__segbtn--on'] : ''}`}
                onClick={() => dispatch(setDraft({ retryConfigMode: o.v }))}
              >
                {o.l}
              </button>
            ))}
          </div>
          {draft.retryConfigMode === 'all' && retryFields(draft.retryConfigAll, updateRetryConfigAll, clampRetryConfigAll)}
          <p className={styles['ev__panel-note']}>
            {draft.retryConfigMode === 'individual' ? 'Set on each model below. ' : ''}Retries {MIN_MAX_RETRIES} to{' '}
            {MAX_MAX_RETRIES}. Timeout {MIN_TIMEOUT} to {MAX_TIMEOUT} seconds.
          </p>
          </section>
        </div>
        <div className={styles['ev__panel-scroll']}>
          <section className={styles.ev__psec}>
          <div className={styles['ev__psec-hdr']}>
            <h3>
              In this run <em>{selectedModels.length}</em>
            </h3>
          </div>
          {selectedModels.length === 0 ? (
            <p className={styles['ev__panel-note']}>Nothing selected yet. Pick a healthy model card.</p>
          ) : (
            <div className={styles['ev__panel-list']}>
              {selectedModels.map((m) => {
                const health: HealthStatus = healthById?.[m.id] ?? 'idle';
                const ready = health === 'success' && Boolean(verifiedModelIds[m.id]);
                return (
                  <div key={m.id} className={styles.ev__pm}>
                    <div className={styles['ev__pm-head']}>
                      <span
                        className={`${styles['ev__pm-dot']} ${
                          ready ? styles['ev__pm-dot--ok'] : health === 'failed' ? styles['ev__pm-dot--fail'] : ''
                        }`}
                        title={ready ? 'Healthy' : health === 'failed' ? 'Health check failed' : 'Waiting for health check'}
                      />
                      <span className={styles['ev__pm-name']}>
                        {m.name || 'Unnamed model'}
                        <small>
                          {providers.find((p) => p?.id === m.provider_id)?.name ?? m.provider_id}
                          {!ready && (health === 'failed' ? ' · health check failed' : ' · waiting for health check')}
                        </small>
                      </span>
                      <button
                        type="button"
                        className={styles['ev__panel-x']}
                        onClick={() => toggleModel(m.id)}
                        aria-label={`Remove ${m.name || 'model'}`}
                      >
                        <X size={14} />
                      </button>
                    </div>
                    {draft.retryConfigMode === 'individual' && (
                      <div className={styles['ev__pm-body']}>
                        {retryFields(
                          draft.modelRetryConfig[m.id],
                          (field, raw) => updateModelRetryConfig(m.id, field, raw),
                          (field) => clampModelRetryConfig(m.id, field)
                        )}
                      </div>
                    )}
                  </div>
                );
              })}
            </div>
          )}
          </section>
        </div>
      </aside>
    </div>
  );

  // ---- Review step: banner + settings rows --------------------------------
  const metricDisplayNames = draft.metrics.map((m) => customMetricsCatalog.find((c) => c.id === m)?.name ?? m);
  const reviewStats = isHarness
    ? [
        { k: 'Runs', v: harnessRunCount.toLocaleString() },
        { k: 'Tasks', v: harnessTaskCount.toLocaleString() },
        { k: 'Timeout', v: `${clampHarnessTimeout(harnessTimeout).toLocaleString()} s` },
      ]
    : [
        { k: 'Questions', v: suite ? suiteQuestions(suite.question_count ?? 0).toLocaleString() : '—' },
        { k: 'Models', v: String(selectedModels.length) },
        { k: 'Metrics', v: hideMetricsStep ? '—' : String(draft.metrics.length) },
      ];
  const reviewSummaryLine = isHarness
    ? `Agent harness comparing ${harnessAgentTitles.join(' and ') || 'no agents yet'}`
    : `${typeLabel || 'Evaluation'}${frameworkTitle ? ` (${frameworkTitle})` : ''} on ${suite?.name ?? 'no suite yet'}`;
  const retryText =
    draft.retryConfigMode === 'all'
      ? `${clampRetryField('max_retries', draft.retryConfigAll.max_retries)} ${
          clampRetryField('max_retries', draft.retryConfigAll.max_retries) === 1 ? 'retry' : 'retries'
        }, ${clampRetryField('timeout', draft.retryConfigAll.timeout)} second timeout`
      : 'Retries and timeout set per model';
  const retestShown =
    draft.type === 'model' || draft.type === 'rag' || (draft.type === 'agent' && Boolean(draft.agentFramework));
  const reviewRows: { k: string; v: string; step: number }[] = [
    { k: 'Type', v: typeManifestValue || '—', step: 1 },
    { k: 'Providers', v: providerNames.join(', ') || '—', step: 2 },
    {
      k: 'Models',
      v: selectedModels.length > 0 ? `${selectedModels.map((m) => m.name || 'Unnamed model').join(', ')}. ${retryText}` : '—',
      step: 3,
    },
    {
      k: isHarness ? 'Test suites' : 'Test suite',
      v: isHarness
        ? [
            selectedHarnessSuites.map((d) => d.name).join(', ') || '—',
            harnessCategories.length > 0
              ? `${draft.subgroup.length} of ${harnessCategories.length} task categor${harnessCategories.length === 1 ? 'y' : 'ies'}`
              : null,
          ]
            .filter(Boolean)
            .join(', ')
        : [
            suite?.name ?? '—',
            draft.subgroup.length > 0 ? `${draft.subgroup.length} subgroup${draft.subgroup.length === 1 ? '' : 's'}` : null,
            isRag ? `Top K ${draft.topK}` : null,
          ]
            .filter(Boolean)
            .join(', '),
      step: 4,
    },
    isHarness
      ? { k: 'n_tasks', v: Number.isNaN(draft.runSamples) ? '—' : draft.runSamples.toLocaleString(), step: 5 }
      : {
          k: 'Sample size',
          v: sampleN === null ? 'Every question' : `${sampleN} questions per model`,
          step: 5,
        },
    ...(hideMetricsStep
      ? []
      : [{ k: isHarness ? 'Scorers' : 'Metrics', v: metricDisplayNames.join(', ') || '—', step: 5 }]),
    ...(isHarness ? [] : [{ k: 'Judge model', v: judgeModel ? judgeModel.name || 'Unnamed model' : '—', step: 5 }]),
    ...(isHarness
      ? [
          { k: 'Timeout', v: `${clampHarnessTimeout(harnessTimeout).toLocaleString()} seconds`, step: 5 },
          {
            k: 'Metrics',
            v:
              selectedHarborDimensions
                .map((n) => harborMetrics.find((m) => m.name === n)?.display_name || n)
                .join(', ') || '—',
            step: 5,
          },
        ]
      : []),
    ...(retestShown && draft.retestOnWrong
      ? [
          {
            k: 'Retest on wrong',
            v: `Up to ${clampRetestRounds(draft.retestMaxRounds)} rounds, verified by ${draft.retestVerifyMetric ?? '—'}`,
            step: 5,
          },
        ]
      : []),
    ...(draft.instruction.trim() ? [{ k: 'Instruction', v: draft.instruction.trim(), step: 5 }] : []),
  ];

  return (
    <div className="page-enter" style={{ height: '100%', display: 'flex', flexDirection: 'column' }}>
      {/* ---- header (matches History/Reports/Comparison/Sidebar pattern) ---- */}
      <div className={styles['ev__header']}>
        <div>
          <p className={styles['ev__header-eyebrow']}>Evaluation console</p>
          <h1>New run</h1>
          <p className={styles['ev__header-sub']}>Assemble and launch a new evaluation run</p>
        </div>
        <div className={styles['ev__header-meta']}>
          <span className={styles['ev__header-status']} data-state={launching ? 'live' : 'draft'}>
            {launching ? 'Launching' : 'Draft'}
          </span>
        </div>
      </div>

      <div className={styles.page}>
        <div className={styles.ev}>
          {/* ---- shell ---- */}
          <div className={styles.ev__shell}>
            {/* SIGNATURE: Run Manifest */}
            <aside className={styles.ev__manifest}>
              <div className={styles['ev__manifest-head']}>
                <div className={styles['ev__manifest-eyebrow']}>
                  <span>Run manifest</span>
                  <span className={styles['ev__manifest-pct']}>{Math.round((step / totalSteps) * 100)}%</span>
                </div>
                <div className={styles['ev__manifest-title']} data-empty={!draft.name}>
                  {draft.name || 'Untitled run'}
                </div>
                <div className={styles.ev__segs}>
                  {STEPS.map((st, i) => (
                    <span
                      key={st.label}
                      className={`${styles.ev__seg} ${
                        i < step ? styles['ev__seg--done'] : i === step ? styles['ev__seg--active'] : ''
                      }`}
                    />
                  ))}
                </div>
                <p className={styles['ev__manifest-done']}>
                  {step} of {totalSteps} steps done
                </p>
              </div>
              <div className={styles.ev__spec}>
                {STEPS.map((st, i) => {
                  const state = i === step ? 'active' : i < step ? 'done' : 'todo';
                  const row = manifest[i];
                  return (
                    <button
                      key={st.label}
                      type="button"
                      className={`${styles['ev__spec-row']} ${styles[`ev__spec-row--${state}`]}`}
                      onClick={() => goToStep(i)}
                      disabled={i > step}
                    >
                      <span className={styles['ev__spec-tick']}>
                        {state === 'done' ? <Check size={13} strokeWidth={3} /> : i + 1}
                      </span>
                      <span className={styles['ev__spec-body']}>
                        <span className={styles['ev__spec-label']}>{st.label}</span>
                        <span className={styles['ev__spec-value']} data-empty={row.empty}>
                          {row.value}
                        </span>
                      </span>
                      {state === 'done' && <span className={styles['ev__spec-edit']}>Edit</span>}
                    </button>
                  );
                })}
              </div>
              <p className={styles['ev__manifest-foot']}>Select a completed step to go back and edit it.</p>
            </aside>

            {/* STAGE */}
            <section className={styles.ev__stage}>
              <div className={styles['ev__stage-head']}>
                <p className={styles['ev__stage-step']}>
                  Step {step + 1} of {totalSteps}
                </p>
                <h2 className={styles['ev__stage-title']}>{stageTitle}</h2>
                <p className={styles['ev__stage-sub']}>{stageSub}</p>
              </div>

              <div className={styles['ev__stage-body']}>
                <StepErrorBoundary
                  key={`${step}-${stepRetryKey}`}
                  onRetry={() => setStepRetryKey((k) => k + 1)}
                  onBack={goBack}
                  canGoBack={step > 0}
                >
                <div className={styles.ev__anim} style={{ flex: 1, minHeight: 0, display: 'flex', flexDirection: 'column' }}>
                  {/* STEP 0 — NAME */}
                  {/* Left: the name field, quick-add tokens, presets and naming
                      tips. Right: a live preview of the row this run will get in
                      History, so "how it appears in your history" is something
                      you can see while typing. */}
                  {step === 0 && (
                    <div className={styles.ev__namegrid}>
                      <div className={styles['ev__namegrid-main']}>
                        <div className={styles.ev__field}>
                          <label className={styles.ev__label}>Run name</label>
                          <div className={styles['ev__name-wrap']}>
                            <input
                              className={styles['ev__name-input']}
                              placeholder="Untitled run"
                              value={draft.name}
                              onChange={(e) => dispatch(setDraft({ name: e.target.value }))}
                              onKeyDown={(e) => {
                                if (e.key === 'Enter' && canGo()) goNext();
                              }}
                              autoFocus
                            />
                            {draft.name && (
                              <button
                                type="button"
                                className={styles['ev__name-clear']}
                                onClick={() => dispatch(setDraft({ name: '' }))}
                                aria-label="Clear name"
                              >
                                <X size={14} />
                              </button>
                            )}
                          </div>
                          {draft.name.trim() ? (
                            <p className={`${styles['ev__name-caption']} ${styles['ev__name-caption--ok']}`}>
                              <Check size={13} strokeWidth={3} /> Ready. Press Enter to continue, or keep refining.
                            </p>
                          ) : (
                            <p className={styles['ev__name-caption']}>
                              <Tag size={13} /> This is how the run appears in your history.
                            </p>
                          )}
                        </div>

                        {/* Quick add: append a period, version or date to the name
                            in one click (click again to take it back off). */}
                        <div className={styles.ev__quick}>
                          <p className={styles['ev__quick-head']}>Quick add</p>
                          <div className={styles['ev__quick-row']}>
                            {nameTokens.map((t) => {
                              const on = draft.name.toLowerCase().includes(t.toLowerCase());
                              return (
                                <button
                                  key={t}
                                  type="button"
                                  className={`${styles.ev__preset} ${on ? styles['ev__preset--on'] : ''}`}
                                  aria-pressed={on}
                                  onClick={() => toggleNameToken(t)}
                                >
                                  {on ? <Check size={13} strokeWidth={3} /> : <Plus size={13} strokeWidth={2.5} />} {t}
                                </button>
                              );
                            })}
                          </div>
                        </div>

                          <div className={styles.ev__quick}>
                            <p className={styles['ev__quick-head']}>Presets</p>
                            <div className={styles['ev__quick-row']}>
                              {SUGGESTED_NAMES.map((s) => {
                                const on = draft.name === s;
                                return (
                                  <button
                                    key={s}
                                    type="button"
                                    className={`${styles.ev__preset} ${on ? styles['ev__preset--on'] : ''}`}
                                    onClick={() => dispatch(setDraft({ name: s }))}
                                  >
                                    {on ? <Check size={13} strokeWidth={3} /> : <Plus size={13} strokeWidth={2.5} />} {s}
                                  </button>
                                );
                              })}
                            </div>
                          </div>

                          <div className={styles.ev__note}>
                            <span className={styles['ev__note-icon']}>
                              <Lightbulb size={16} />
                            </span>
                            <div>
                              <p className={styles['ev__note-title']}>What makes a good name</p>
                              <ul className={styles['ev__note-list']}>
                                {NAMING_TIPS.map((tip) => (
                                  <li key={tip}>{tip}</li>
                                ))}
                              </ul>
                            </div>
                          </div>
                      </div>

                      <aside className={styles.ev__hprev}>
                        <p className={styles['ev__hprev-head']}>Preview in History</p>
                        <div className={`${styles['ev__hprev-card']} ${draft.name.trim() ? styles['ev__hprev-card--live'] : ''}`}>
                          <div className={styles['ev__hprev-top']}>
                            <span className={styles['ev__hprev-icon']}>
                              <Tag size={15} />
                            </span>
                            <span className={styles['ev__hprev-name']} data-empty={!draft.name.trim()}>
                              {draft.name.trim() || 'Untitled run'}
                            </span>
                          </div>
                          <div className={styles['ev__hprev-badges']}>
                            <span className={styles.ev__tag}>{typeLabel || 'Type not set'}</span>
                            <span className={styles['ev__hprev-status']}>Draft</span>
                          </div>
                          <div className={styles['ev__hprev-meta']}>
                            <span>{new Date().toLocaleDateString()}</span>
                            <span>
                              {draft.models.length} model{draft.models.length === 1 ? '' : 's'}
                            </span>
                          </div>
                        </div>
                        <p className={styles['ev__hprev-note']}>
                          Updates as you type. The type and models fill in as you complete the next steps.
                        </p>
                      </aside>
                    </div>
                  )}

                  {/* STEP 1 — TYPE */}
                  {step === 1 && (
                    <>
                      <div className={styles.ev__options}>
                        {TYPE_OPTIONS.map((o) => {
                          const Icon = o.icon;
                          const on = draft.type === o.value;
                          return (
                            <button
                              key={o.value}
                              type="button"
                              className={`${styles.ev__option} ${on ? styles['ev__option--on'] : ''} ${
                                o.disabled ? styles['ev__option--off'] : ''
                              }`}
                              onClick={() => !o.disabled && dispatch(setDraftType(o.value))}
                              disabled={o.disabled}
                            >
                              <span
                                className={`${styles['ev__option-icon']} ${
                                  o.variant ? styles[`ev__option-icon--${o.variant}`] : ''
                                }`}
                              >
                                <Icon size={20} />
                              </span>
                              <span className={styles['ev__option-main']}>
                                <span className={styles['ev__option-name']}>
                                  {o.label}
                                  {o.disabled && <span className={styles.ev__badge}>Soon</span>}
                                </span>
                                <span className={styles['ev__option-desc']}>{o.sub}</span>
                              </span>
                              {on && (
                                <span className={styles.ev__mark}>
                                  <Check size={13} strokeWidth={3} />
                                </span>
                              )}
                            </button>
                          );
                        })}
                      </div>

                      {/* Agent setup — the two follow-up choices that only apply to
                          Agent, as one panel with numbered steps:
                            1. how to test (Standard benchmark / Document-agent harness)
                            2. harness: which agents to compare (required)
                               standard: which framework (optional)
                          The two modes are mutually exclusive, so switching clears
                          agentFramework (harness) / harness picks (standard). */}
                      {draft.type === 'agent' && (
                        <div className={`${styles.ev__asetup} ${styles.ev__anim}`}>
                          <div className={styles['ev__asetup-head']}>
                            <span className={`${styles['ev__option-icon']} ${styles['ev__option-icon--agent']}`}>
                              <Bot size={18} />
                            </span>
                            <div className={styles['ev__asetup-title']}>
                              <h3>Agent setup</h3>
                              <p>Two more choices, because you picked Agent.</p>
                            </div>
                            {isHarness && draft.harnessAgents.length === 0 ? (
                              <span className={`${styles['ev__asetup-status']} ${styles['ev__asetup-status--todo']}`}>
                                1 choice left
                              </span>
                            ) : (
                              <span className={styles['ev__asetup-status']}>
                                <Check size={12} strokeWidth={3} /> All set
                              </span>
                            )}
                          </div>

                          {/* 1 — how to test */}
                          <div className={styles['ev__asetup-step']}>
                            <span className={`${styles['ev__asetup-n']} ${styles['ev__asetup-n--done']}`}>
                              <Check size={12} strokeWidth={3} />
                            </span>
                            <div className={styles['ev__asetup-body']}>
                              <p className={styles['ev__asetup-q']}>How should the agent be tested?</p>
                              <div className={styles['ev__asetup-grid']}>
                                {[
                                  {
                                    v: false,
                                    icon: Bot,
                                    l: 'Standard benchmark',
                                    d: 'Run one agent on a single agent benchmark. You can add the framework it runs on.',
                                    tags: ['One benchmark', 'Optional framework'],
                                  },
                                  {
                                    v: true,
                                    icon: Layers,
                                    l: 'Document-agent harness',
                                    d: 'Compare agents on the same document tasks, each in a clean sandbox, with one scorecard.',
                                    tags: [...HARNESS_USE_CASES],
                                  },
                                ].map((o) => {
                                  const on = draft.agentHarness === o.v;
                                  const ModeIcon = o.icon;
                                  return (
                                    <button
                                      key={String(o.v)}
                                      type="button"
                                      className={`${styles.ev__acard} ${on ? styles['ev__acard--on'] : ''}`}
                                      aria-pressed={on}
                                      onClick={() => {
                                        if (on) return;
                                        dispatch(
                                          setDraft({
                                            agentHarness: o.v,
                                            agentFramework: o.v ? null : draft.agentFramework,
                                            harnessAgents: o.v ? draft.harnessAgents : [],
                                            harnessSuiteIds: [],
                                            // the scorer catalog differs per mode, so drop stale picks
                                            metrics: [],
                                            retestOnWrong: false,
                                            retestVerifyMetric: null,
                                          })
                                        );
                                      }}
                                    >
                                      <span className={styles['ev__acard-head']}>
                                        <span className={`${styles.ev__radio} ${on ? styles['ev__radio--on'] : ''}`} />
                                        <span className={styles['ev__srow-icon']}>
                                          <ModeIcon size={15} />
                                        </span>
                                        <span className={styles['ev__acard-name']}>{o.l}</span>
                                      </span>
                                      <span className={styles['ev__acard-desc']}>{o.d}</span>
                                      <span className={styles['ev__acard-tags']}>
                                        {o.tags.map((t) => (
                                          <span key={t} className={`${styles.ev__pilltag} ${on ? '' : styles['ev__pilltag--muted']}`}>
                                            {t}
                                          </span>
                                        ))}
                                      </span>
                                    </button>
                                  );
                                })}
                              </div>
                            </div>
                          </div>

                          {/* 2 — harness: agents to compare (required) */}
                          {isHarness && (
                            <div className={styles['ev__asetup-step']}>
                              <span
                                className={`${styles['ev__asetup-n']} ${
                                  draft.harnessAgents.length > 0 ? styles['ev__asetup-n--done'] : styles['ev__asetup-n--active']
                                }`}
                              >
                                {draft.harnessAgents.length > 0 ? <Check size={12} strokeWidth={3} /> : 2}
                              </span>
                              <div className={styles['ev__asetup-body']}>
                                <p className={styles['ev__asetup-q']}>
                                  Which agents should be compared? <span>Pick one or more</span>
                                </p>
                                <div className={styles['ev__asetup-grid']}>
                                  {HARNESS_AGENTS.map((a) => {
                                    const on = draft.harnessAgents.includes(a.id);
                                    return (
                                      <button
                                        key={a.id}
                                        type="button"
                                        className={`${styles.ev__acard} ${on ? styles['ev__acard--on'] : ''}`}
                                        aria-pressed={on}
                                        onClick={() =>
                                          dispatch(
                                            setDraft({ harnessAgents: toggle(draft.harnessAgents, a.id) as HarnessAdapterId[] })
                                          )
                                        }
                                      >
                                        <span className={styles['ev__acard-head']}>
                                          <span className={`${styles.ev__check} ${on ? styles['ev__check--on'] : ''}`}>
                                            {on && <Check size={11} strokeWidth={3} />}
                                          </span>
                                          <span className={styles['ev__srow-icon']}>
                                            <Waypoints size={15} />
                                          </span>
                                          <span className={styles['ev__acard-name']}>{a.title}</span>
                                        </span>
                                        <span className={styles['ev__acard-desc']}>{a.desc}</span>
                                      </button>
                                    );
                                  })}
                                </div>
                                {draft.harnessAgents.length === 0 ? (
                                  <p className={`${styles['ev__asetup-sum']} ${styles['ev__asetup-sum--req']}`}>
                                    <AlertTriangle size={13} /> Select at least one agent to continue.
                                  </p>
                                ) : (
                                  <p className={styles['ev__asetup-sum']}>
                                    <Info size={13} />
                                    {draft.harnessAgents.length === 1 ? (
                                      <span>
                                        <b>{harnessAgentTitles[0]}</b> runs alone. Add another agent to compare them side by side.
                                      </span>
                                    ) : (
                                      <span>
                                        <b>{harnessAgentTitles.join(' vs ')}</b>: same tasks, same sandbox, one scorecard.
                                      </span>
                                    )}
                                  </p>
                                )}
                              </div>
                            </div>
                          )}

                          {/* 2 — standard: framework (optional) */}
                          {!isHarness && (
                            <div className={styles['ev__asetup-step']}>
                              <span
                                className={`${styles['ev__asetup-n']} ${draft.agentFramework ? styles['ev__asetup-n--done'] : ''}`}
                              >
                                {draft.agentFramework ? <Check size={12} strokeWidth={3} /> : 2}
                              </span>
                              <div className={styles['ev__asetup-body']}>
                                <p className={styles['ev__asetup-q']}>
                                  Which framework does the agent run on? <span>Optional</span>
                                </p>
                                <div className={styles['ev__asetup-grid']}>
                                  {AGENT_FRAMEWORKS.map((f) => {
                                    const on = draft.agentFramework === f.id;
                                    return (
                                      <button
                                        key={f.id}
                                        type="button"
                                        className={`${styles.ev__acard} ${on ? styles['ev__acard--on'] : ''}`}
                                        aria-pressed={on}
                                        onClick={() => dispatch(setDraft({ agentFramework: on ? null : f.id }))}
                                      >
                                        <span className={styles['ev__acard-head']}>
                                          <span className={`${styles.ev__check} ${on ? styles['ev__check--on'] : ''}`}>
                                            {on && <Check size={11} strokeWidth={3} />}
                                          </span>
                                          <span className={styles['ev__srow-icon']}>
                                            <Waypoints size={15} />
                                          </span>
                                          <span className={styles['ev__acard-name']}>{f.title}</span>
                                        </span>
                                        <span className={styles['ev__acard-desc']}>{f.desc}</span>
                                      </button>
                                    );
                                  })}
                                </div>
                                <p className={styles['ev__asetup-sum']}>
                                  <Info size={13} />
                                  {draft.agentFramework ? (
                                    <span>
                                      Runs on <b>{frameworkTitle}</b>. This also decides which test suites the next steps offer.
                                    </span>
                                  ) : (
                                    <span>No framework selected. The run uses an agent benchmark, and scoring needs only a judge model.</span>
                                  )}
                                </p>
                              </div>
                            </div>
                          )}
                        </div>
                      )}

                    </>
                  )}

                  {/* STEP 2 — PROVIDERS */}
                  {step === 2 && (
                    <div className={styles.ev__scroll}>
                      {listHead({
                        title: 'Connected providers',
                        meta: (
                          <>
                            Showing {filteredProviders.length} of {connectedProviders.length}. Pick the providers whose
                            models you want to test.
                          </>
                        ),
                        rich: {
                          compactStats: true,
                          stats: [
                            { label: 'Providers', value: connectedProviders.length, tone: 'sky', icon: <Layers size={14} /> },
                            {
                              label: 'Models offered',
                              value: connectedProviders.reduce((n, p) => n + (p.model_count ?? 0), 0),
                              tone: 'amber',
                              icon: <Cpu size={14} />,
                            },
                            {
                              label: 'Selected',
                              value: draft.providers.length,
                              tone: 'signal',
                              icon: <Check size={14} strokeWidth={3} />,
                            },
                          ],
                        },
                        count: filteredProviders.length,
                        search: { placeholder: 'Search providers', value: providerSearch, onChange: setProviderSearch },
                        refresh: { onClick: refreshProviders, busy: providersLoading, title: 'Refresh providers' },
                      })}
                      {providersLoading ? (
                        <div className={styles.ev__grid} aria-busy="true" aria-label="Refreshing providers">
                          {Array.from({ length: SKELETON_CARD_COUNT }).map((_, i) => (
                            <div key={i} className={styles['ev__skel-pcard']}>
                              <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--icon']}`} />
                              <span className={styles['ev__skel-lines']}>
                                <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--line']}`} style={{ width: '70%' }} />
                                <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--line']}`} style={{ width: '45%' }} />
                                <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--pill']}`} />
                              </span>
                            </div>
                          ))}
                        </div>
                      ) : (
                        <div className={`${styles.ev__grid} ${styles['ev__grid--providers']}`}>
                          {filteredProviders.map((p) => {
                            const on = draft.providers.includes(p.id);
                            return (
                              <button
                                key={p.id}
                                type="button"
                                className={`${styles.ev__option} ${styles['ev__option--provider']} ${
                                  on ? styles['ev__option--on'] : ''
                                }`}
                                onClick={() => dispatch(setDraft({ providers: toggle(draft.providers, p.id) }))}
                                aria-pressed={on}
                              >
                                {/* Same card as the Type step: icon tile, name,
                                    description, selection mark on the right. */}
                                <span className={styles['ev__option-icon']}>{providerInitials(p.name)}</span>
                                <span className={styles['ev__option-main']}>
                                  <span className={styles['ev__option-name']}>
                                    {p.name || 'Unnamed provider'}
                                    <span className={styles['ev__pv-status']}>Connected</span>
                                  </span>
                                  {p.description && (
                                    <span className={styles['ev__option-desc']} title={p.description}>
                                      {p.description}
                                    </span>
                                  )}
                                  <span className={styles['ev__option-meta']}>
                                    <Cpu size={13} />
                                    <b>{p.model_count ?? 0}</b> model{(p.model_count ?? 0) === 1 ? '' : 's'} available
                                  </span>
                                </span>
                                {on && (
                                  <span className={styles.ev__mark}>
                                    <Check size={13} strokeWidth={3} />
                                  </span>
                                )}
                              </button>
                            );
                          })}
                          {connectedProviders.length === 0 && (
                            <p className={styles.ev__empty}>No connected providers yet. Connect one from the Providers page to continue.</p>
                          )}
                          {connectedProviders.length > 0 && filteredProviders.length === 0 && (
                            <p className={styles.ev__empty}>No providers match "{providerSearch}".</p>
                          )}
                        </div>
                      )}
                    </div>
                  )}

                  {/* STEP 3 — MODELS */}
                  {step === 3 &&
                    (availableModels.length > 0 ? (
                      !isRag ? (
                        modelsTableView
                      ) : (
                      <div className={styles['ev__models-panel']}>
                        <div className={styles['ev__step-toolbar']}>
                          {/* RAG uses per-category search boxes instead (see
                              the Embedding/Reranker/LLM columns below) — no
                              shared global search box for it. */}
                          {!isRag && (
                            <div className={styles['ev__toolbar-search']}>
                              <Search size={14} />
                              <input
                                placeholder="Search models…"
                                value={modelSearch}
                                onChange={(e) => setModelSearch(e.target.value)}
                              />
                            </div>
                          )}
                          <button
                            type="button"
                            className={styles['ev__toolbar-refresh']}
                            onClick={refreshModels}
                            disabled={modelsLoading}
                            title="Refresh models"
                          >
                            <RefreshCw size={14} className={modelsLoading ? styles.ev__spin : ''} />
                          </button>
                        </div>

                        {(!modelsFetchedThisVisit || selectedModelsNotReady.length > 0) && (
                          <p className={styles['ev__metrics-required']}>
                            {!modelsFetchedThisVisit || selectedModelsChecking
                              ? 'Checking the health of your selected models — you can continue once they\u2019re all available.'
                              : 'Some selected models aren\u2019t available yet — run a health check on them (or deselect them) to continue.'}
                          </p>
                        )}

                        {/* Retry/timeout mode — lets the user apply one shared
                            max_retries/timeout to every selected model at once
                            ("Apply to all"), or set it per model on each card
                            below ("Individually"). Only relevant once at least
                            one model is selected. */}
                        {draft.models.length > 0 && (
                          <div className={styles['ev__retry-mode']}>
                            <div className={styles['ev__retry-mode-head']}>
                              <label className={styles.ev__label}>Retries &amp; timeout</label>
                              <div className={styles['ev__radio-row']}>
                                <button
                                  type="button"
                                  className={`${styles['ev__radio-opt']} ${
                                    draft.retryConfigMode === 'all' ? styles['ev__radio-opt--on'] : ''
                                  }`}
                                  onClick={() => dispatch(setDraft({ retryConfigMode: 'all' }))}
                                >
                                  <span
                                    className={`${styles.ev__radio} ${
                                      draft.retryConfigMode === 'all' ? styles['ev__radio--on'] : ''
                                    }`}
                                  />
                                  Apply to all
                                </button>
                                <button
                                  type="button"
                                  className={`${styles['ev__radio-opt']} ${
                                    draft.retryConfigMode === 'individual' ? styles['ev__radio-opt--on'] : ''
                                  }`}
                                  onClick={() => dispatch(setDraft({ retryConfigMode: 'individual' }))}
                                >
                                  <span
                                    className={`${styles.ev__radio} ${
                                      draft.retryConfigMode === 'individual' ? styles['ev__radio--on'] : ''
                                    }`}
                                  />
                                  Individually
                                </button>
                              </div>
                            </div>

                            {draft.retryConfigMode === 'all' ? (
                              <div className={styles['ev__retry-mode-all']}>
                                <div className={styles['ev__mcard-retry-field']}>
                                  <label>Max retries</label>
                                  <input
                                    type="number"
                                    min={MIN_MAX_RETRIES}
                                    max={MAX_MAX_RETRIES}
                                    value={displayNumInput(draft.retryConfigAll.max_retries)}
                                    onChange={(e) => updateRetryConfigAll('max_retries', parseNumInput(e.target.value))}
                                    onBlur={() => clampRetryConfigAll('max_retries')}
                                  />
                                </div>
                                <div className={styles['ev__mcard-retry-field']}>
                                  <label>Timeout (s)</label>
                                  <input
                                    type="number"
                                    min={MIN_TIMEOUT}
                                    max={MAX_TIMEOUT}
                                    value={displayNumInput(draft.retryConfigAll.timeout)}
                                    onChange={(e) => updateRetryConfigAll('timeout', parseNumInput(e.target.value))}
                                    onBlur={() => clampRetryConfigAll('timeout')}
                                  />
                                </div>
                                <p className={styles['ev__retry-mode-note']}>
                                  <Info size={11} /> Retries {MIN_MAX_RETRIES}–{MAX_MAX_RETRIES} · Timeout {MIN_TIMEOUT}
                                  –{MAX_TIMEOUT}s — applied to all {draft.models.length} selected model
                                  {draft.models.length === 1 ? '' : 's'}.
                                </p>
                              </div>
                            ) : (
                              <p className={styles['ev__retry-mode-note']}>
                                <Info size={11} /> Retries {MIN_MAX_RETRIES}–{MAX_MAX_RETRIES} · Timeout {MIN_TIMEOUT}
                                –{MAX_TIMEOUT}s — set on each selected model's card below.
                              </p>
                            )}
                          </div>
                        )}
                        <div className={styles['ev__models-scroll']}>
                        {modelsLoading ? (
                          <div className={`${styles.ev__grid} ${styles['ev__grid--wide']}`} aria-busy="true" aria-label="Refreshing models">
                            {Array.from({ length: SKELETON_CARD_COUNT }).map((_, i) => (
                              <div key={i} className={styles['ev__skel-mcard']}>
                                <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--line']}`} style={{ width: '60%', height: 14 }} />
                                <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--line']}`} style={{ width: '35%' }} />
                                <span className={styles['ev__skel-caps']}>
                                  <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--tag']}`} />
                                  <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--tag']}`} />
                                </span>
                                <span className={styles['ev__skel-stats']}>
                                  <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--stat']}`} />
                                  <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--stat']}`} />
                                </span>
                              </div>
                            ))}
                          </div>
                        ) : draft.type === 'rag' ? (
                          // RAG: exactly three columns, always in this order
                          // — Embedding, Reranker, LLM. Embedding/Reranker
                          // are single-select (toggleModelForCategory);
                          // LLM is multi-select (plain toggleModel). Each
                          // column has its own search box (ragCategorySearch)
                          // instead of the shared global search used by the
                          // Model/Agent grid.
                          <div className={styles['ev__rag-columns']}>
                            {RAG_CATEGORIES.map((category) => {
                              const allCategoryModels = modelsByCategory.get(category) ?? [];
                              const categoryModels = filteredModelsByCategory.get(category) ?? [];
                              const allCategoryIds = allCategoryModels.map((m) => m.id);
                              const selectedCount = allCategoryModels.filter((m) => draft.models.includes(m.id)).length;
                              const isMultiSelect = category === 'LLM';
                              return (
                                <div key={category} className={styles['ev__rag-col']}>
                                  <div className={styles['ev__rag-col-head']}>
                                    <span className={styles['ev__rag-col-title']}>{category}</span>
                                    <span
                                      className={`${styles['ev__rag-col-status']} ${
                                        selectedCount > 0 ? styles['ev__rag-col-status--on'] : ''
                                      }`}
                                    >
                                      {selectedCount > 0 ? (
                                        <>
                                          <Check size={11} strokeWidth={3} /> {selectedCount} selected
                                        </>
                                      ) : isMultiSelect ? (
                                        'Select one or more'
                                      ) : (
                                        'Select one'
                                      )}
                                    </span>
                                  </div>

                                  <div className={styles['ev__rag-col-search']}>
                                    <Search size={12} />
                                    <input
                                      placeholder={`Search ${category.toLowerCase()}…`}
                                      value={ragCategorySearch[category] ?? ''}
                                      onChange={(e) =>
                                        setRagCategorySearch((prev) => ({ ...prev, [category]: e.target.value }))
                                      }
                                    />
                                  </div>

                                  <div className={styles['ev__rag-col-list']}>
                                    {categoryModels.map((m) =>
                                      renderModelCard(
                                        m,
                                        isMultiSelect
                                          ? () => toggleModel(m.id)
                                          : () => toggleModelForCategory(m.id, allCategoryIds)
                                      )
                                    )}
                                    {categoryModels.length === 0 && allCategoryModels.length > 0 && (
                                      <p className={styles.ev__empty}>
                                        No models match "{ragCategorySearch[category]}".
                                      </p>
                                    )}
                                    {allCategoryModels.length === 0 && (
                                      <p className={styles.ev__empty}>No {category} models available.</p>
                                    )}
                                  </div>
                                </div>
                              );
                            })}
                          </div>
                        ) : (
                        <div className={`${styles.ev__grid} ${styles['ev__grid--wide']}`}>
                          {filteredModels.map((m) => renderModelCard(m, () => toggleModel(m.id)))}
                          {filteredModels.length === 0 && (
                            <p className={styles.ev__empty}>No models match "{modelSearch}".</p>
                          )}
                        </div>
                        )}
                        </div>
                      </div>
                      )
                    ) : (
                      <p className={styles.ev__empty}>Select providers first to see their available models.</p>
                    ))}

                  {/* STEP 4 — TEST SUITE */}
                  {step === 4 && (
                    <>
                      {/* Upload isn't offered for Agent benchmarks with no
                          framework selected (POST /agent-benchmark/run only
                          accepts existing datasets), or for RAG (fixed
                          retrieval corpora, no upload-your-own flow) — so
                          there's nothing to switch between and the tab bar
                          itself is hidden, not just the Upload button. */}
                      {!hideUploadTab && (
                        <div className={styles.ev__tabs}>
                          <button
                            type="button"
                            className={`${styles.ev__tab} ${datasetTab === 'browse' ? styles['ev__tab--on'] : ''}`}
                            onClick={() => setDatasetTab('browse')}
                          >
                            <LayoutGrid size={14} /> Browse
                          </button>
                          <button
                            type="button"
                            className={`${styles.ev__tab} ${datasetTab === 'upload' ? styles['ev__tab--on'] : ''}`}
                            onClick={openUploadPanel}
                          >
                            <Upload size={14} /> Upload
                          </button>
                        </div>
                      )}

                      {isRag && (
                        <div className={`${styles.ev__field} ${styles['ev__field--topk']}`}>
                          <label className={styles.ev__label}>
                            Top K <span className="opt">how many retrieved documents to consider per query</span>
                          </label>
                          <input
                            type="number"
                            min={1}
                            max={50}
                            className={`${styles.ev__input} ${styles['ev__input--topk']}`}
                            value={draft.topK}
                            onChange={(e) => {
                              const raw = e.target.value === '' ? 5 : Number(e.target.value);
                              const val = Number.isNaN(raw) ? 5 : Math.min(50, Math.max(1, Math.round(raw)));
                              dispatch(setDraft({ topK: val }));
                            }}
                          />
                        </div>
                      )}

                      {datasetTab === 'browse' && (
                        <div className={styles.ev__suite}>
                          <div className={styles['ev__suite-scroll']}>
                            {listHead({
                              title: 'Test suites',
                              meta: (
                                <>
                                  Showing {filteredDatasets.length} of {isHarness ? harnessSuites.length : datasets.length}{' '}
                                  {isHarness ? 'suites. Pick one or more.' : 'suites. Pick one.'}
                                </>
                              ),
                              rich: {
                                stats: isHarness
                                  ? [
                                      { label: 'Suites', value: harnessSuites.length, tone: 'sky', icon: <Database size={14} /> },
                                      {
                                        label: 'Questions',
                                        value: harnessSuites.reduce((n, d) => n + (d.question_count ?? 0), 0),
                                        tone: 'violet',
                                        icon: <FileText size={14} />,
                                      },
                                      { label: 'Use cases', value: harnessUseCases.length, tone: 'amber', icon: <Layers size={14} /> },
                                      {
                                        label: 'Selected',
                                        value: draft.harnessSuiteIds.length,
                                        tone: 'signal',
                                        icon: <Check size={14} strokeWidth={3} />,
                                      },
                                    ]
                                  : [
                                      { label: 'Suites', value: datasetTypeCounts.all, tone: 'sky', icon: <Database size={14} /> },
                                      { label: 'Custom', value: datasetTypeCounts.custom, tone: 'violet', icon: <Upload size={14} /> },
                                      { label: 'Deepeval', value: datasetTypeCounts.deepeval, tone: 'amber', icon: <FileText size={14} /> },
                                      {
                                        label: 'Selected',
                                        value: draft.dataset ? 1 : 0,
                                        tone: 'signal',
                                        icon: <Check size={14} strokeWidth={3} />,
                                      },
                                    ],
                              },
                              count: filteredDatasets.length,
                              search: { placeholder: 'Search test suites', value: datasetSearch, onChange: setDatasetSearch },
                              refresh: { onClick: refreshDatasets, busy: datasetsRefreshing, title: 'Refresh test suites' },
                            })}

                            {(() => {
                              // Both the busy flag and the error message are
                              // tracked locally (set from the outcome of our
                              // own dispatch calls) rather than read from the
                              // datasets slice's own status/error fields —
                              // see datasetsErrorLocal above for why.
                              if (datasetsRefreshing) {
                                return (
                                  <div className={styles.ev__dgrid} aria-busy="true" aria-label="Loading test suites">
                                    {Array.from({ length: SKELETON_CARD_COUNT }).map((_, i) => (
                                      <div key={i} className={styles['ev__skel-dcard']}>
                                        <span className={styles['ev__skel-dcard-top']}>
                                          <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--icon-sm']}`} />
                                          <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--line']}`} style={{ width: '55%' }} />
                                        </span>
                                        <span className={styles['ev__skel-caps']}>
                                          <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--tag']}`} />
                                          <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--tag']}`} />
                                          <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--tag']}`} />
                                        </span>
                                      </div>
                                    ))}
                                  </div>
                                );
                              }

                              if (datasetsErrorLocal) {
                                return <p className={styles.ev__error}>{datasetsErrorLocal}</p>;
                              }

                              return (
                                <div className={styles.ev__slist}>
                                  {filteredDatasets.map((d) => {
                                    const on = isSuiteOn(d.id);
                                    const isCustom = d?.dataset_type === 'custom';
                                    const isDeepeval = d?.dataset_type === 'deepeval';
                                    // Harness suite with categories not loaded yet: count unknown, not empty.
                                    const countPending = isHarness && harnessCatsPending(d);
                                    const hasNoQuestions = isHarness ? isHarnessSuiteEmpty(d) : (d.question_count ?? 0) <= 0;
                                    const subgroups = d.dataset_categories || [];
                                    // Preview: hidden for harness suites while the catalog is
                                    // mocked, and for agent_benchmark except the three
                                    // previewable datasets (same rules as before).
                                    const canPreview =
                                      !isHarness &&
                                      (!isAgentBenchmarkNoFramework || AGENT_BENCHMARK_PREVIEWABLE_DATASETS.has(d.name));
                                    return (
                                      <div
                                        key={d.id}
                                        role="button"
                                        tabIndex={0}
                                        className={`${styles.ev__srow} ${on ? styles['ev__srow--on'] : ''} ${
                                          hasNoQuestions ? styles['ev__srow--empty'] : ''
                                        }`}
                                        onClick={() => pickSuite(d.id)}
                                        onKeyDown={(e) => {
                                          if (e.key === 'Enter' || e.key === ' ') {
                                            e.preventDefault();
                                            pickSuite(d.id);
                                          }
                                        }}
                                        aria-pressed={on}
                                      >
                                        {/* Header: selection control + name */}
                                        <div className={styles['ev__srow-head']}>
                                          {isHarness ? (
                                            <span className={`${styles.ev__check} ${on ? styles['ev__check--on'] : ''}`}>
                                              {on && <Check size={11} strokeWidth={3} />}
                                            </span>
                                          ) : (
                                            <span className={`${styles.ev__radio} ${on ? styles['ev__radio--on'] : ''}`} />
                                          )}
                                          <span className={styles['ev__srow-icon']}>
                                            <Database size={15} />
                                          </span>
                                          <span className={styles['ev__srow-name']} title={d.name || 'Untitled dataset'}>
                                            {d.name || 'Untitled dataset'}
                                          </span>
                                        </div>

                                        {/* Tags: use case / category, source, images */}
                                        <div className={styles['ev__srow-tags']}>
                                          {isHarness && d.use_case && (
                                            <span className={`${styles.ev__pilltag} ${on ? '' : styles['ev__pilltag--muted']}`}>
                                              {d.use_case}
                                            </span>
                                          )}
                                          {/* category tag, unless it would just repeat the Custom / Deepeval tag */}
                                          {!isHarness && d.category && d.category.toLowerCase() !== String(d.dataset_type ?? '').toLowerCase() && (
                                            <span className={`${styles.ev__pilltag} ${styles['ev__pilltag--muted']}`}>
                                              {d.category}
                                            </span>
                                          )}
                                          {isCustom && <span className={styles.ev__pilltag}>Custom</span>}
                                          {isDeepeval && (
                                            <span className={`${styles.ev__pilltag} ${styles['ev__pilltag--muted']}`}>Deepeval</span>
                                          )}
                                          {d.has_images && (
                                            <span
                                              className={`${styles.ev__pilltag} ${styles['ev__pilltag--muted']}`}
                                              title="Questions include images, so every selected model must accept image input"
                                            >
                                              <ImageIcon size={11} /> Images
                                            </span>
                                          )}
                                        </div>

                                        <p
                                          className={`${styles['ev__srow-desc']} ${
                                            d.description ? '' : styles['ev__srow-desc--none']
                                          }`}
                                          title={d.description || undefined}
                                        >
                                          {d.description || 'No description provided.'}
                                        </p>
                                        {d.scoring && (
                                          <p className={styles['ev__srow-scoring']}>
                                            <b>Scored by</b> {d.scoring}
                                          </p>
                                        )}

                                        {/* Subgroups this suite is split into (first few) */}
                                        {subgroups.length > 0 && (
                                          <div className={styles['ev__srow-subs']}>
                                            <span className={styles['ev__srow-k']}>{isHarness ? 'Task categories' : 'Subgroups'}</span>
                                            <div className={styles['ev__srow-chips']}>
                                              {subgroups.slice(0, 3).map((g) => (
                                                <span key={g} className={styles.ev__cap}>
                                                  {g}
                                                </span>
                                              ))}
                                              {subgroups.length > 3 && (
                                                <span className={styles.ev__cap} title={subgroups.slice(3).join(', ')}>
                                                  +{subgroups.length - 3} more
                                                </span>
                                              )}
                                            </div>
                                          </div>
                                        )}

                                        {/* Footer: numbers on the left, Preview on the right */}
                                        <div className={styles['ev__srow-side']}>
                                          <div className={styles.ev__stat}>
                                            <span className={styles['ev__stat-k']}>Questions</span>
                                            <span
                                              className={`${styles['ev__stat-v']} ${
                                                hasNoQuestions ? styles['ev__srow-count--empty'] : ''
                                              }`}
                                              title={
                                                hasNoQuestions
                                                  ? "This test suite has no questions yet, so it can't be used."
                                                  : undefined
                                              }
                                            >
                                              {countPending ? '—' : (d.question_count ?? 0).toLocaleString()}
                                            </span>
                                          </div>
                                          <div className={styles.ev__stat}>
                                            <span className={styles['ev__stat-k']}>{isHarness ? 'Categories' : 'Subgroups'}</span>
                                            <span className={styles['ev__stat-v']}>{subgroups.length || '—'}</span>
                                          </div>
                                          {canPreview && (
                                            <button
                                              type="button"
                                              className={styles['ev__srow-preview']}
                                              onClick={(e) => {
                                                e.stopPropagation();
                                                openPreview(d.id, d.name, d.question_count ?? 0);
                                              }}
                                            >
                                              <FileText size={13} /> Preview
                                            </button>
                                          )}
                                        </div>
                                      </div>
                                    );
                                  })}
                                  {datasets.length === 0 && (
                                    <p className={styles.ev__empty}>No test suites available for this type yet.</p>
                                  )}
                                  {datasets.length > 0 && filteredDatasets.length === 0 && (
                                    <p className={styles.ev__empty}>
                                      No test suites match {datasetSearch ? `"${datasetSearch}"` : 'this filter'}.
                                    </p>
                                  )}
                                </div>
                              );
                            })()}
                          </div>

                          {/* Harness: "Task categories" rail for the selected suite
                              (BFCL v4's bfcl-*-* categories), all ticked by default. */}
                          {isHarness && (
                          <aside className={styles.ev__rail}>
                            <div className={styles['ev__rail-head']}>
                              <div className={styles['ev__rail-head-row']}>
                                <p className={styles['ev__rail-title']}>
                                  <Layers size={13} /> Task categories
                                </p>
                                {harnessCategories.length > 0 && (
                                  <div className={styles['ev__rail-actions']}>
                                    <button
                                      type="button"
                                      className={styles.ev__link}
                                      onClick={() => dispatch(setDraft({ subgroup: harnessCategories }))}
                                    >
                                      Select all
                                    </button>
                                    <button type="button" className={styles.ev__link} onClick={clearAllSubgroups}>
                                      Unselect all
                                    </button>
                                  </div>
                                )}
                              </div>
                              <p className={styles['ev__rail-sub']}>
                                {selectedHarnessSuites.length === 0
                                  ? 'Select BFCL v4 to see its task categories.'
                                  : harnessCategories.length > 0
                                    ? `${harnessCategories.length} categories, ${selectedHarnessSuites
                                        .reduce((n, s) => n + (s.question_count ?? 0), 0)
                                        .toLocaleString()} tasks. All are selected by default — narrow as needed.`
                                    : `Task categories of "${selectedHarnessSuites.map((s) => s.name).join(', ')}".`}
                              </p>
                            </div>
                            <div className={styles['ev__rail-scroll']}>
                              {selectedHarnessSuites.length === 0 && (
                                <p className={styles['ev__rail-empty']}>No suite selected yet.</p>
                              )}
                              {harnessCatsLoading && <p className={styles['ev__rail-empty']}>Loading task categories…</p>}
                              {harnessCatErrors.map((s) => (
                                <div key={s.id}>
                                  <p className={styles.ev__error}>
                                    {s.name}: {harnessCatLoad[s.id]?.error}
                                  </p>
                                  <button type="button" className={styles.ev__link} onClick={() => loadHarnessCategories(s)}>
                                    Retry
                                  </button>
                                </div>
                              ))}
                              {selectedHarnessSuites.length > 0 &&
                                !harnessCatsLoading &&
                                harnessCatErrors.length === 0 &&
                                harnessCategories.length === 0 && (
                                  <p className={styles['ev__rail-empty']}>This suite has no task categories.</p>
                                )}
                              {harnessCategories.map((cat) => {
                                const on = draft.subgroup.includes(cat);
                                return (
                                  <button
                                    key={cat}
                                    type="button"
                                    className={`${styles['ev__check-row']} ${on ? styles['ev__check-row--on'] : ''}`}
                                    onClick={() => dispatch(setDraft({ subgroup: toggle(draft.subgroup, cat) }))}
                                  >
                                    <span className={`${styles.ev__check} ${on ? styles['ev__check--on'] : ''}`}>
                                      {on && <Check size={11} strokeWidth={3} />}
                                    </span>
                                    <span className={styles['ev__check-label']}>{cat}</span>
                                    {harnessTaskCounts[cat] !== undefined && (
                                      <span style={{ marginLeft: 'auto', opacity: 0.7, fontVariantNumeric: 'tabular-nums' }}>
                                        {harnessTaskCounts[cat].toLocaleString()}
                                      </span>
                                    )}
                                  </button>
                                );
                              })}
                            </div>
                          </aside>
                          )}
                          {!isHarness && (
                          <aside className={styles.ev__rail}>
                            <div className={styles['ev__rail-head']}>
                              <div className={styles['ev__rail-head-row']}>
                                <p className={styles['ev__rail-title']}>
                                  <Layers size={13} /> Subgroups
                                </p>
                                {suite && (suite as any).dataset_categories?.length > 0 && (
                                  <div className={styles['ev__rail-actions']}>
                                    <button type="button" className={styles.ev__link} onClick={selectAllSubgroups}>
                                      Select all
                                    </button>
                                    <button type="button" className={styles.ev__link} onClick={clearAllSubgroups}>
                                      Unselect all
                                    </button>
                                  </div>
                                )}
                              </div>
                              <p className={styles['ev__rail-sub']}>
                                {suite
                                  ? `All of "${suite.name}"'s categories are selected by default — narrow as needed.`
                                  : 'Select a suite to see its subgroups.'}
                              </p>
                            </div>
                            <div className={styles['ev__rail-scroll']}>
                              {!suite && <p className={styles['ev__rail-empty']}>No suite selected yet.</p>}
                              {suite && (suite as any).dataset_categories?.length === 0 && (
                                <p className={styles['ev__rail-empty']}>This suite has no subgroups.</p>
                              )}
                              {suite &&
                                ((suite as any).dataset_categories ?? []).map((cat: string) => {
                                  const on = draft.subgroup.includes(cat);
                                  return (
                                    <button
                                      key={cat}
                                      type="button"
                                      className={`${styles['ev__check-row']} ${on ? styles['ev__check-row--on'] : ''}`}
                                      onClick={() => dispatch(setDraft({ subgroup: toggle(draft.subgroup, cat) }))}
                                    >
                                      <span className={`${styles.ev__check} ${on ? styles['ev__check--on'] : ''}`}>
                                        {on && <Check size={11} strokeWidth={3} />}
                                      </span>
                                      <span className={styles['ev__check-label']}>{cat}</span>
                                    </button>
                                  );
                                })}
                            </div>
                          </aside>
                          )}
                        </div>
                      )}

                      {isHarness && selectedHarnessSuites.some(isHarnessSuiteEmpty) && (
                        <div className={styles['ev__dataset-empty-warning']}>
                          <Info size={14} />
                          <span>
                            One or more selected suites have no questions, so they can't be used for a run. Deselect
                            them to continue.
                          </span>
                        </div>
                      )}

                      {suite && (suite.question_count ?? 0) <= 0 && (
                        <div className={styles['ev__dataset-empty-warning']}>
                          <Info size={14} />
                          <span>
                            <strong>{suite.name || 'This test suite'}</strong> has no questions, so it can't be used for a
                            run. Pick a different test suite to continue.
                          </span>
                        </div>
                      )}

                      {datasetTab === 'upload' && !hideUploadTab && (
                        <div className={styles.ev__upload}>
                          <div className={styles.ev__field}>
                            <label className={styles.ev__label}>Name</label>
                            <input
                              className={styles.ev__input}
                              placeholder="e.g. Internal QA set v1"
                              value={uploadName}
                              onChange={(e) => setUploadName(e.target.value)}
                              disabled={datasetUploading}
                            />
                          </div>
                          <div className={styles.ev__field}>
                            <label className={styles.ev__label}>
                              Description <span className="opt">optional</span>
                            </label>
                            <input
                              className={styles.ev__input}
                              placeholder="What does this dataset cover?"
                              value={uploadDescription}
                              onChange={(e) => setUploadDescription(e.target.value)}
                              disabled={datasetUploading}
                            />
                          </div>
                          <div className={styles.ev__field}>
                            <label className={styles.ev__label}>Evaluation type</label>
                            <input className={styles.ev__input} value={draft.type || '—'} disabled readOnly />
                          </div>
                          <div className={styles.ev__field}>
                            <label className={styles.ev__label}>File</label>
                            <label className={`${styles.ev__drop} ${uploadFile ? styles['ev__drop--has'] : ''}`}>
                              <input
                                type="file"
                                accept={SUPPORTED_UPLOAD_EXTENSIONS.map((e) => `.${e}`).join(',')}
                                onChange={(e) => handleUploadFileChange(e.target.files?.[0] ?? null)}
                                disabled={datasetUploading}
                                hidden
                              />
                              {uploadFile ? (
                                <span className={styles['ev__drop-file']}>
                                  <FileText size={15} /> {uploadFile.name}
                                </span>
                              ) : (
                                <>
                                  <FileText size={15} /> Choose a .json, .jsonl, .arrow or .parquet file
                                </>
                              )}
                            </label>
                            {uploadFileError && <p className={styles.ev__error}>{uploadFileError}</p>}
                          </div>
                          {datasetUploadError && <p className={styles.ev__error}>{datasetUploadError}</p>}
                          <div className={styles['ev__upload-actions']}>
                            <button
                              type="button"
                              className={`${styles.ev__btn} ${styles['ev__btn--ghost']}`}
                              onClick={() => setDatasetTab('browse')}
                              disabled={datasetUploading}
                            >
                              Cancel
                            </button>
                            <button
                              type="button"
                              className={`${styles.ev__btn} ${styles['ev__btn--primary']}`}
                              onClick={submitUpload}
                              disabled={!canUpload}
                            >
                              {datasetUploading ? (
                                <>
                                  <Loader2 size={15} className={styles.ev__spin} /> Uploading…
                                </>
                              ) : (
                                <>
                                  <Upload size={15} /> Upload &amp; use
                                </>
                              )}
                            </button>
                          </div>
                        </div>
                      )}
                    </>
                  )}

                  {/* STEP 5 — SCORING */}
                  {step === 5 && (
                    // Harness has no judge panel, so its form takes the full width.
                    <div className={styles.ev__split} style={isHarness ? { gridTemplateColumns: 'minmax(0, 1fr)' } : undefined}>
                    <div className={`${styles.ev__form} ${styles['ev__form--scroll']}`}>
                      {/* How much to run (not harness — it uses n_tasks below) */}
                      {!isHarness && (
                      <section className={styles.ev__frow}>
                        <div className={styles['ev__frow-side']}>
                          <h3>How much to run</h3>
                          <p>
                            {isHarness
                              ? 'Questions taken from each suite, for every agent and model.'
                              : 'Questions taken from the suite, for every model.'}
                          </p>
                        </div>
                        <div className={styles['ev__frow-main']}>
                          <div className={styles.ev__inline}>
                            <div className={styles.ev__segctl}>
                              {[
                                { v: 'custom' as const, l: 'A sample' },
                                { v: 'full' as const, l: 'Every question' },
                              ].map((o) => (
                                <button
                                  key={o.v}
                                  type="button"
                                  className={`${styles.ev__segbtn} ${
                                    draft.runSamplesMode === o.v ? styles['ev__segbtn--on'] : ''
                                  }`}
                                  onClick={() => dispatch(setDraft({ runSamplesMode: o.v }))}
                                >
                                  {o.l}
                                </button>
                              ))}
                            </div>
                            {draft.runSamplesMode === 'custom' && (
                              <>
                                <input
                                  type="number"
                                  min={0}
                                  max={maxRunSamples}
                                  className={styles.ev__num}
                                  value={displayNumInput(draft.runSamples)}
                                  onChange={(e) => {
                                    // An emptied field is held as NaN so it shows blank instead
                                    // of snapping to 0; onBlur below (and launch) resolve it.
                                    const raw = parseNumInput(e.target.value);
                                    const val = Number.isNaN(raw) ? NaN : Math.min(maxRunSamples, Math.max(0, raw));
                                    dispatch(setDraft({ runSamples: val }));
                                  }}
                                  onBlur={() => {
                                    if (Number.isNaN(draft.runSamples)) dispatch(setDraft({ runSamples: 0 }));
                                  }}
                                />
                                <span className={styles['ev__inline-note']}>
                                  questions per {isHarness ? 'suite' : 'model'}
                                </span>
                              </>
                            )}
                          </div>
                          {isHarness ? (
                            <p className={styles.ev__formula}>
                              {sampleN !== null &&
                              selectedHarnessSuites.every((d) => (d.question_count ?? 0) >= sampleN)
                                ? `${sampleN} questions × ${selectedHarnessSuites.length} suites`
                                : `${harnessQuestionsPerPass.toLocaleString()} questions across ${
                                    selectedHarnessSuites.length
                                  } suites`}{' '}
                              × {draft.models.length} models × {draft.harnessAgents.length} agents ={' '}
                              <b>{harnessTaskCount.toLocaleString()} tasks</b>
                            </p>
                          ) : (
                            <p className={styles['ev__inline-note']}>
                              {draft.runSamplesMode === 'full'
                                ? 'Every question in the suite will be used.'
                                : `Up to ${maxRunSamples.toLocaleString()} questions available in this suite.`}
                            </p>
                          )}
                        </div>
                      </section>
                      )}

                      {/* What to score (not harness) */}
                      {!isHarness && (
                      <section className={styles.ev__frow}>
                        <div className={styles['ev__frow-side']}>
                          <h3>What to score</h3>
                          {hideMetricsStep ? (
                            <p>Fixed for this run.</p>
                          ) : (
                            <>
                              <p>
                                {draft.metrics.length} of {metricsCatalog.length + customMetricsForType.length} {scorerWord}{' '}
                                selected.
                              </p>
                              <div className={styles['ev__metrics-actions']}>
                                <button type="button" className={styles.ev__link} onClick={selectAllBuiltinMetrics}>
                                  Select all
                                </button>
                                <button type="button" className={styles.ev__link} onClick={clearBuiltinMetrics}>
                                  Clear
                                </button>
                              </div>
                              {(metricsCatalog.length > 0 || customMetricsForType.length > 0) &&
                                draft.metrics.length === 0 && (
                                  <p className={styles['ev__frow-req']}>Required: pick at least one</p>
                                )}
                            </>
                          )}
                        </div>
                        <div className={styles['ev__frow-main']}>
                          {hideMetricsStep ? (
                            <p className={styles['ev__inline-note']}>
                              {isAgentBenchmarkNoFramework
                                ? 'Metrics are not configurable without a selected framework. A judge model is still required.'
                                : 'Metrics are not configurable for standard (non-custom) benchmarks. A judge model is still required.'}
                            </p>
                          ) : (
                            <>
                              <div className={styles['ev__step-toolbar']} style={{ marginBottom: 0 }}>
                                <div className={styles['ev__toolbar-search']}>
                                  <Search size={14} />
                                  <input
                                    placeholder={`Search ${scorerWord}`}
                                    value={metricSearch}
                                    onChange={(e) => setMetricSearch(e.target.value)}
                                  />
                                </div>
                                <button
                                  type="button"
                                  className={styles['ev__toolbar-refresh']}
                                  onClick={refreshMetrics}
                                  disabled={metricsRefreshing}
                                  title={`Refresh ${scorerWord}`}
                                >
                                  <RefreshCw size={14} className={metricsRefreshing ? styles.ev__spin : ''} />
                                </button>
                              </div>

                              {metricsRefreshing ? (
                                <div className={styles.ev__chips} aria-busy="true" aria-label="Loading metrics">
                                  {Array.from({ length: SKELETON_CHIP_COUNT }).map((_, i) => (
                                    <span
                                      key={i}
                                      className={`${styles['ev__skel-block']} ${styles['ev__skel-block--chip']}`}
                                      style={{ width: 64 + ((i * 37) % 90) }}
                                    />
                                  ))}
                                </div>
                              ) : (
                                <div className={styles.ev__chips}>
                                  {filteredMetrics.map((name: string) => {
                                    const on = draft.metrics.includes(name);
                                    return (
                                      <button
                                        key={name}
                                        type="button"
                                        className={`${styles.ev__chip} ${on ? styles['ev__chip--on'] : ''}`}
                                        aria-pressed={on}
                                        onClick={() => dispatch(setDraft({ metrics: toggle(draft.metrics, name) }))}
                                      >
                                        {name}
                                      </button>
                                    );
                                  })}
                                  {metricsCatalog.length === 0 && (
                                    <p className={styles['ev__inline-note']}>No {scorerWord} available for this type.</p>
                                  )}
                                  {metricsCatalog.length > 0 && filteredMetrics.length === 0 && (
                                    <p className={styles['ev__inline-note']}>Nothing matches "{metricSearch}".</p>
                                  )}
                                </div>
                              )}

                              {/* Custom metrics: stored by id in draft.metrics, alongside
                                  the built-in names. Shown whenever the catalog has any. */}
                              {customMetricsCatalog.length > 0 && (
                                <>
                                  <p className={styles.ev__sublabel}>
                                    Custom
                                    <button type="button" className={styles.ev__link} onClick={selectAllCustomMetrics}>
                                      Select all
                                    </button>
                                    <button type="button" className={styles.ev__link} onClick={clearCustomMetrics}>
                                      Clear
                                    </button>
                                  </p>
                                  <div className={styles.ev__chips}>
                                    {filteredCustomMetrics.map((c) => {
                                      const on = draft.metrics.includes(c.id);
                                      return (
                                        <button
                                          key={c.id}
                                          type="button"
                                          className={`${styles.ev__chip} ${styles['ev__chip--custom']} ${
                                            on ? styles['ev__chip--on'] : ''
                                          }`}
                                          aria-pressed={on}
                                          onClick={() => dispatch(setDraft({ metrics: toggle(draft.metrics, c.id) }))}
                                          title={c.description || c.name}
                                        >
                                          {c.name}
                                          {c.required_judge && <Gavel size={11} className={styles['ev__chip-judge-icon']} />}
                                        </button>
                                      );
                                    })}
                                    {customMetricsForType.length === 0 && (
                                      <p className={styles['ev__inline-note']}>No custom metrics for this type.</p>
                                    )}
                                    {customMetricsForType.length > 0 && filteredCustomMetrics.length === 0 && (
                                      <p className={styles['ev__inline-note']}>Nothing matches "{metricSearch}".</p>
                                    )}
                                  </div>
                                </>
                              )}
                            </>
                          )}
                        </div>
                      </section>

                      )}

                      {/* Harness Metrics step: two setting cards (tasks, timeout)
                          and the GET /harbor/metrics picker as selectable cards. */}
                      {isHarness &&
                        (() => {
                          const nTasks = Number.isNaN(draft.runSamples) ? NaN : draft.runSamples;
                          const setTasks = (v: number) =>
                            dispatch(
                              setDraft({
                                runSamplesMode: 'custom',
                                runSamples: Number.isNaN(v) ? NaN : Math.min(harnessMaxTasks, Math.max(0, v)),
                              })
                            );
                          const tasksShare = harnessMaxTasks > 0 && !Number.isNaN(nTasks) ? Math.min(1, nTasks / harnessMaxTasks) : 0;
                          const taskPresets = Array.from(new Set([10, 25, 50, 100].filter((n) => n < harnessMaxTasks)));
                          const timeoutPresets = [
                            { s: 1800, l: '30 min' },
                            { s: 3600, l: '1 h' },
                            { s: 7200, l: '2 h' },
                            { s: 14400, l: '4 h' },
                          ];
                          const timeoutValid =
                            !Number.isNaN(harnessTimeout) &&
                            harnessTimeout >= MIN_HARNESS_TIMEOUT &&
                            harnessTimeout <= MAX_HARNESS_TIMEOUT;
                          const tasksValid = !Number.isNaN(nTasks) && nTasks >= 1 && nTasks <= harnessMaxTasks;
                          return (
                            <div className={styles.ev__hm}>
                              <div className={styles['ev__hm-grid']}>
                                {/* n_tasks */}
                                <div className={styles['ev__hm-card']}>
                                  <div className={styles['ev__hm-head']}>
                                    <span className={styles['ev__hm-icon']}>
                                      <LayoutGrid size={16} />
                                    </span>
                                    <div>
                                      <p className={styles['ev__hm-title']}>Tasks to run</p>
                                      <p className={styles['ev__hm-sub']}>
                                        From the {draft.subgroup.length} task categor{draft.subgroup.length === 1 ? 'y' : 'ies'} you
                                        picked. Sent as n_tasks.
                                      </p>
                                    </div>
                                  </div>
                                  <div className={styles['ev__hm-value']}>
                                    <button
                                      type="button"
                                      className={styles['ev__hm-step']}
                                      aria-label="Fewer tasks"
                                      disabled={Number.isNaN(nTasks) || nTasks <= 1}
                                      onClick={() => setTasks((Number.isNaN(nTasks) ? 1 : nTasks) - 1)}
                                    >
                                      <Minus size={14} />
                                    </button>
                                    <input
                                      type="number"
                                      className={styles['ev__hm-input']}
                                      min={1}
                                      max={harnessMaxTasks}
                                      aria-label="n_tasks"
                                      value={displayNumInput(draft.runSamples)}
                                      onChange={(e) => setTasks(parseNumInput(e.target.value))}
                                      onBlur={() => {
                                        const v = draft.runSamples;
                                        const fixed =
                                          Number.isNaN(v) || v < 1 ? Math.min(1, harnessMaxTasks) : Math.min(harnessMaxTasks, v);
                                        if (fixed !== v) dispatch(setDraft({ runSamples: fixed }));
                                      }}
                                    />
                                    <button
                                      type="button"
                                      className={styles['ev__hm-step']}
                                      aria-label="More tasks"
                                      disabled={!Number.isNaN(nTasks) && nTasks >= harnessMaxTasks}
                                      onClick={() => setTasks((Number.isNaN(nTasks) ? 0 : nTasks) + 1)}
                                    >
                                      <Plus size={14} />
                                    </button>
                                    <span className={styles['ev__hm-of']}>
                                      of <b>{harnessMaxTasks.toLocaleString()}</b> available
                                    </span>
                                  </div>
                                  <div className={styles['ev__hm-meter']}>
                                    <i style={{ width: `${Math.round(tasksShare * 100)}%` }} />
                                  </div>
                                  <div className={styles['ev__hm-presets']}>
                                    {taskPresets.map((n) => (
                                      <button
                                        key={n}
                                        type="button"
                                        className={`${styles['ev__hm-preset']} ${nTasks === n ? styles['ev__hm-preset--on'] : ''}`}
                                        onClick={() => setTasks(n)}
                                      >
                                        {n}
                                      </button>
                                    ))}
                                    <button
                                      type="button"
                                      className={`${styles['ev__hm-preset']} ${
                                        nTasks === harnessMaxTasks ? styles['ev__hm-preset--on'] : ''
                                      }`}
                                      onClick={() => setTasks(harnessMaxTasks)}
                                    >
                                      All ({harnessMaxTasks.toLocaleString()})
                                    </button>
                                  </div>
                                  {!tasksValid && (
                                    <p className={styles['ev__hm-err']}>
                                      Enter 1 to {harnessMaxTasks.toLocaleString()}.
                                    </p>
                                  )}
                                </div>

                                {/* timeout */}
                                <div className={styles['ev__hm-card']}>
                                  <div className={styles['ev__hm-head']}>
                                    <span className={styles['ev__hm-icon']}>
                                      <Timer size={16} />
                                    </span>
                                    <div>
                                      <p className={styles['ev__hm-title']}>Timeout</p>
                                      <p className={styles['ev__hm-sub']}>
                                        How long the harness waits before stopping. Sent as harbor_config.timeout.
                                      </p>
                                    </div>
                                  </div>
                                  <div className={styles['ev__hm-value']}>
                                    <input
                                      type="number"
                                      className={styles['ev__hm-input']}
                                      min={MIN_HARNESS_TIMEOUT}
                                      max={MAX_HARNESS_TIMEOUT}
                                      aria-label="Timeout in seconds"
                                      value={displayNumInput(harnessTimeout)}
                                      onChange={(e) => setHarnessTimeout(parseNumInput(e.target.value))}
                                      onBlur={() => setHarnessTimeout((t) => clampHarnessTimeout(t))}
                                    />
                                    <span className={styles['ev__hm-of']}>
                                      seconds{timeoutValid ? (
                                        <>
                                          {' '}
                                          = <b>{humanizeSeconds(harnessTimeout)}</b>
                                        </>
                                      ) : null}
                                    </span>
                                  </div>
                                  <div className={styles['ev__hm-presets']}>
                                    {timeoutPresets.map((p) => (
                                      <button
                                        key={p.s}
                                        type="button"
                                        className={`${styles['ev__hm-preset']} ${
                                          harnessTimeout === p.s ? styles['ev__hm-preset--on'] : ''
                                        }`}
                                        onClick={() => setHarnessTimeout(p.s)}
                                      >
                                        {p.l}
                                        {p.s === DEFAULT_HARNESS_TIMEOUT ? ' · default' : ''}
                                      </button>
                                    ))}
                                  </div>
                                  <p className={timeoutValid ? styles['ev__hm-sub'] : styles['ev__hm-err']}>
                                    Allowed: {MIN_HARNESS_TIMEOUT} to {MAX_HARNESS_TIMEOUT.toLocaleString()} seconds.
                                  </p>
                                </div>
                              </div>

                              {/* metrics from GET /harbor/metrics */}
                              <div className={styles['ev__hm-card']}>
                                <div className={styles['ev__hm-head']}>
                                  <span className={styles['ev__hm-icon']}>
                                    <Gavel size={16} />
                                  </span>
                                  <div>
                                    <p className={styles['ev__hm-title']}>Metrics</p>
                                    <p className={styles['ev__hm-sub']}>
                                      Pick what to measure. Always-computed metrics are included automatically.
                                    </p>
                                  </div>
                                  {harborMetricsStatus === 'loaded' && harborMetrics.length > 0 && (
                                    <div className={styles['ev__hm-head-side']}>
                                      <span>
                                        <b>{selectedHarborDimensions.length}</b> of {harborMetrics.length} selected
                                      </span>
                                      <button
                                        type="button"
                                        className={styles.ev__link}
                                        onClick={() => setHarborDimensions(harborMetrics.map((m) => m.name))}
                                      >
                                        Select all
                                      </button>
                                      <button
                                        type="button"
                                        className={styles.ev__link}
                                        onClick={() => setHarborDimensions(Array.from(harborLocked))}
                                      >
                                        Clear
                                      </button>
                                    </div>
                                  )}
                                </div>

                                {harborMetricsStatus === 'loading' || harborMetricsStatus === 'idle' ? (
                                  <div className={styles['ev__hm-metrics']} aria-busy="true" aria-label="Loading metrics">
                                    {Array.from({ length: 4 }).map((_, i) => (
                                      <span key={i} className={styles['ev__skel-block']} style={{ height: 72, borderRadius: 12 }} />
                                    ))}
                                  </div>
                                ) : harborMetricsStatus === 'error' ? (
                                  <p className={styles['ev__hm-err']}>
                                    {harborMetricsError}{' '}
                                    <button type="button" className={styles.ev__link} onClick={loadHarborMetrics}>
                                      Retry
                                    </button>
                                  </p>
                                ) : harborMetrics.length === 0 ? (
                                  <p className={styles['ev__hm-sub']}>No metrics available.</p>
                                ) : (
                                  <>
                                    <div className={styles['ev__hm-metrics']}>
                                      {harborMetrics.map((m) => {
                                        const locked = harborLocked.has(m.name);
                                        const on = locked || harborDimensions.includes(m.name);
                                        return (
                                          <button
                                            key={m.name}
                                            type="button"
                                            role="checkbox"
                                            aria-checked={on}
                                            aria-disabled={locked}
                                            className={`${styles['ev__hm-metric']} ${on ? styles['ev__hm-metric--on'] : ''} ${
                                              locked ? styles['ev__hm-metric--locked'] : ''
                                            }`}
                                            onClick={() => toggleHarborDimension(m.name)}
                                          >
                                            <span className={`${styles['ev__hm-check']} ${on ? styles['ev__hm-check--on'] : ''}`}>
                                              <Check size={11} strokeWidth={3} />
                                            </span>
                                            <span style={{ minWidth: 0 }}>
                                              <span className={styles['ev__hm-metric-name']}>
                                                {m?.display_name || m.name}
                                                {locked && <span className={styles['ev__hm-badge']}>Always on</span>}
                                              </span>
                                              {m?.description && (
                                                <span className={styles['ev__hm-metric-desc']}>{m.description}</span>
                                              )}
                                            </span>
                                          </button>
                                        );
                                      })}
                                    </div>
                                    {selectedHarborDimensions.length === 0 && (
                                      <p className={styles['ev__hm-err']}>Pick at least one metric.</p>
                                    )}
                                  </>
                                )}
                              </div>
                            </div>
                          );
                        })()}

                      {/* Retest on wrong — Model and RAG always; Agent only with a framework */}
                      {retestShown && (
                        <section className={styles.ev__frow}>
                          <div className={styles['ev__frow-side']}>
                            <h3>Retest on wrong</h3>
                            <p>Re-grade a wrong answer before marking it failed.</p>
                            {draft.retestOnWrong && !draft.retestVerifyMetric && (
                              <p className={styles['ev__frow-req']}>Required: pick a verify metric</p>
                            )}
                          </div>
                          <div className={styles['ev__frow-main']}>
                            <div className={styles.ev__inline}>
                              <div className={styles.ev__segctl}>
                                <button
                                  type="button"
                                  className={`${styles.ev__segbtn} ${!draft.retestOnWrong ? styles['ev__segbtn--on'] : ''}`}
                                  onClick={() =>
                                    dispatch(
                                      setDraft({
                                        retestOnWrong: false,
                                        retestMaxRounds: DEFAULT_RETEST_ROUNDS,
                                        retestVerifyMetric: null,
                                      })
                                    )
                                  }
                                >
                                  Off
                                </button>
                                <button
                                  type="button"
                                  className={`${styles.ev__segbtn} ${draft.retestOnWrong ? styles['ev__segbtn--on'] : ''}`}
                                  onClick={() => dispatch(setDraft({ retestOnWrong: true }))}
                                >
                                  On
                                </button>
                              </div>
                              {draft.retestOnWrong && (
                                <>
                                  <input
                                    type="number"
                                    className={styles.ev__num}
                                    min={MIN_RETEST_ROUNDS}
                                    max={MAX_RETEST_ROUNDS}
                                    value={displayNumInput(draft.retestMaxRounds)}
                                    onChange={(e) => updateRetestMaxRounds(parseNumInput(e.target.value))}
                                    onBlur={clampRetestMaxRoundsOnBlur}
                                  />
                                  <span className={styles['ev__inline-note']}>
                                    rounds at most ({MIN_RETEST_ROUNDS} to {MAX_RETEST_ROUNDS})
                                  </span>
                                </>
                              )}
                            </div>
                            {draft.retestOnWrong && (
                              <>
                                <p className={styles.ev__sublabel}>Verify each retest with one metric</p>
                                <div className={styles.ev__chips}>
                                  {metricsCatalog.map((name: string) => {
                                    const on = draft.retestVerifyMetric === name;
                                    return (
                                      <button
                                        key={name}
                                        type="button"
                                        className={`${styles.ev__chip} ${on ? styles['ev__chip--on'] : ''}`}
                                        aria-pressed={on}
                                        onClick={() => dispatch(setDraft({ retestVerifyMetric: on ? null : name }))}
                                      >
                                        {name}
                                      </button>
                                    );
                                  })}
                                  {metricsCatalog.length === 0 && (
                                    <p className={styles['ev__inline-note']}>No metrics available to verify against.</p>
                                  )}
                                </div>
                              </>
                            )}
                          </div>
                        </section>
                      )}

                      {/* Instruction — optional; harness suites carry their own */}
                      {!isHarness && (
                        <section className={styles.ev__frow}>
                          <div className={styles['ev__frow-side']}>
                            <h3>Instruction</h3>
                            <p>Optional. Extra context for how the models should approach this run.</p>
                            <div className={styles['ev__metrics-actions']}>
                              <button
                                type="button"
                                className={styles.ev__link}
                                onClick={generateInstruction}
                                disabled={instructionGenerating || !draft.dataset || draft.models.length === 0}
                                title="Generate a default instruction from a sample of this dataset"
                              >
                                {instructionGenerating ? 'Generating…' : 'Generate a draft'}
                              </button>
                            </div>
                          </div>
                          <div className={styles['ev__frow-main']}>
                            <textarea
                              className={styles['ev__instruction-textarea']}
                              placeholder="Describe how the models should approach this evaluation, or generate a draft to edit."
                              value={draft.instruction}
                              onChange={(e) => dispatch(setDraft({ instruction: e.target.value }))}
                              rows={4}
                            />
                            {instructionError && <p className={styles.ev__error}>{instructionError}</p>}
                          </div>
                        </section>
                      )}
                    </div>

                    {/* Who judges — mandatory for every type except harness (its
                        request has no judge field). Its own side panel, same
                        pattern as the Models step's "In this run". */}
                    {!isHarness && (
                    <aside className={`${styles.ev__panel} ${styles['ev__panel--pinned']}`}>
                      {/* Pinned: heading, guidance, required note and search.
                          Only the list of candidate models below scrolls. */}
                      <div className={styles['ev__panel-fixed']}>
                        {panelHead({
                          icon: <Gavel size={15} />,
                          eyebrow: 'Scoring',
                          title: 'Who judges',
                          action: judgeModel ? (
                            <span className={styles['ev__panel-chip']}>
                              <Check size={11} strokeWidth={3} /> {judgeModel.name || 'Unnamed model'}
                            </span>
                          ) : (
                            <span className={`${styles['ev__panel-chip']} ${styles['ev__panel-chip--req']}`}>Required</span>
                          ),
                        })}
                        <section className={styles.ev__psec}>
                        <div className={styles['ev__psec-hdr']}>
                          <h3>
                            Judge model <em>{filteredJudgeModels.length}</em>
                          </h3>
                          <span className={styles['ev__psec-hint']}>pick one</span>
                        </div>
                        <p className={styles['ev__panel-note']}>
                          One model grades open-ended answers. Pick one that is not under test if you can.
                        </p>
                        <div className={styles.ev__sbar}>
                          <span className={styles['ev__sbar-icon']}>
                            <Search size={15} strokeWidth={2.2} />
                          </span>
                          <input
                            type="text"
                            placeholder="Search judge models"
                            aria-label="Search judge models"
                            value={judgeSearch}
                            onChange={(e) => setJudgeSearch(e.target.value)}
                          />
                          {judgeSearch && (
                            <>
                              <span
                                className={`${styles['ev__sbar-count']} ${
                                  filteredJudgeModels.length === 0 ? styles['ev__sbar-count--none'] : ''
                                }`}
                              >
                                {filteredJudgeModels.length === 0
                                  ? 'No matches'
                                  : `${filteredJudgeModels.length} result${filteredJudgeModels.length === 1 ? '' : 's'}`}
                              </span>
                              <button
                                type="button"
                                className={styles['ev__sbar-clear']}
                                onClick={() => setJudgeSearch('')}
                                aria-label="Clear search"
                              >
                                <X size={12} strokeWidth={2.5} />
                              </button>
                            </>
                          )}
                        </div>
                        </section>
                      </div>

                      <div className={styles['ev__panel-scroll']}>
                        {judgeCandidateModels.length === 0 ? (
                          <p className={styles['ev__panel-note']}>No healthy models available yet.</p>
                        ) : filteredJudgeModels.length === 0 ? (
                          <p className={styles['ev__panel-note']}>No models match "{judgeSearch}".</p>
                        ) : (
                          filteredJudgeModels.map((m) => {
                            const on = draft.judgeModelId === m.id;
                            const providerName = providers.find((p) => p?.id === m.provider_id)?.name ?? m.provider_id;
                            const underTest = draft.models.includes(m.id);
                            return (
                              <button
                                key={m.id}
                                type="button"
                                className={`${styles.ev__jcard} ${on ? styles['ev__jcard--on'] : ''}`}
                                aria-pressed={on}
                                onClick={() => dispatch(setDraft({ judgeModelId: on ? null : m.id }))}
                              >
                                <span className={styles['ev__jcard-head']}>
                                  <span className={`${styles.ev__radio} ${on ? styles['ev__radio--on'] : ''}`} />
                                  <span className={styles['ev__srow-icon']}>
                                    <Gavel size={14} />
                                  </span>
                                  <span className={styles['ev__jcard-id']}>
                                    <span className={styles['ev__jcard-name']} title={m.name || 'Unnamed model'}>
                                      {m.name || 'Unnamed model'}
                                    </span>
                                    <span className={styles['ev__jcard-provider']}>{providerName}</span>
                                  </span>
                                  {underTest && (
                                    <span
                                      className={styles['ev__jcard-flag']}
                                      title="This model is also being evaluated in this run"
                                    >
                                      Under test
                                    </span>
                                  )}
                                </span>
                                <span className={styles['ev__jcard-stats']}>
                                  <span className={styles.ev__stat}>
                                    <span className={styles['ev__stat-k']}>Context</span>
                                    <span className={styles['ev__stat-v']}>{formatContextWindow(m.context_window)}</span>
                                  </span>
                                  <span className={styles.ev__stat}>
                                    <span className={styles['ev__stat-k']}>Input /1M</span>
                                    <span className={styles['ev__stat-v']}>{formatPrice(m.input_price)}</span>
                                  </span>
                                  <span className={styles.ev__stat}>
                                    <span className={styles['ev__stat-k']}>Output /1M</span>
                                    <span className={styles['ev__stat-v']}>{formatPrice(m.output_price)}</span>
                                  </span>
                                </span>
                              </button>
                            );
                          })
                        )}
                      </div>
                    </aside>
                    )}
                    </div>
                  )}

                  {/* STEP 6 — REVIEW (scrolls when the settings don't fit) */}
                  {step === 6 && (
                    <div className={styles['ev__review-scroll']}>
                      <div className={styles.ev__banner}>
                        <div style={{ minWidth: 0 }}>
                          <p className={styles['ev__banner-title']}>{draft.name || 'Untitled run'}</p>
                          <p className={styles['ev__banner-sub']}>{reviewSummaryLine}</p>
                        </div>
                        <div className={styles['ev__banner-stats']}>
                          {reviewStats.map((st) => (
                            <div key={st.k}>
                              <span>{st.k}</span>
                              <b>{st.v}</b>
                            </div>
                          ))}
                        </div>
                      </div>

                      {/* Run matrix — every agent runs every selected model on every
                          selected suite; each cell is that agent's task count. */}
                      {isHarness && (
                        <>
                          <div className={styles.ev__sechead}>
                            <h3>Run matrix</h3>
                            <span>
                              Each cell runs on{' '}
                              {selectedModels.map((m) => m.name || 'Unnamed model').join(' and ') || 'no models yet'}
                            </span>
                          </div>
                          <div className={`${styles['ev__table-wrap']} ${styles['ev__table-wrap--static']}`}>
                            <table className={`${styles.ev__table} ${styles['ev__table--static']}`}>
                              <thead>
                                <tr>
                                  <th>Suite</th>
                                  <th>Use case</th>
                                  {harnessAgentTitles.map((t) => (
                                    <th key={t} className={styles['ev__table-num']}>
                                      {t}
                                    </th>
                                  ))}
                                </tr>
                              </thead>
                              <tbody>
                                {selectedHarnessSuites.map((d) => (
                                  <tr key={d.id}>
                                    <td>
                                      <b>{d.name}</b>
                                    </td>
                                    <td>{d.use_case || '—'}</td>
                                    {harnessAgentTitles.map((t) => (
                                      <td key={t} className={styles['ev__table-num']}>
                                        {(suiteQuestions(d.question_count ?? 0) * draft.models.length).toLocaleString()} tasks
                                      </td>
                                    ))}
                                  </tr>
                                ))}
                              </tbody>
                            </table>
                          </div>
                          {uncoveredUseCases.length > 0 && (
                            <p className={styles.ev__secnote}>
                              {uncoveredUseCases.join(', ')} {uncoveredUseCases.length === 1 ? 'is' : 'are'} not covered by
                              this run.
                            </p>
                          )}
                        </>
                      )}

                      <div className={styles.ev__sechead}>
                        <h3>Settings</h3>
                      </div>
                      <div className={styles.ev__settings}>
                        {reviewRows.map((r) => (
                          <div key={r.k} className={styles['ev__settings-row']}>
                            <span className={styles['ev__settings-k']}>{r.k}</span>
                            <span className={styles['ev__settings-v']}>{r.v}</span>
                            <button type="button" className={styles.ev__link} onClick={() => goToStep(r.step)} disabled={launching}>
                              Edit
                            </button>
                          </div>
                        ))}
                      </div>

                      {launchError && (
                        <p className={styles.ev__error} ref={launchErrorRef}>
                          {launchError}
                        </p>
                      )}
                    </div>
                  )}
                </div>
                </StepErrorBoundary>
              </div>

              {/* ---- footer nav ---- */}
              <div className={styles.ev__footer}>
                <button
                  type="button"
                  className={`${styles.ev__btn} ${styles['ev__btn--ghost']}`}
                  onClick={() => (step > 0 ? goBack() : navigate('/app/dashboard'))}
                  disabled={launching}
                >
                  {step === 0 ? 'Cancel' : 'Back'}
                </button>

                <div style={{ display: 'flex', alignItems: 'center', gap: 16 }}>
                  {step === 0 && canGo() && (
                    <span className={styles.ev__hint}>
                      <kbd>↵</kbd> Enter to continue
                    </span>
                  )}
                  {step < totalSteps - 1 ? (
                    <>
                      {blocker && <span className={styles.ev__blocker}>{blocker}</span>}
                      <button
                        type="button"
                        className={`${styles.ev__btn} ${styles['ev__btn--primary']}`}
                        onClick={goNext}
                        disabled={!canGo()}
                      >
                        Next
                      </button>
                    </>
                  ) : (
                    <>
                      <span className={styles.ev__blocker}>You can follow progress in History after launch.</span>
                      <button
                        type="button"
                        className={`${styles.ev__btn} ${styles['ev__btn--launch']}`}
                        onClick={launch}
                        disabled={launching}
                      >
                        {launching ? (
                          <>
                            <Loader2 size={16} className={styles.ev__spin} /> Launching…
                          </>
                        ) : (
                          'Launch run'
                        )}
                      </button>
                    </>
                  )}
                </div>
              </div>
            </section>
          </div>
        </div>
      </div>

      {/* Change-2: dataset preview slider — right-to-left panel showing
          GET /datasets/{id}/preview?limit={limit} for the clicked suite. */}
      {previewOpen && (
        <div className={styles['ev-preview-overlay']} onClick={closePreview}>
          <aside
            className={styles['ev-preview-panel']}
            role="dialog"
            aria-modal="true"
            aria-label={`Preview ${previewDatasetName}`}
            onClick={(e) => e.stopPropagation()}
          >
            <div className={styles['ev-preview-head']}>
              <div className={styles['ev-preview-head-main']}>
                <p className={styles['ev-preview-eyebrow']}>Test suite preview</p>
                <h3 className={styles['ev-preview-title']}>{previewDatasetName || 'Dataset'}</h3>
              </div>
              <button type="button" className={styles['ev-preview-close']} onClick={closePreview} title="Close preview">
                <X size={16} />
              </button>
            </div>

            <div className={styles['ev-preview-controls']}>
              <div className={styles['ev-preview-limit']}>
                <label className={styles['ev-preview-limit-label']}>
                  Page {previewCurrentPage} of {previewTotalPages}
                  <span className={styles['ev-preview-limit-range']}>
                    {' '}
                    ({PREVIEW_PAGE_SIZE} per page
                    {previewQuestionCount > 0 ? `, ${previewQuestionCount.toLocaleString()} total` : ''})
                  </span>
                </label>
                <div className={styles['ev-preview-limit-controls']}>
                  <button
                    type="button"
                    className={styles['ev-preview-stepper-btn']}
                    onClick={goToPreviewPrevPage}
                    disabled={previewLoading || !previewHasPrevPage}
                    aria-label="Previous page"
                    title="Previous page"
                  >
                    <ChevronLeft size={14} />
                  </button>
                  <button
                    type="button"
                    className={styles['ev-preview-stepper-btn']}
                    onClick={goToPreviewNextPage}
                    disabled={previewLoading || !previewHasNextPage}
                    aria-label="Next page"
                    title="Next page"
                  >
                    <ChevronRight size={14} />
                  </button>
                </div>
              </div>
              <button
                type="button"
                className={`${styles.ev__btn} ${styles['ev__btn--primary']}`}
                onClick={() => previewDatasetId && fetchPreviewPage(previewDatasetId, previewOffset)}
                disabled={previewLoading}
                title="Reload this page"
              >
                {previewLoading ? (
                  <>
                    <Loader2 size={15} className={styles.ev__spin} /> Loading…
                  </>
                ) : (
                  <>
                    <RefreshCw size={15} /> Reload
                  </>
                )}
              </button>
            </div>

            <div className={styles['ev-preview-body']}>
              {previewError && <p className={styles.ev__error}>{previewError}</p>}

              {previewLoading && (
                <div className={styles['ev-preview-skel-list']} aria-busy="true" aria-label="Loading preview">
                  {Array.from({ length: 5 }).map((_, i) => (
                    <div key={i} className={styles['ev-preview-skel-card']}>
                      <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--line']}`} style={{ width: '85%' }} />
                      <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--line']}`} style={{ width: '60%' }} />
                      <span className={`${styles['ev__skel-block']} ${styles['ev__skel-block--line']}`} style={{ width: '40%' }} />
                    </div>
                  ))}
                </div>
              )}

              {!previewLoading &&
                !previewError &&
                previewData &&
                (() => {
                  // Guard against `questions` being missing/non-array on the
                  // response — accessing .length/.map directly on that would
                  // throw if the API ever omits or nulls the field.
                  const previewQuestions = Array.isArray(previewData.questions) ? previewData.questions : [];

                  if (previewQuestions.length === 0) {
                    return <p className={styles.ev__empty}>This suite returned no sample questions.</p>;
                  }

                  return (
                    <div className={styles['ev-preview-list']}>
                      {previewQuestions.map((q, i) => {
                        // Two response shapes are both seen in practice —
                        // resolve whichever fields are actually present
                        // rather than assuming one fixed shape (see
                        // DatasetPreviewQuestion in types).
                        const promptText = q?.input?.prompt ?? q?.input?.question;
                        const inputSource = q?.input?.source;
                        const inputType = q?.input?.type;
                        const inputLanguage = q?.input?.language;
                        const expectedAnswer = q?.expected?.answer;
                        const expectedDocId = q?.expected?.doc_id;
                        const expectedSectionId = q?.expected?.section_id;
                        const metadataEntries =
                          q?.metadata && typeof q.metadata === 'object' ? flattenMetadata(q.metadata) : [];
                        const questionImages = Array.isArray(q?.input?.images) ? (q.input!.images as string[]) : [];

                        return (
                          <div key={q?.id ?? i} className={styles['ev-preview-q']}>
                            <div className={styles['ev-preview-q-head']}>
                              <span className={styles['ev-preview-q-index']}>Q{previewOffset + i + 1}</span>
                              {q?.category && <span className={styles['ev-preview-q-cat']}>{q.category}</span>}
                              {q?.subgroup && <span className={styles['ev-preview-q-cat']}>{q.subgroup}</span>}
                              {inputType && <span className={styles['ev-preview-q-cat']}>{String(inputType)}</span>}
                              {inputLanguage && <span className={styles['ev-preview-q-cat']}>{String(inputLanguage)}</span>}
                              {q?.question_type && <span className={styles['ev-preview-q-cat']}>{String(q.question_type)}</span>}
                            </div>

                            {promptText != null && (
                              <p className={styles['ev-preview-q-prompt']}>{String(promptText)}</p>
                            )}
                            {inputSource != null && (
                              <p className={styles['ev-preview-q-source']}>
                                <span>Source</span> {String(inputSource)}
                              </p>
                            )}

                            {questionImages.length > 0 && (
                              <div className={styles['ev-preview-q-images']}>
                                {questionImages.map((imgPath, imgIdx) => (
                                  <button
                                    key={`${imgPath}-${imgIdx}`}
                                    type="button"
                                    className={styles['ev-preview-q-image-btn']}
                                    onClick={() => openImagePreview(questionImages, imgIdx)}
                                    title={imgPath}
                                  >
                                    <ImageIcon size={13} />
                                    {imgPath.split('/').pop() || `Image ${imgIdx + 1}`}
                                  </button>
                                ))}
                              </div>
                            )}

                            {Array.isArray(q?.choices) && q.choices.length > 0 && (
                              <ul className={styles['ev-preview-q-choices']}>
                                {q.choices.map((c, ci) => (
                                  <li key={ci}>{String(c)}</li>
                                ))}
                              </ul>
                            )}

                            {expectedAnswer !== undefined && expectedAnswer !== null && (
                              <p className={styles['ev-preview-q-answer']}>
                                <span>Expected</span> {String(expectedAnswer)}
                              </p>
                            )}
                            {(expectedDocId != null || expectedSectionId != null) && (
                              <p className={styles['ev-preview-q-answer']}>
                                <span>Reference</span>{' '}
                                {[expectedDocId != null ? `doc ${expectedDocId}` : null, expectedSectionId != null ? `section ${expectedSectionId}` : null]
                                  .filter(Boolean)
                                  .join(' · ')}
                              </p>
                            )}

                            {metadataEntries.length > 0 && (
                              <div className={styles['ev-preview-q-meta']}>
                                {metadataEntries.map(([key, value]) => (
                                  <span key={key} className={styles['ev-preview-q-meta-item']}>
                                    <b>{key}</b>
                                    {String(value)}
                                  </span>
                                ))}
                              </div>
                            )}
                          </div>
                        );
                      })}
                    </div>
                  );
                })()}
            </div>
          </aside>
        </div>
      )}

      {/* Image lightbox — resolves a MinIO object key from a preview
          question's input.images[] to a blob URL on demand and shows it
          full-size, mirroring MinIO's own object-preview panel: dark
          overlay, centered image, filename header, close button, and
          prev/next navigation when a question has more than one image. */}
      {imagePreviewOpen && (
        <div className={styles['ev-imgview-overlay']} onClick={closeImagePreview}>
          <div
            className={styles['ev-imgview-panel']}
            onClick={(e) => e.stopPropagation()}
            role="dialog"
            aria-modal="true"
            aria-label="Image preview"
          >
            <div className={styles['ev-imgview-head']}>
              <span className={styles['ev-imgview-path']} title={imagePreviewPaths[imagePreviewIndex]}>
                <ImageIcon size={14} />
                {imagePreviewPaths[imagePreviewIndex]?.split('/').pop() || 'Image'}
              </span>
              {imagePreviewPaths.length > 1 && (
                <span className={styles['ev-imgview-count']}>
                  {imagePreviewIndex + 1} / {imagePreviewPaths.length}
                </span>
              )}
              <button type="button" className={styles['ev-imgview-close']} onClick={closeImagePreview} title="Close">
                <X size={16} />
              </button>
            </div>

            <div className={styles['ev-imgview-body']}>
              {imagePreviewPaths.length > 1 && (
                <button
                  type="button"
                  className={`${styles['ev-imgview-nav']} ${styles['ev-imgview-nav--prev']}`}
                  onClick={showPrevImage}
                  disabled={imagePreviewIndex === 0}
                  title="Previous image"
                >
                  <ChevronLeft size={18} />
                </button>
              )}

              {imagePreviewLoading && (
                <div className={styles['ev-imgview-status']}>
                  <Loader2 size={22} className={styles.ev__spin} />
                  <span>Loading image…</span>
                </div>
              )}

              {!imagePreviewLoading && imagePreviewError && (
                <div className={styles['ev-imgview-status']}>
                  <p className={styles.ev__error}>{imagePreviewError}</p>
                </div>
              )}

              {!imagePreviewLoading && !imagePreviewError && imagePreviewUrl && (
                <img
                  src={imagePreviewUrl}
                  alt={imagePreviewPaths[imagePreviewIndex] || 'Question image'}
                  className={styles['ev-imgview-img']}
                />
              )}

              {imagePreviewPaths.length > 1 && (
                <button
                  type="button"
                  className={`${styles['ev-imgview-nav']} ${styles['ev-imgview-nav--next']}`}
                  onClick={showNextImage}
                  disabled={imagePreviewIndex === imagePreviewPaths.length - 1}
                  title="Next image"
                >
                  <ChevronRight size={18} />
                </button>
              )}
            </div>
          </div>
        </div>
      )}

      {toast && (
        <div className={styles['ev-toast']}>
          <div className={styles['ev-toast__icon']}>
            <Check size={18} />
          </div>
          <div>
            <div className={styles['ev-toast__title']}>Run launched</div>
            <div className={styles['ev-toast__sub']}>You'll find it in your history once it completes.</div>
          </div>
        </div>
      )}
    </div>
  );
}






































//NewEvaluation.module.scss
@use '../../styles/_variables' as *;

// ===========================================================================
// SemcoEval — Run Console
// A precision "instrument panel" for assembling and launching an evaluation.
// Signature: a live Run Manifest (mono spec sheet) threaded by a signal rail.
// Header matches the History/Reports/Comparison/Sidebar design standard.
//
// All color tokens ($ink, $paper, $signal, $ok, $danger, $violet-ink,
// $ink-solid, etc.) come from the shared "ink" design system in
// ../../styles/_variables.scss (imported above) — this file no longer
// redeclares them locally. Neutrals resolve to theme CSS vars (see
// _theme.scss) for dark-mode support; $ink-solid/$ink-solid-hover are a
// FIXED near-black used only for "always dark" chips/buttons (option
// icons, the Continue button, the launch toast) — using themed $ink
// there would turn them near-white (and invisible) in dark mode. See the
// note above those two tokens in _theme.scss for why they're still CSS
// vars despite not actually varying by theme.
// ===========================================================================

$mono:    $font-mono;
$sans:    $font-body;
$display: $font-display;

$soft:  0 1px 2px rgba(20, 22, 27, 0.05);
$lift:  0 14px 30px -14px rgba(20, 22, 27, 0.22);
$ring:  0 0 0 3px rgba(43, 43, 245, 0.16);

// Base font-size every `em` font-size below is expressed relative to — same
// convention as Model Catalog / Sidebar. Bumping this (e.g. on wide
// screens, see the `@media (min-width: 1800px)` rules below) scales every
// descendant font-size proportionally from one place. This value has four
// independent application points since the component renders four separate
// DOM subtrees (.ev__header, .page → .ev, .ev-toast, .ev-preview-overlay)
// rather than one single wrapper — each sets `font-size: $ev-base-font;`
// itself so inheritance covers everything nested inside it.
// Accent tints for the figure cards in the list headers. Sky, violet and
// amber are the same pairs the Test Suite Library uses for its category
// pills (PILL_COLORS in Datasets.tsx); they are flat values, like there.
$stat-sky: #0369A1;
$stat-sky-wash: #E6F4FB;
$stat-violet: #6D28D9;
$stat-violet-wash: #F1EDFB;
$stat-amber: #C56A00;
$stat-amber-wash: #FDF3E3;

$ev-base-font: 0.8125rem;

%micro {
  font-family: $mono;
  font-size: 0.8462em; // 0.6875rem / 0.8125rem
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

// ===========================================================================
// Header — matches History / Reports / Comparison / Sidebar header pattern
// ===========================================================================
.ev__header {
  // master scale control for this subtree — see $ev-base-font above
  font-size: $ev-base-font;

  @media (min-width: 1800px) {
    font-size: 1rem;
  }

  flex-shrink: 0;
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 1rem;
  padding: 24px 32px 20px;
  border-bottom: 1px solid $line;
  background: $card;

  h1 {
    font-family: $display;
    font-size: 1.8462em; // 1.5rem / 0.8125rem
    font-weight: 800;
    letter-spacing: -0.02em;
    color: $ink;
    line-height: 1.2;
  }
}

.ev__header-eyebrow {
  @extend %micro;
  display: flex;
  align-items: center;
  gap: 8px;
  color: $signal;
  margin-bottom: 6px;

  &::before {
    content: '';
    width: 16px;
    height: 2px;
    border-radius: 2px;
    background: $signal;
  }
}

.ev__header-sub {
  margin-top: 4px;
  font-size: 1.0385em; color: $ink-2; } // 0.84375rem / 0.8125rem

.ev__header-meta {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 3px;
}

.ev__header-status {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 7px 13px;
  border-radius: 999px;
  border: 1px solid $line;
  background: $paper;
  font-family: $mono;
  font-size: 0.8846em; // 0.71875rem / 0.8125rem
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: $ink-2;
  white-space: nowrap;

  &::before {
    content: '';
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: $ink-3;
  }

  &[data-state='draft']::before { background: $signal; box-shadow: 0 0 0 3px $wash; }
  &[data-state='live'] { color: $signal; border-color: rgba($signal, 0.35); background: $wash; }
  &[data-state='live']::before { background: $signal; animation: ev-pulse 1.1s ease-in-out infinite; }
}

.ev__header-eta {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 0.9231em; // 0.75rem / 0.8125rem
  font-weight: 600;
  color: $ink-3;
  white-space: nowrap;
}

.page {
  // master scale control for this subtree — cascades down through .ev and
  // every nested &__ selector below, since none of them reset font-size
  // themselves (they're all expressed in em relative to whatever ancestor
  // font-size is in effect). See $ev-base-font above.
  font-size: $ev-base-font;

  @media (min-width: 1800px) {
    font-size: 1rem;
  }

  flex: 1;
  height: 100%;
  min-height: 0;
  padding: 22px 30px 26px;
  display: flex;
  flex-direction: column;
  background: $paper;
}

// ===========================================================================
// Root
// ===========================================================================
.ev {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  // the rail + working area sit inside the page padding as one bordered
  // block; the two panes stay flush against each other inside it
  border: 1px solid $line;
  background: $card;
  overflow: hidden;

  // ---- shell (manifest + stage) ------------------------------------------
  &__shell {
    flex: 1;
    min-height: 0;
    display: grid;
    grid-template-columns: 288px 1fr;
    gap: 16px;
  }

  // ========================================================================
  // SIGNATURE: Run Manifest
  // ========================================================================
  &__manifest {
    background: $card;
    border: 1px solid $line;
    border-radius: 16px;
    box-shadow: $soft;
    display: flex;
    flex-direction: column;
    min-height: 0;
    overflow: hidden;
  }

  &__manifest-head {
    flex-shrink: 0;
    padding: 18px 20px 16px;
    border-bottom: 1px solid $line-2;
  }

  &__manifest-eyebrow {
    @extend %micro;
    color: $ink-3;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  &__manifest-pct {
    color: $signal;
    font-size: 0.9231em; letter-spacing: 0.06em; } // 0.75rem / 0.8125rem

  &__manifest-title {
    margin-top: 8px;
    font-family: $display;
    font-size: 1.2308em; // 1rem / 0.8125rem
    font-weight: 800;
    letter-spacing: -0.015em;
    color: $ink;
    line-height: 1.15;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;

    &[data-empty='true'] { color: $ink-3; font-style: normal; }
  }

  &__meter {
    margin-top: 12px;
    height: 4px;
    border-radius: 999px;
    background: $line;
    overflow: hidden;
  }

  &__meter-fill {
    height: 100%;
    border-radius: 999px;
    background: linear-gradient(90deg, $signal, $signal-2);
    transition: width 0.4s cubic-bezier(0.32, 0.72, 0, 1);
  }

  // ---- the spec list (each row = a step, with its live value) -------------
  &__spec {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
    padding: 14px 12px 16px;
    display: flex;
    flex-direction: column;
    gap: 24px;
  }

  &__spec-row {
    position: relative;
    display: grid;
    grid-template-columns: 30px 1fr;
    align-items: start;
    gap: 12px;
    width: 100%;
    text-align: left;
    border: 0;
    background: transparent;
    padding: 12px 12px 12px 4px;
    border-radius: 12px;
    cursor: pointer;
    transition: background 0.15s ease;

    // Extends past this row's own bottom edge by exactly the flex `gap`
    // above (24px), so the line still reaches the next row's tick — the
    // larger the gap, the more this needs to stretch to stay unbroken.
    &::before {
      content: '';
      position: absolute;
      left: 18px;
      top: 38px;
      bottom: -24px;
      width: 2px;
      background: $line;
      transition: background 0.2s ease;
    }
    &:last-child::before { display: none; }

    &:disabled { cursor: default; }
    &:not(:disabled):hover { background: $paper; }
  }

  &__spec-tick {
    position: relative;
    z-index: 1;
    width: 28px;
    height: 28px;
    border-radius: 9px;
    display: grid;
    place-items: center;
    background: $card;
    border: 1.5px solid $line;
    color: $ink-3;
    font-family: $mono;
    font-size: 0.8462em; // 0.6875rem / 0.8125rem
    font-weight: 700;
    transition: all 0.18s ease;
  }

  &__spec-body {
    min-width: 0;
    padding-top: 1px;
    display: flex;
    flex-direction: column;
    gap: 2px;
  }

  &__spec-label {
    @extend %micro;
    font-size: 0.9231em; // 0.75rem / 0.8125rem
    color: $ink-3;
    transition: color 0.18s ease;
  }

  &__spec-value {
    font-size: 1.1538em; // 0.9375rem / 0.8125rem
    font-weight: 600;
    color: $ink;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;

    &[data-empty='true'] {
      color: $ink-3;
      font-weight: 500;
      font-family: $mono;
    }
  }

  &__spec-row--done {
    &::before { background: $signal; }
    .ev__spec-tick { background: $signal; border-color: $signal; color: #fff; }
    .ev__spec-label { color: $ink-3; }
  }

  &__spec-row--active {
    background: $wash;
    .ev__spec-tick {
      background: $card;
      border-color: $signal;
      color: $signal;
      box-shadow: 0 0 0 4px rgba($signal, 0.14);
    }
    .ev__spec-label { color: $signal; }
    &:not(:disabled):hover { background: $wash; }
  }

  &__spec-row--todo { opacity: 0.9; }

  // ========================================================================
  // Stage (the working area for the current step)
  // ========================================================================
  &__stage {
    background: $card;
    border: 1px solid $line;
    border-radius: 16px;
    box-shadow: $soft;
    display: flex;
    flex-direction: column;
    min-height: 0;
    overflow: hidden;
  }

  &__stage-head {
    flex-shrink: 0;
    padding: 22px 28px 18px;
    border-bottom: 1px solid $line-2;
  }

  &__crumb {
    display: flex;
    align-items: center;
    gap: 9px;
    @extend %micro;
    color: $ink-3;

    b { color: $signal; font-weight: 700; }

    span:first-child {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      color: $signal;
    }
  }

  &__crumb-sep {
    width: 3px;
    height: 3px;
    border-radius: 50%;
    background: $ink-3;
  }

  &__stage-title {
    margin-top: 12px;
    font-family: $display;
    font-size: 1.6923em; // 1.375rem / 0.8125rem
    font-weight: 800;
    letter-spacing: -0.025em;
    color: $ink;
    line-height: 1.1;
  }

  &__stage-sub {
    margin-top: 6px;
    font-size: 1.0385em; // 0.84375rem / 0.8125rem
    color: $ink-2;
    line-height: 1.5;
    max-width: 60ch;
  }

  &__stage-body {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
    padding: 22px 28px 26px;
    display: flex;
    flex-direction: column;
  }

  &__anim {
    animation: ev-rise 0.34s cubic-bezier(0.22, 0.72, 0.16, 1) both;
  }

  // ---- footer nav ---------------------------------------------------------
  &__footer {
    flex-shrink: 0;
    padding: 16px 28px;
    border-top: 1px solid $line-2;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }

  &__hint {
    font-size: 0.9231em; // 0.75rem / 0.8125rem
    color: $ink-3;
    display: flex;
    align-items: center;
    gap: 7px;
    min-width: 0;

    kbd {
      font-family: $mono;
      font-size: 0.8462em; // 0.6875rem / 0.8125rem
      color: $ink-2;
      background: $paper;
      border: 1px solid $line;
      border-bottom-width: 2px;
      border-radius: 5px;
      padding: 1px 6px;
    }
  }

  &__btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-family: $sans;
    font-size: 1.0385em; // 0.84375rem / 0.8125rem
    font-weight: 650;
    border-radius: 10px;
    padding: 10px 16px;
    cursor: pointer;
    border: 1px solid transparent;
    transition: background 0.16s ease, border-color 0.16s ease, color 0.16s ease, box-shadow 0.16s ease, transform 0.12s ease;

    &:disabled { cursor: not-allowed; opacity: 0.5; }

    &--ghost {
      background: transparent;
      border-color: $line;
      color: $ink-2;
      &:not(:disabled):hover { border-color: $ink-3; color: $ink; background: $paper; }
    }

    // fixed-dark chip — do NOT switch to $ink here, it would go near-white
    // (and invisible) in dark mode since $ink is theme-aware.
    &--primary {
      background: $ink-solid;
      color: #fff;
      box-shadow: $soft;
      &:not(:disabled):hover { background: $ink-solid-hover; transform: translateY(-1px); box-shadow: $lift; }
    }

    &--launch {
      background: $signal;
      color: #fff;
      box-shadow: 0 8px 20px -8px rgba($signal, 0.7);
      &:not(:disabled):hover { background: $signal-2; transform: translateY(-1px); }
    }
  }

  // ========================================================================
  // Shared field primitives
  // ========================================================================
  &__field {
    max-width: 620px;

    & + & { margin-top: 20px; }
  }

  &__label {
    display: flex;
    align-items: center;
    gap: 7px;
    @extend %micro;
    font-size: 0.8462em; // 0.6875rem / 0.8125rem
    color: $ink-2;
    margin-bottom: 9px;

    .opt {
      font-family: $sans;
      letter-spacing: 0;
      text-transform: none;
      font-weight: 500;
      font-size: 0.9231em; color: $ink-3; } // 0.75rem / 0.8125rem
  }

  &__input {
    width: 100%;
    border: 1.5px solid $line;
    border-radius: 11px;
    padding: 12px 14px;
    font-size: 1.1538em; // 0.9375rem / 0.8125rem
    font-weight: 500;
    font-family: $sans;
    color: $ink;
    background: $card;
    transition: border-color 0.15s ease, box-shadow 0.15s ease;

    &::placeholder { color: $ink-3; font-weight: 400; }
    &:focus { outline: none; border-color: $signal; box-shadow: $ring; }
    &:disabled { background: $paper; color: $ink-2; }
  }

  &__input-wrap {
    position: relative;
    svg {
      position: absolute;
      top: 50%;
      left: 15px;
      transform: translateY(-50%);
      color: $ink-3;
      pointer-events: none;
    }
    input { padding-left: 42px; }
  }

  // ---- big "name your run" input -----------------------------------------
  &__name-input {
    width: 100%;
    border: 0;
    border-bottom: 2px solid $line;
    border-radius: 0;
    padding: 8px 2px 12px;
    background: transparent;
    font-family: $display;
    font-size: 1.6923em; // 1.375rem / 0.8125rem
    font-weight: 800;
    letter-spacing: -0.03em;
    color: $ink;
    transition: border-color 0.16s ease;

    &::placeholder { color: $ink-3; font-weight: 700; }
    &:focus { outline: none; border-color: $signal; }
  }

  &__name-caption {
    margin-top: 10px;
    font-size: 0.9615em; // 0.78125rem / 0.8125rem
    color: $ink-3;
    display: flex;
    align-items: center;
    gap: 7px;
  }

  // ---- quick-start presets (mono chips) ----------------------------------
  &__quick {
    margin-top: 30px;
    max-width: 620px;
  }

  &__quick-head {
    @extend %micro;
    font-size: 0.7692em; // 0.625rem / 0.8125rem
    color: $ink-3;
    margin-bottom: 11px;
  }

  &__quick-row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }

  &__preset {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 8px 12px 8px 11px;
    border: 1px solid $line;
    border-radius: 999px;
    background: $card;
    cursor: pointer;
    font-family: $mono;
    font-size: 0.9231em; // 0.75rem / 0.8125rem
    font-weight: 600;
    color: $ink-2;
    transition: all 0.15s ease;

    svg { color: $ink-3; transition: color 0.15s ease; }

    &:hover {
      border-color: $ink;
      color: $ink;
      transform: translateY(-1px);
      svg { color: $signal; }
    }

    &--on {
      border-color: $signal;
      background: $wash;
      color: $signal;
      svg { color: $signal; }
    }
  }

  // ---- tips note ----------------------------------------------------------
  &__note {
    margin-top: 28px;
    max-width: 620px;
    display: flex;
    gap: 12px;
    padding: 14px 16px;
    border: 1px solid $line;
    border-left: 2.5px solid $signal;
    border-radius: 12px;
    background: $card;
  }

  &__note-icon {
    flex-shrink: 0;
    color: $signal;
    margin-top: 1px;
  }

  &__note-title {
    font-size: 1em; // 0.8125rem / 0.8125rem (base)
    font-weight: 700;
    color: $ink;
    margin-bottom: 6px;
  }

  &__note-list {
    display: flex;
    flex-direction: column;
    gap: 5px;
    font-size: 0.9615em; // 0.78125rem / 0.8125rem
    color: $ink-2;
    line-height: 1.5;

    li { display: flex; gap: 8px; }
    li::before {
      content: '—';
      color: $signal;
      flex-shrink: 0;
    }
  }

  // ========================================================================
  // Option rows (Type step) & framework
  // ========================================================================
  &__options {
    display: flex;
    gap: 10px;
  }

  &__option {
    position: relative;
    display: flex;
    align-items: center;
    gap: 15px;
    width: 100%;
    text-align: left;
    padding: 16px 52px 16px 16px;
    border: 1.5px solid $line;
    border-radius: 14px;
    background: $card;
    cursor: pointer;
    transition: border-color 0.18s ease, box-shadow 0.18s ease, transform 0.18s ease, background 0.18s ease;

    &:hover {
      border-color: $ink-3;
      box-shadow: $lift;
      transform: translateY(-2px);
    }

    &--on {
      border-color: $signal;
      background: $wash;
      &:hover { border-color: $signal; }
    }

    &--off {
      opacity: 0.55;
      cursor: not-allowed;
      &:hover { border-color: $line; box-shadow: none; transform: none; }
    }
  }

  // fixed-dark chip — icon glyph is always white-on-dark regardless of theme
  &__option-icon {
    flex-shrink: 0;
    width: 48px;
    height: 48px;
    border-radius: 13px;
    display: grid;
    place-items: center;
    background: $ink-solid;
    color: #fff;
    position: relative;
    overflow: hidden;

    &::after {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(140deg, transparent 45%, rgba(255,255,255,0.16) 140%);
    }
    svg { position: relative; z-index: 1; }
  }
  &__option-icon--agent { background: $violet-ink; }
  &__option-icon--rag   { background: $sky-ink; }

  &__option-main {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  &__option-name {
    display: flex;
    align-items: center;
    gap: 9px;
    font-family: $display;
    font-size: 1.3846em; // 1.125rem / 0.8125rem
    font-weight: 700;
    color: $ink;
  }

  &__badge {
    @extend %micro;
    font-size: 0.6923em; // 0.5625rem / 0.8125rem
    color: $ink-3;
    background: $paper;
    border: 1px solid $line;
    border-radius: 999px;
    padding: 2px 8px;
  }

  &__option-desc {
    font-size: 1.1538em; // 0.9375rem / 0.8125rem
    color: $ink-2;
    line-height: 1.5;
  }

  // selection marker (shared)
  &__mark {
    position: absolute;
    top: 50%;
    right: 16px;
    transform: translateY(-50%);
    width: 22px;
    height: 22px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    background: $signal;
    color: #fff;
    box-shadow: 0 2px 6px rgba($signal, 0.4);
  }

  &__section {
    margin-top: 26px;
    padding-top: 22px;
    border-top: 1px solid $line-2;
    max-width: 720px;
  }

  &__section-hint {
    font-size: 0.9615em; // 0.78125rem / 0.8125rem
    color: $ink-3;
    margin: 4px 0 14px;
  }

  &__fw-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 10px;
  }

  &__fw {
    position: relative;
    display: flex;
    align-items: center;
    gap: 12px;
    text-align: left;
    padding: 13px 42px 13px 13px;
    border: 1.5px solid $line;
    border-radius: 12px;
    background: $card;
    cursor: pointer;
    transition: border-color 0.16s ease, box-shadow 0.16s ease, transform 0.16s ease, background 0.16s ease;

    &:hover { border-color: $ink-3; transform: translateY(-2px); box-shadow: $lift; }
    &--on { border-color: $signal; background: $wash; }
  }

  &__fw-icon {
    flex-shrink: 0;
    width: 36px;
    height: 36px;
    border-radius: 10px;
    display: grid;
    place-items: center;
    background: $wash;
    color: $signal;
  }

  &__fw-name { font-family: $display; font-size: 1.1538em; font-weight: 700; color: $ink; } // 0.9375rem / 0.8125rem
  &__fw-desc { font-size: 1em; color: $ink-2; margin-top: 2px; line-height: 1.4; } // 0.8125rem / 0.8125rem (base)

  // ========================================================================
  // Per-step toolbar: search + refresh
  // Used on the Providers, Models, Test Suite (browse tab), and Metrics
  // steps. Search filters the already-fetched list client-side; refresh
  // re-dispatches that step's existing fetch thunk.
  // ========================================================================
  &__step-toolbar {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 14px;
  }

  &__toolbar-search {
    flex: 1;
    min-width: 0;
    max-width: 320px;
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px 12px;
    border: 1.5px solid $line;
    border-radius: 10px;
    background: $card;
    color: $ink-3;
    transition: border-color 0.15s ease, box-shadow 0.15s ease, color 0.15s ease;

    &:focus-within {
      border-color: $signal;
      box-shadow: $ring;
      color: $signal;
    }

    svg { flex-shrink: 0; }

    input {
      flex: 1;
      min-width: 0;
      border: 0;
      background: transparent;
      font-family: $sans;
      font-size: 1em; // 0.8125rem / 0.8125rem (base)
      font-weight: 500;
      color: $ink;
      outline: none;

      &::placeholder { color: $ink-3; font-weight: 400; }
    }
  }

  &__toolbar-refresh {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 34px;
    height: 34px;
    border: 1.5px solid $line;
    border-radius: 10px;
    background: $card;
    color: $ink-2;
    cursor: pointer;
    transition: border-color 0.15s ease, color 0.15s ease, background 0.15s ease;

    &:hover:not(:disabled) { border-color: $signal; color: $signal; background: $wash; }
    &:disabled { cursor: default; color: $signal; }
  }

  // ---- Test Suite: All / Custom / Deepeval filter (Change-1) -------------
  &__filter-row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 14px;
  }

  &__filter-chip {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    padding: 7px 8px 7px 13px;
    border: 1.5px solid $line;
    border-radius: 999px;
    background: $card;
    color: $ink-2;
    font-family: $sans;
    font-size: 0.9615em; // 0.78125rem / 0.8125rem
    font-weight: 650;
    cursor: pointer;
    transition: border-color 0.15s ease, color 0.15s ease, background 0.15s ease;

    &:hover { border-color: $ink-3; color: $ink; }

    &--on {
      border-color: $signal;
      background: $wash;
      color: $signal;
    }
  }

  &__filter-chip-count {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-width: 20px;
    height: 20px;
    padding: 0 6px;
    border-radius: 999px;
    background: $paper;
    color: $ink-3;
    font-family: $mono;
    font-size: 0.8077em; font-weight: 700; } // 0.65625rem / 0.8125rem
  &__filter-chip--on &__filter-chip-count {
    background: $signal;
    color: #fff;
  }

  // ========================================================================
  // Skeleton loaders (Change-3) — shown in place of a step's grid/chips
  // while its "refresh" request is in flight. Shapes loosely echo each
  // step's real card so the layout doesn't jump when data arrives.
  // ========================================================================
  &__skel-block {
    display: block;
    border-radius: 6px;
    background: linear-gradient(90deg, $line 25%, $line-2 37%, $line 63%);
    background-size: 400% 100%;
    animation: ev-shimmer 1.4s ease infinite;

    &--icon { width: 40px; height: 40px; border-radius: 11px; flex-shrink: 0; }
    &--icon-sm { width: 36px; height: 36px; border-radius: 10px; flex-shrink: 0; }
    &--line { height: 11px; border-radius: 5px; }
    &--pill { width: 72px; height: 16px; border-radius: 999px; margin-top: 2px; }
    &--tag { width: 54px; height: 18px; border-radius: 6px; }
    &--stat { width: 58px; height: 26px; border-radius: 7px; }
    &--chip { height: 34px; border-radius: 999px; }
  }

  &__skel-pcard {
    display: flex;
    align-items: flex-start;
    gap: 13px;
    padding: 15px 42px 15px 15px;
    border: 1.5px solid $line;
    border-radius: 14px;
    background: $card;
  }
  &__skel-lines {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  &__skel-mcard {
    display: flex;
    flex-direction: column;
    gap: 10px;
    padding: 15px 16px;
    border: 1.5px solid $line;
    border-radius: 14px;
    background: $card;
  }
  &__skel-caps { display: flex; gap: 6px; }
  &__skel-stats {
    display: flex;
    gap: 10px;
    padding-top: 10px;
    border-top: 1px solid $line-2;
  }

  &__skel-dcard {
    display: flex;
    flex-direction: column;
    gap: 12px;
    padding: 15px 16px;
    border: 1.5px solid $line;
    border-radius: 14px;
    background: $card;
  }
  &__skel-dcard-top {
    display: flex;
    align-items: center;
    gap: 11px;
  }

  // ========================================================================
  // Card grids (providers / models / datasets)
  // ========================================================================
  &__scroll {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
    margin: 0 -6px;
    padding: 4px 6px;
  }

  // ---- Models step (Step 3): search toolbar + Retries & timeout panel
  // stay fixed; only the card grid below them scrolls. -------------------
  &__models-panel {
    flex: 1;
    min-height: 0;
    display: flex;
    flex-direction: column;
  }

  &__models-scroll {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
    margin: 8px -6px 0;
    padding: 4px 6px;
  }

  // ---- RAG Models step: one column per model category, single-select
  // within each column (see toggleModelForCategory). --------------------
  &__rag-columns {
    display: flex;
    align-items: stretch;
    gap: 14px;
    height: 100%;
    min-height: 0;
    overflow-x: auto;
  }

  &__rag-col {
    // No fixed width — each column grows to share the available space
    // equally; min-width just keeps a column from getting crushed if
    // there are many categories (overflow-x on &__rag-columns takes over
    // once they can't all fit at that minimum).
    flex: 1 1 0;
    min-width: 240px;
    min-height: 0;
    display: flex;
    flex-direction: column;
    border: 1px solid $line;
    border-radius: 14px;
    background: $paper;
    overflow: hidden;
  }

  &__rag-col-head {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    padding: 12px 14px;
    border-bottom: 1px solid $line;
    background: $card;
  }

  // Per-category search box (Embedding/Reranker/LLM each get their own,
  // independent of the others and of the Model/Agent grid's shared
  // search).
  &__rag-col-search {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    gap: 7px;
    margin: 10px 12px 0;
    padding: 6px 10px;
    border: 1px solid $line;
    border-radius: 9px;
    background: $card;

    svg { flex-shrink: 0; color: $ink-3; }

    input {
      flex: 1;
      min-width: 0;
      border: 0;
      background: transparent;
      font-family: $sans;
      font-size: 0.8846em; // 0.71875rem / 0.8125rem
      color: $ink;

      &:focus { outline: none; }
      &::placeholder { color: $ink-3; }
    }
  }

  &__rag-col-title {
    min-width: 0;
    font-family: $display;
    font-size: 1.0em;
    font-weight: 800;
    letter-spacing: -0.01em;
    color: $ink;
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
  }

  &__rag-col-status {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    gap: 4px;
    padding: 3px 8px;
    border-radius: 999px;
    background: $wash;
    color: $ink-3;
    font-family: $sans;
    font-size: 0.7692em; // 0.625rem / 0.8125rem
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.03em;
  }
  &__rag-col-status--on { background: rgba($ok, 0.14); color: $ok; }

  // Own scrollbar per category — independent of the other columns and of
  // the page's own scroll, so a long list in one category never pushes
  // another category's cards out of view.
  &__rag-col-list {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 10px;
    padding: 12px;

    // Cards inside a RAG column stack in a single column instead of
    // wrapping into a multi-column grid like &__grid does.
    .ev__mcard { width: 100%; }
  }

  &__grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(258px, 1fr));
    gap: 12px;

    @media (min-width: 1800px) {
      grid-template-columns: repeat(auto-fill, minmax(310px, 1fr));
    }
  }

  &__grid--wide {
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  }

  // ---- provider card ------------------------------------------------------
  &__pcard {
    position: relative;
    display: flex;
    align-items: flex-start;
    gap: 13px;
    text-align: left;
    padding: 15px 42px 15px 15px;
    border: 1.5px solid $line;
    border-radius: 14px;
    background: $card;
    cursor: pointer;
    transition: border-color 0.16s ease, box-shadow 0.16s ease, transform 0.16s ease, background 0.16s ease;

    &:hover { border-color: $ink-3; box-shadow: $lift; transform: translateY(-2px); }
    &--on { border-color: $signal; background: $wash; &:hover { border-color: $signal; } }
  }

  &__pcard-icon {
    flex-shrink: 0;
    width: 40px;
    height: 40px;
    border-radius: 11px;
    display: grid;
    place-items: center;
    background: $paper;
    border: 1px solid $line;
    color: $ink;
    font-family: $display;
    font-weight: 800;
    font-size: 1.2308em; transition: all 0.16s ease; } // 1rem / 0.8125rem
  &__pcard--on &__pcard-icon { background: $signal; border-color: $signal; color: #fff; }

  &__pcard-body { min-width: 0; display: flex; flex-direction: column; gap: 3px; }
  &__pcard-name { font-family: $display; font-size: 1.3846em; font-weight: 700; color: $ink; } // 1.125rem / 0.8125rem
  &__pcard-meta { font-size: 1.1538em; color: $ink-3; } // 0.9375rem / 0.8125rem

  &__pill {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    margin-top: 4px;
    width: fit-content;
    font-family: $mono;
    font-size: 0.7692em; // 0.625rem / 0.8125rem
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: $ok;
    background: $ok-wash;
    border-radius: 999px;
    padding: 3px 8px 3px 6px;

    &::before { content: ''; width: 5px; height: 5px; border-radius: 50%; background: $ok; }
  }

  // ---- model card ---------------------------------------------------------
  &__mcard {
    position: relative;
    display: flex;
    flex-direction: column;
    gap: 10px;
    text-align: left;
    padding: 15px 16px;
    border: 1.5px solid $line;
    border-radius: 14px;
    background: $card;
    cursor: pointer;
    transition: border-color 0.16s ease, box-shadow 0.16s ease, transform 0.16s ease, background 0.16s ease;

    &:hover { border-color: $ink-3; box-shadow: $lift; transform: translateY(-2px); }
    &--on { border-color: $signal; background: $wash; &:hover { border-color: $signal; } }
  }

  // locked = provider chosen but health not yet confirmed successful;
  // dims the interaction affordance so it doesn't read as clickable-to-select.
  &__mcard--locked {
    cursor: default;
    &:hover { border-color: $line; box-shadow: none; transform: none; }
  }

  // checking = a health check (auto or manual) is currently in flight for
  // this card — a soft pulsing border + sheen so it reads as "in progress"
  // at a glance, on top of the "Checking…" badge text.
  &__mcard--checking {
    position: relative;
    overflow: hidden;
    border-color: rgba($signal, 0.35);
    animation: ev-mcard-pulse 1.6s ease-in-out infinite;

    &::after {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(100deg, transparent 30%, rgba($signal, 0.08) 50%, transparent 70%);
      background-size: 200% 100%;
      animation: ev-mcard-sheen 1.6s ease-in-out infinite;
      pointer-events: none;
    }
  }

  &__mcard-top {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 10px;
  }

  &__mcard-name { font-family: $display; font-size: 1.1154em; font-weight: 700; color: $ink; line-height: 1.25; } // 0.90625rem / 0.8125rem
  &__mcard-provider { font-size: 0.8846em; color: $ink-3; } // 0.71875rem / 0.8125rem

  // ---- provider row + manual health check (Step 3) -------------------------
  &__mcard-provider-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    margin-top: 2px;
  }

  &__mcard-hint {
    margin-top: 10px;
    padding-top: 10px;
    border-top: 1px dashed $line-2;
    font-size: 0.8846em; // 0.71875rem / 0.8125rem
    color: $ink-3;
    line-height: 1.4;
  }

  &__health-badge {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    gap: 4px;
    padding: 3px 8px;
    border-radius: 999px;
    border: 1px solid transparent;
    font-family: $mono;
    font-size: 0.7692em; // 0.625rem / 0.8125rem
    font-weight: 700;
    letter-spacing: 0.02em;
    white-space: nowrap;

    &--success {
      color: $ok;
      background: $ok-wash;
    }

    &--failed {
      color: $danger;
      background: $danger-wash;
      cursor: pointer;
      border: 0;
      &:hover { background: rgba($danger, 0.16); }
    }

    &--loading {
      color: $ink-3;
      background: $paper;
    }
  }

  &__health-check-btn {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    gap: 4px;
    padding: 3px 9px;
    border-radius: 999px;
    border: 1px solid $signal;
    background: $card;
    color: $signal;
    font-family: $mono;
    font-size: 0.7692em; // 0.625rem / 0.8125rem
    font-weight: 700;
    letter-spacing: 0.02em;
    white-space: nowrap;
    cursor: pointer;
    transition: background 0.15s ease, color 0.15s ease;

    &:hover { background: $wash; }
  }

  &__mcard-mark {
    flex-shrink: 0;
    width: 20px;
    height: 20px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    background: $signal;
    color: #fff;
  }

  &__caps { display: flex; flex-wrap: wrap; gap: 5px; }
  &__cap {
    font-family: $mono;
    font-size: 0.7692em; // 0.625rem / 0.8125rem
    font-weight: 600;
    letter-spacing: 0.02em;
    color: $ink-2;
    background: $paper;
    border: 1px solid $line;
    border-radius: 6px;
    padding: 2px 7px;
  }

  &__mcard-stats {
    display: flex;
    flex-wrap: wrap;
    gap: 14px;
    padding-top: 10px;
    border-top: 1px solid $line-2;
  }

  &__stat { display: flex; flex-direction: column; gap: 1px; }
  &__stat-k { @extend %micro; font-size: 0.6923em; color: $ink-3; } // 0.5625rem / 0.8125rem
  &__stat-v { font-family: $mono; font-size: 0.9615em; font-weight: 700; color: $ink; letter-spacing: -0.01em; } // 0.78125rem / 0.8125rem

  // Per-model retry/timeout — shown on a model card once it's selected.
  // Wrapped so clicks on the inputs (stopPropagation'd in the component)
  // don't also toggle the card's selection.
  &__mcard-retry {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-top: 10px;
    padding-top: 10px;
    border-top: 1px solid $line-2;
    cursor: default;
  }
  &__mcard-retry-fields {
    display: flex;
    gap: 10px;
  }
  &__mcard-retry-hint {
    display: flex;
    align-items: flex-start;
    gap: 5px;
    font-size: 0.7692em; // 0.625rem / 0.8125rem
    color: $ink-3;
    line-height: 1.3;

    svg { flex-shrink: 0; margin-top: 2px; }
  }
  &__mcard-retry-field {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 4px;

    label {
      @extend %micro;
      font-size: 0.6923em; // 0.5625rem / 0.8125rem
      color: $ink-3;
    }

    input {
      width: 100%;
      border: 1.5px solid $line;
      border-radius: 8px;
      padding: 5px 8px;
      font-family: $mono;
      font-size: 0.8846em; // 0.71875rem / 0.8125rem
      font-weight: 700;
      color: $ink;
      background: $card;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;

      &:focus { outline: none; border-color: $signal; box-shadow: $ring; }
    }
  }

  // ---- Retry/timeout mode: "Apply to all" vs "Individually" (Models step) -
  &__retry-mode {
    margin-top: 14px;
    margin-bottom: 4px;
    padding: 12px 14px;
    border: 1px solid $line;
    border-radius: 12px;
    background: $paper;
  }

  &__retry-mode-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px;
  }

  &__retry-mode-all {
    display: flex;
    align-items: flex-end;
    flex-wrap: wrap;
    gap: 12px;
    margin-top: 12px;

    .ev__mcard-retry-field { flex: 0 0 130px; }
  }

  &__retry-mode-note {
    display: flex;
    align-items: flex-start;
    gap: 5px;
    flex: 1 1 100%;
    margin-top: 10px;
    font-size: 0.8846em; // 0.71875rem / 0.8125rem
    color: $ink-3;
    line-height: 1.4;

    svg { flex-shrink: 0; margin-top: 2px; }
  }

  // ---- Retest on Wrong body (card wrapper is &__msec; header lives there
  // too, with the Yes/No radio row as a head-action). The two controls
  // (Rounds / Verify Metric) each get their own bordered, tinted panel so
  // they read as clearly separate settings rather than two fields
  // floating in the same open space. -------------------------------------
  &__retest-fields {
    display: flex;
    flex-wrap: wrap;
    align-items: stretch;
    gap: 16px;
  }

  &__retest-panel {
    flex: 0 0 200px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    padding: 14px 16px;
    border: 1px solid $line;
    border-radius: 12px;
    background: $card;
    // Thin colored top edge distinguishes the two panels from each other
    // at a glance (rounds vs. verify metric), on top of the shared card
    // border/background separation.
    border-top: 3px solid $signal;

    input[type='number'] {
      width: 100%;
      border: 1.5px solid $line;
      border-radius: 8px;
      padding: 7px 10px;
      font-family: $mono;
      font-size: 1.0385em; // 0.84375rem / 0.8125rem
      font-weight: 700;
      color: $ink;
      background: $paper;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;

      &:focus { outline: none; border-color: $signal; box-shadow: $ring; }
    }
  }

  &__retest-panel--verify {
    flex: 1 1 280px;
  }

  &__retest-panel-label {
    display: flex;
    align-items: center;
    gap: 6px;
    @extend %micro;
    font-size: 0.8462em; // 0.6875rem / 0.8125rem
    color: $ink-2;

    svg { flex-shrink: 0; color: $signal; }
  }

  &__retest-panel-hint {
    font-size: 0.8462em; // 0.6875rem / 0.8125rem
    color: $ink-3;
    line-height: 1.4;
  }

  // ========================================================================
  // Test-suite step: tabs, dataset grid, subgroup rail, upload
  // ========================================================================
  &__tabs {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    padding: 4px;
    border: 1px solid $line;
    border-radius: 12px;
    background: $paper;
    margin-bottom: 18px;
  }

  &__tab {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 8px 16px;
    border: 0;
    border-radius: 9px;
    background: transparent;
    color: $ink-2;
    font-family: $sans;
    font-size: 1em; // 0.8125rem / 0.8125rem (base)
    font-weight: 650;
    cursor: pointer;
    transition: all 0.16s ease;

    &:hover { color: $ink; }
    &--on { background: $card; color: $signal; box-shadow: $soft; }
  }

  &__suite {
    flex: 1;
    min-height: 0;
    display: grid;
    grid-template-columns: minmax(0, 1fr) 390px;
    grid-template-rows: minmax(0, 1fr);
    gap: 20px;
  }

  // "N suites selected" counter, pushed to the right of the use-case chips.
  &__suite-selected {
    margin-left: auto;
    align-self: center;
    font-family: $mono;
    font-size: 0.9615em;
    color: $ink-2;
    b { color: $signal; font-weight: 700; }
  }

  // Harness suite card: description + "Scored by" line under the tags.
  &__dcard-desc {
    padding-top: 10px;
    border-top: 1px solid $line-2;
    font-size: 0.9231em;
    color: $ink-2;
    line-height: 1.45;

    p + p { margin-top: 5px; }
    p span {
      @extend %micro;
      font-size: 0.7692em;
      color: $ink-3;
      margin-right: 6px;
    }
  }

  &__suite-scroll {
    min-width: 0;
    min-height: 0;
    overflow-y: auto;
    margin: 0 -6px;
    padding: 2px 6px 6px;
  }

  &__dgrid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 12px;

    @media (min-width: 1800px) {
      grid-template-columns: repeat(auto-fill, minmax(310px, 1fr));
    }
  }

  &__dcard {
    position: relative;
    display: flex;
    flex-direction: column;
    gap: 11px;
    text-align: left;
    padding: 15px 16px;
    border: 1.5px solid $line;
    border-radius: 14px;
    background: $card;
    cursor: pointer;
    transition: border-color 0.16s ease, box-shadow 0.16s ease, transform 0.16s ease, background 0.16s ease;

    &:hover { border-color: $ink-3; box-shadow: $lift; transform: translateY(-2px); }
    &--on { border-color: $signal; background: $wash; &:hover { border-color: $signal; } }

    // A dataset with 0 questions can still be picked (so the info icon
    // and warning banner are reachable), but reads visibly muted/flagged
    // so it doesn't look identical to a usable suite at a glance.
    &--empty {
      border-color: rgba($danger, 0.3);

      &:hover { border-color: rgba($danger, 0.5); }
    }
  }

  &__dcard-top { display: flex; align-items: center; justify-content: space-between; gap: 10px; }
  &__dcard-id { display: flex; align-items: center; gap: 11px; min-width: 0; }

  &__dcard-icon {
    flex-shrink: 0;
    width: 36px;
    height: 36px;
    border-radius: 10px;
    display: grid;
    place-items: center;
    background: $paper;
    border: 1px solid $line;
    color: $ink;
    transition: all 0.16s ease;
  }
  &__dcard--on &__dcard-icon { background: $signal; border-color: $signal; color: #fff; }

  &__dcard-name { font-family: $display; font-size: 1.0769em; font-weight: 700; color: $ink; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; } // 0.875rem / 0.8125rem

  &__dcard-warn-icon {
    flex-shrink: 0;
    display: inline-flex;
    color: $danger;
  }

  &__dcard-tags { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; }

  &__tag {
    font-family: $mono;
    font-size: 0.7692em; // 0.625rem / 0.8125rem
    font-weight: 600;
    letter-spacing: 0.02em;
    color: $ink-2;
    background: $paper;
    border: 1px solid $line;
    border-radius: 6px;
    padding: 2px 7px;
  }
  &__tag--custom { color: $signal; background: $wash; border-color: rgba($signal, 0.25); }
  &__tag--deepeval { color: $ok; background: $ok-wash; border-color: rgba($ok, 0.25); }
  &__tag--count { border: 0; background: transparent; color: $ink-3; padding-left: 0; }
  &__tag--count-empty { color: $danger; font-weight: 700; }

  // Full-width banner shown below the grid+subgroup-rail layout whenever
  // the currently selected dataset has 0 questions — explains why
  // Continue is disabled without the user having to guess.
  &__dataset-empty-warning {
    display: flex;
    align-items: flex-start;
    gap: 9px;
    margin-top: 14px;
    padding: 11px 14px;
    border: 1px solid rgba($danger, 0.3);
    border-radius: 12px;
    background: $danger-wash;
    color: $danger;
    font-size: 0.9231em; // 0.75rem / 0.8125rem
    line-height: 1.5;

    svg { flex-shrink: 0; margin-top: 2px; }
    strong { font-weight: 700; }
  }

  // ---- dcard header actions: preview button + selection mark (Change-2) --
  &__dcard-actions {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  &__dcard-preview-btn {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    gap: 5px;
    padding: 5px 10px;
    border: 1px solid $line;
    border-radius: 999px;
    background: $paper;
    color: $ink-2;
    font-family: $sans;
    font-size: 0.8846em; // 0.71875rem / 0.8125rem
    font-weight: 650;
    cursor: pointer;
    transition: border-color 0.15s ease, color 0.15s ease, background 0.15s ease;

    &:hover { border-color: $signal; color: $signal; background: $wash; }
  }

  // ---- subgroup rail ------------------------------------------------------
  &__rail {
    flex-shrink: 0;
    display: flex;
    flex-direction: column;
    border: 1px solid $line;
    border-radius: 14px;
    background: $paper;
    min-height: 0;
    overflow: hidden;
  }

  &__rail-head { flex-shrink: 0; padding: 15px 16px 13px; border-bottom: 1px solid $line; }
  &__rail-head-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
  }
  &__rail-title {
    display: flex;
    align-items: center;
    gap: 7px;
    font-family: $display;
    font-size: 1em; // 0.8125rem / 0.8125rem (base)
    font-weight: 800;
    letter-spacing: -0.01em;
    color: $ink;
    svg { color: $signal; }
  }
  &__rail-actions {
    flex-shrink: 0;
    display: flex;
    gap: 10px;
  }
  &__rail-sub { margin-top: 4px; font-size: 0.8846em; color: $ink-3; line-height: 1.45; } // 0.71875rem / 0.8125rem

  &__rail-scroll {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
    padding: 10px;
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  &__rail-empty {
    margin: 10px;
    padding: 18px 12px;
    text-align: center;
    border: 1px dashed $line;
    border-radius: 10px;
    font-size: 0.9231em; color: $ink-3; } // 0.75rem / 0.8125rem

  &__check-row {
    display: flex;
    align-items: center;
    gap: 10px;
    width: 100%;
    text-align: left;
    padding: 9px 11px;
    border: 1px solid $line;
    border-radius: 10px;
    background: $card;
    cursor: pointer;
    transition: border-color 0.15s ease, background 0.15s ease;

    &:hover { border-color: $ink-3; }
    &--on { border-color: $signal; background: $wash; }
  }

  &__check {
    flex-shrink: 0;
    width: 17px;
    height: 17px;
    border-radius: 5px;
    border: 1.5px solid $ink-3;
    background: $card;
    display: grid;
    place-items: center;
    color: transparent;
    transition: all 0.14s ease;

    &--on { background: $signal; border-color: $signal; color: #fff; }
  }

  &__check-label {
    font-size: 1em; // 0.8125rem / 0.8125rem (base)
    font-weight: 600;
    color: $ink;

    // Extra boost beyond the automatic base-font scale-up (see
    // $ev-base-font), since at this width the subgroup cards still read
    // smaller than the surrounding provider/model/dataset cards otherwise.
    @media (min-width: 1800px) {
      font-size: 1.1538em; // 0.9375rem / 0.8125rem
    }
  }

  // ---- upload panel -------------------------------------------------------
  &__upload {
    border: 1.5px solid $line;
    border-radius: 14px;
    background: $paper;
    padding: 20px;
    max-width: 560px;
  }

  &__drop {
    display: flex;
    align-items: center;
    gap: 11px;
    width: 100%;
    border: 1.5px dashed $ink-3;
    border-radius: 12px;
    padding: 16px;
    background: $card;
    color: $ink-3;
    font-size: 1.0385em; // 0.84375rem / 0.8125rem
    font-weight: 500;
    cursor: pointer;
    transition: border-color 0.15s ease, color 0.15s ease, background 0.15s ease;

    &:hover { border-color: $signal; color: $signal; background: $wash; }

    svg { flex-shrink: 0; }
  }
  &__drop-file { color: $ink; font-weight: 600; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  &__drop--has { border-style: solid; border-color: $signal; color: $ink; }

  &__upload-actions {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    margin-top: 20px;
  }

  // ========================================================================
  // Metrics step: chips + judge rail
  // ========================================================================
  &__metrics {
    flex: 1;
    min-height: 0;
    display: grid;
    grid-template-columns: 1fr 300px;
    // Without an explicit row height, the implicit single row sizes to
    // its tallest column's content (auto/max-content) instead of being
    // constrained to the space actually available — which is what was
    // letting &__metrics-main's content grow past the bottom of the
    // stage with no scrollbar appearing anywhere. minmax(0, 1fr) forces
    // the row to the container's real height so &__metrics-main's own
    // overflow-y: auto (below) can actually kick in.
    grid-template-rows: minmax(0, 1fr);
    gap: 16px;
  }

  &__metrics-main {
    min-width: 0;
    min-height: 0;
    display: flex;
    flex-direction: column;
    gap: 16px;
    // Independent scrollbar for the cards column — without this, overflow
    // bubbles up to &__stage-body and scrolls the whole step (cards +
    // Judge Model rail) as one unit. With it, only this column scrolls;
    // &__judge keeps its own separate internal scroll region
    // (&__judge-scroll) and its head/footer stay pinned in place.
    overflow-y: auto;
    padding-right: 4px;
    margin-right: -4px;
  }

  // ---- Metrics step: one card per section -----------------------------
  // Same visual language as &__judge (border/radius/paper background,
  // header+body split) so the whole step reads as a consistent stack of
  // cards instead of one long undifferentiated column.
  &__msec {
    border: 1px solid $line;
    border-radius: 14px;
    background: $paper;
  }

  &__msec-head {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 12px;
    padding: 14px 16px 12px;
    border-bottom: 1px solid $line;
  }

  &__msec-head-text { min-width: 0; }

  &__msec-title {
    display: flex;
    align-items: center;
    gap: 7px;
    font-family: $display;
    font-size: 1.0769em; // 0.875rem / 0.8125rem
    font-weight: 800;
    letter-spacing: -0.01em;
    color: $ink;

    svg { flex-shrink: 0; color: $signal; }
  }

  &__msec-sub { margin-top: 3px; font-size: 0.9231em; color: $ink-3; line-height: 1.4; } // 0.75rem / 0.8125rem

  &__msec-head-action { flex-shrink: 0; }

  &__msec-body { padding: 16px; }

  // ---- Run Samples + Instruction side-by-side (top of Metrics step) -------
  &__samples-instruction-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: start;
    gap: 16px;
  }

  // Run Samples card body wraps the standalone runSamplesControl field
  // directly — .ev__field--samples below sets its width; no wrapper class
  // needed now that it isn't laid out side-by-side with a note anymore.
  &__field--samples { max-width: 260px; }
  // Top K (RAG-only, Test Suite step) — a simple number field, doesn't
  // need the wide layout the samples control does.
  // Top K (RAG-only, Test Suite step) — the field row is wide enough for
  // the label's long hint text to stay on one line; the actual number
  // input is kept narrow separately via &__input--topk below.
  &__field--topk {
    max-width: 480px;
    margin-bottom: 20px;

    .opt {
      white-space: nowrap;
      font-size: 0.85em;
    }
  }
  &__input--topk { max-width: 140px; }

  // Shown above the metrics chips when the catalog has entries but nothing
  // is selected yet — mirrors .ev__judge-required's styling/tone.
  &__metrics-required {
    margin-bottom: 12px;
    padding: 9px 11px;
    border: 1px dashed rgba($danger, 0.35);
    border-radius: 10px;
    background: $danger-wash;
    color: $danger;
    font-size: 0.9231em; // 0.75rem / 0.8125rem
    line-height: 1.4;
  }

  // ---- Run samples: Custom / Full radio row -------------------------------
  &__radio-row {
    display: inline-flex;
    align-items: center;
    gap: 16px;
  }

  &__radio-opt {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    border: 0;
    background: transparent;
    padding: 0;
    cursor: pointer;
    font-family: $sans;
    font-size: 1em; // 0.8125rem / 0.8125rem (base)
    font-weight: 600;
    color: $ink-2;
    transition: color 0.15s ease;

    &:hover { color: $ink; }
    &--on { color: $ink; }
  }

  &__radio-full-note {
    margin-top: 10px;
    font-size: 0.9231em; // 0.75rem / 0.8125rem
    color: $ink-3;
    line-height: 1.4;
  }

  &__metrics-count {
    font-family: $mono;
    font-size: 0.9615em; // 0.78125rem / 0.8125rem
    color: $ink-2;
    b { color: $signal; font-weight: 700; }
  }

  &__metrics-actions { display: flex; gap: 14px; }

  &__link {
    font-family: $sans;
    font-size: 0.9615em; // 0.78125rem / 0.8125rem
    font-weight: 600;
    color: $signal;
    background: none;
    border: 0;
    padding: 0;
    cursor: pointer;
    &:hover { text-decoration: underline; }
  }

  &__chips {
    flex: 1;
    margin: 0 -6px;
    padding: 4px 6px;
    align-content: flex-start;
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }

  &__chip {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 9px 14px;
    border: 1.5px solid $line;
    border-radius: 999px;
    background: $card;
    color: $ink-2;
    font-size: 0.95em;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.15s ease;
    height: fit-content;

    &:hover { border-color: $ink-3; color: $ink; }

    &--on {
      border-color: $signal;
      background: $signal;
      color: #fff;
    }

    // Custom metrics (from GET /metrics's `custom` array) get a dashed
    // border at rest so they read as a distinct category from the plain
    // built-in metric chips above, even before the section header makes
    // that explicit.
    &--custom {
      border-style: dashed;

      &.ev__chip--on { border-style: solid; }
    }
  }

  &__chip-tick {
    display: grid;
    place-items: center;
    width: 14px;
    height: 14px;
  }

  // Small gavel glyph on a custom metric chip that needs a judge model to
  // grade it — purely informational, doesn't affect the always-shown/
  // mandatory Judge Model rail itself.
  &__chip-judge-icon {
    flex-shrink: 0;
    opacity: 0.6;
  }
  &__chip--on &__chip-judge-icon { opacity: 0.85; }

  // ---- instruction (Metrics-step card; see &__msec for the header/body
  // wrapper) — generate button sits in the card head as a head-action,
  // textarea in the card body. ------------------------------------------
  &__instruction-generate-btn {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 6px 12px;
    border: 1px solid $signal;
    border-radius: 999px;
    background: $card;
    color: $signal;
    font-family: $sans;
    font-size: 0.8462em; // 0.6875rem / 0.8125rem
    font-weight: 650;
    cursor: pointer;
    transition: background 0.15s ease, color 0.15s ease;

    &:hover:not(:disabled) { background: $wash; }
    &:disabled { cursor: not-allowed; opacity: 0.5; }
  }

  &__instruction-textarea {
    width: 100%;
    min-height: 110px;
    border: 1.5px solid $line;
    border-radius: 11px;
    padding: 11px 13px;
    font-family: $sans;
    font-size: 0.9231em; // 0.75rem / 0.8125rem
    font-weight: 500;
    line-height: 1.55;
    color: $ink;
    background: $card;
    resize: vertical;
    transition: border-color 0.15s ease, box-shadow 0.15s ease;

    &::placeholder { color: $ink-3; font-weight: 400; }
    &:focus { outline: none; border-color: $signal; box-shadow: $ring; }
  }

  // ---- judge rail ---------------------------------------------------------
  &__judge {
    flex-shrink: 0;
    display: flex;
    flex-direction: column;
    border: 1px solid $line;
    border-radius: 14px;
    background: $paper;
    min-height: 0;
    overflow: hidden;
  }

  &__judge-head { flex-shrink: 0; padding: 15px 16px 13px; border-bottom: 1px solid $line; }

  &__judge-head-row {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
  }

  &__judge-title {
    display: flex;
    align-items: center;
    gap: 7px;
    font-family: $display;
    font-size: 1.0769em; // 0.875rem / 0.8125rem
    font-weight: 800;
    letter-spacing: -0.01em;
    color: $ink;
    svg { color: $signal; }
  }
  &__judge-sub { margin-top: 4px; font-size: 0.9615em; color: $ink-3; line-height: 1.45; } // 0.78125rem / 0.8125rem

  // Small toggle button + popover replacing the old always-open info card
  // — same explanatory copy, but collapsed by default so it doesn't eat
  // into the rail's limited vertical space.
  &__judge-info-btn {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 24px;
    height: 24px;
    border: 1px solid $line;
    border-radius: 999px;
    background: $paper;
    color: $ink-3;
    cursor: pointer;
    transition: border-color 0.15s ease, color 0.15s ease, background 0.15s ease;

    &:hover { border-color: $signal; color: $signal; }
  }
  &__judge-info-btn--on { border-color: $signal; color: $signal; background: $wash; }

  &__judge-info-popover {
    position: absolute;
    top: calc(100% + 8px);
    right: 0;
    z-index: 5;
    width: 240px;
    padding: 10px 11px;
    border: 1px solid rgba($signal, 0.2);
    border-radius: 10px;
    background: $wash;
    color: $ink-2;
    font-size: 0.9231em; // 0.75rem / 0.8125rem
    line-height: 1.45;
    box-shadow: 0 12px 28px -12px rgba(0, 0, 0, 0.25);
    animation: ev-fade-in 0.15s ease both;
  }

  &__judge-search {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    gap: 8px;
    margin: 12px 12px 0;
    padding: 8px 11px;
    border: 1px solid $line;
    border-radius: 10px;
    background: $card;

    svg { flex-shrink: 0; color: $ink-3; }

    input {
      flex: 1;
      min-width: 0;
      border: 0;
      background: transparent;
      font-family: $sans;
      font-size: 0.9231em; // 0.75rem / 0.8125rem
      color: $ink;

      &:focus { outline: none; }
      &::placeholder { color: $ink-3; }
    }
  }

  // Shown at the bottom of the judge rail whenever no judge model has been
  // picked yet — mandatory for every evaluation type now, not gated on
  // LLM_Judge or the agent framework anymore.
  &__judge-required {
    flex-shrink: 0;
    margin: 0 10px 10px;
    padding: 9px 11px;
    border: 1px dashed rgba($danger, 0.35);
    border-radius: 10px;
    background: $danger-wash;
    color: $danger;
    font-size: 0.8846em; line-height: 1.4; } // 0.71875rem / 0.8125rem

  &__judge-scroll {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
    padding: 10px;
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  &__judge-empty {
    margin: 10px;
    padding: 18px 12px;
    text-align: center;
    border: 1px dashed $line;
    border-radius: 10px;
    font-size: 0.9231em; color: $ink-3; } // 0.75rem / 0.8125rem

  &__judge-row {
    display: flex;
    align-items: center;
    gap: 10px;
    width: 100%;
    text-align: left;
    padding: 10px 11px;
    border: 1px solid $line;
    border-radius: 10px;
    background: $card;
    cursor: pointer;
    transition: border-color 0.15s ease, background 0.15s ease;

    &:hover { border-color: $ink-3; }
    &--on { border-color: $signal; background: $wash; }
  }

  &__radio {
    flex-shrink: 0;
    width: 15px;
    height: 15px;
    border-radius: 50%;
    border: 1.5px solid $ink-3;
    background: $card;
    transition: border-width 0.14s ease, border-color 0.14s ease;
    &--on { border-color: $signal; border-width: 5px; }
  }

  &__judge-name {
    font-size: 1.0769em; // 0.875rem / 0.8125rem
    font-weight: 600;
    color: $ink;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;

    // Same extra wide-screen boost as the subgroup cards (.ev__check-label)
    // above — otherwise the judge model list reads smaller than the rest
    // of the metrics step at this width.
    @media (min-width: 1800px) {
      font-size: 1.2308em; // 1rem / 0.8125rem
    }
  }
  &__judge-meta {
    font-size: 0.9231em; // 0.75rem / 0.8125rem
    color: $ink-3;

    @media (min-width: 1800px) {
      font-size: 1.0769em; // 0.875rem / 0.8125rem
    }
  }

  // Input/output price per 1M tokens — same data + formatting (formatPrice)
  // as the Models step's card stats, just laid out as a single line on the
  // right of the row instead of a labeled stat block.
  &__judge-price {
    flex-shrink: 0;
    font-family: $mono;
    font-size: 0.9231em; // 0.75rem / 0.8125rem
    font-weight: 700;
    color: $ink-2;

    @media (min-width: 1800px) {
      font-size: 1.0385em; // 0.84375rem / 0.8125rem
    }
  }

  // ========================================================================
  // Review step
  // ========================================================================
  &__summary {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
  }

  &__summary-cell {
    padding: 16px;
    border: 1px solid $line;
    border-radius: 14px;
    background: $paper;
  }

  &__summary-k {
    display: flex;
    align-items: center;
    gap: 6px;
    @extend %micro;
    font-size: 0.6923em; // 0.5625rem / 0.8125rem
    color: $ink-3;
    margin-bottom: 8px;
    svg { color: $signal; }
  }

  &__summary-v { font-family: $mono; font-size: 1.8462em; font-weight: 700; color: $ink; letter-spacing: -0.02em; line-height: 1; } // 1.5rem / 0.8125rem
  &__summary-v--muted { color: $ink-3; }

  &__block { margin-top: 26px; }

  &__block-title {
    display: flex;
    align-items: center;
    gap: 7px;
    @extend %micro;
    font-size: 0.7692em; // 0.625rem / 0.8125rem
    color: $ink-2;
    margin-bottom: 12px;
    svg { color: $signal; }
    b { color: $ink-3; font-weight: 700; }
  }

  &__rows {
    border: 1px solid $line;
    border-radius: 12px;
    overflow: hidden;
  }

  &__row {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 16px;
    padding: 12px 15px;
    border-bottom: 1px solid $line-2;
    font-size: 1.0385em; &:last-child { border-bottom: 0; } // 0.84375rem / 0.8125rem

    span:first-child { @extend %micro; font-size: 0.7692em; color: $ink-3; } // 0.625rem / 0.8125rem
    span:last-child { color: $ink; font-weight: 600; text-align: right; }
  }

  &__review-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 10px;
  }

  &__review-card {
    display: flex;
    align-items: center;
    gap: 11px;
    padding: 12px 14px;
    border: 1px solid $line;
    border-radius: 12px;
    background: $paper;
  }
  &__review-card-icon {
    flex-shrink: 0;
    width: 32px;
    height: 32px;
    border-radius: 9px;
    display: grid;
    place-items: center;
    background: $card;
    border: 1px solid $line;
    color: $signal;
  }
  &__review-card-name { font-family: $display; font-size: 1em; font-weight: 700; color: $ink; } // 0.8125rem / 0.8125rem (base)
  &__review-card-sub { font-size: 0.8846em; color: $ink-3; margin-top: 1px; } // 0.71875rem / 0.8125rem

  &__metric-tags { display: flex; flex-wrap: wrap; gap: 7px; }
  &__metric-tag {
    font-size: 0.9615em; // 0.78125rem / 0.8125rem
    font-weight: 600;
    color: $signal;
    background: $wash;
    border: 1px solid rgba($signal, 0.2);
    border-radius: 8px;
    padding: 5px 11px;
  }

  &__empty {
    padding: 20px;
    text-align: center;
    border: 1px dashed $line;
    border-radius: 12px;
    background: $paper;
    color: $ink-3;
    font-size: 1.0385em; } // 0.84375rem / 0.8125rem

  &__error {
    margin-top: 18px;
    display: flex;
    align-items: center;
    gap: 9px;
    font-size: 1em; // 0.8125rem / 0.8125rem (base)
    font-weight: 500;
    color: $danger;
    background: $danger-wash;
    border: 1px solid rgba($danger, 0.2);
    border-radius: 10px;
    padding: 11px 14px;
  }

  &__spin { animation: ev-spin 0.8s linear infinite; }

  // ========================================================================
  // REDESIGN LAYER
  // Everything below restyles the wizard to the reference screens: numbered
  // stepper, radio/checkbox cards, table + side panel, sectioned form rows,
  // review banner. Only existing tokens are used ($signal, $wash, $ink*,
  // $paper, $card, $line*, $ok, $danger, $sans/$display/$mono). Rules here
  // sit last in the block so they win over the earlier ones they refine.
  // ========================================================================

  // ---- sidebar stepper ----------------------------------------------------
  // Quiet timeline: completed steps recede (soft tick, their value still
  // readable), the current step is the only filled element, upcoming steps
  // are muted. The connector is a short segment between ticks rather than
  // one continuous rule, coloured only where the path has been walked.
  &__manifest-head { padding: 18px 20px 16px; }
  &__manifest-title { margin-top: 8px; }
  &__manifest-done { margin-top: 8px; font-size: 1.0385em; color: $ink-3; }

  &__segs { display: flex; gap: 4px; margin-top: 14px; }
  &__seg {
    flex: 1;
    height: 4px;
    border-radius: 999px;
    background: $line;
    transition: background 0.2s ease;

    &--done { background: $signal; }
    &--active { background: rgba($signal, 0.4); }
  }

  // shell: master / detail, the same layout as the Test Suite Library
  // (Datasets). A fixed-range rail on the left and the working area on the
  // right, flush against each other and the page edges, split by one line —
  // no gutter, no rounded outer cards, no shadows.
  &__shell { grid-template-columns: 290px 1fr; gap: 0; }
  &__manifest {
    border: 0;
    border-right: 1px solid $line;
    border-radius: 0;
    box-shadow: none;
  }
  // like the Datasets detail pane, the working area sits on the page tint
  // while the rail stays white
  &__stage {
    border: 0;
    border-radius: 0;
    box-shadow: none;
    background: $paper;
  }
  // containers that used the tint to stand out on white now flip to white
  // so they still read as cards on the tinted working area
  &__stage &__hprev,
  &__stage &__lhead--rich,
  &__stage &__asetup,
  &__stage &__settings,
  &__stage &__table-wrap { background: $card; }
  // step title band: white, closed off by a full-strength rule
  &__stage-head { padding: 26px 30px 18px; border-bottom: 1px solid $line; background: $card; }
  &__stage-body { padding: 22px 30px 26px; }
  &__footer { padding: 16px 30px; }

  // Step list: a plain navigation list. One row per step with a small
  // square marker, the step name and its current value underneath. No
  // connector line or halo; the current step is marked by a signal bar on
  // the left edge and a wash, finished steps by a green check.
  &__spec { gap: 0; padding: 8px 0; }

  &__spec-row {
    grid-template-columns: 24px minmax(0, 1fr) auto;
    align-items: center;
    gap: 12px;
    padding: 12px 16px 12px 15px;
    border-left: 3px solid transparent;
    border-radius: 0;

    &::before { display: none; }
  }

  &__spec-tick {
    width: 24px;
    height: 24px;
    border: 0;
    border-radius: 7px;
    background: $paper;
    box-shadow: none;
    font-family: $mono;
    font-size: 0.9231em;
    font-weight: 700;
    color: $ink-3;
  }

  &__spec-label {
    font-family: $sans;
    font-size: 1.1538em;
    font-weight: 650;
    letter-spacing: 0;
    text-transform: none;
    color: $ink;
  }

  &__spec-value {
    font-family: $sans;
    font-size: 1.0385em;
    font-weight: 500;
    color: $ink-2;

    &[data-empty='true'] { font-family: $sans; font-weight: 500; color: $ink-3; }
  }

  &__spec-row--done {
    .ev__spec-tick { background: $ok-wash; color: $ok; }
    .ev__spec-label { color: $ink; }
    &:not(:disabled):hover { background: $paper; }
  }

  &__spec-row--active {
    border-left-color: $signal;
    background: $wash;
    box-shadow: none;
    .ev__spec-tick { background: $signal; color: #fff; box-shadow: none; }
    .ev__spec-label { color: $signal; }
    &:not(:disabled):hover { background: $wash; }
  }

  &__spec-row--todo {
    opacity: 1;
    .ev__spec-label { color: $ink-2; }
  }

  // "Edit" pill, revealed on hover / keyboard focus of a completed step
  &__spec-edit {
    align-self: center;
    padding: 3px 9px;
    border: 1px solid rgba($signal, 0.25);
    border-radius: 999px;
    background: $card;
    font-family: $sans;
    font-size: 0.7692em;
    font-weight: 650;
    color: $signal;
    opacity: 0;
    transition: opacity 0.15s ease;
  }
  &__spec-row:hover &__spec-edit,
  &__spec-row:focus-visible &__spec-edit { opacity: 1; }

  &__manifest-foot {
    flex-shrink: 0;
    padding: 12px 20px;
    border-top: 1px solid $line-2;
    font-size: 0.9615em;
    color: $ink-3;
    line-height: 1.4;
  }

  // ---- stage head / footer ------------------------------------------------
  &__stage-step {
    font-family: $sans;
    font-size: 0.9231em;
    font-weight: 700;
    color: $signal;
  }
  &__stage-title { margin-top: 4px; }

  &__blocker { font-size: 1em; color: $ink-2; }

  // ---- question label -----------------------------------------------------
  &__q {
    font-family: $sans;
    font-size: 1.0769em;
    font-weight: 700;
    color: $ink;
    margin-bottom: 10px;

    span { font-weight: 500; color: $ink-2; }
  }

  // ---- radio / checkbox cards --------------------------------------------
  &__choice-row { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; }
  &__choice-col { display: flex; flex-direction: column; gap: 10px; }
  &__choice-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }

  &__choice {
    display: flex;
    flex-direction: column;
    gap: 8px;
    width: 100%;
    text-align: left;
    padding: 16px;
    border: 1.5px solid $line;
    border-radius: 14px;
    background: $card;
    font-family: $sans;
    cursor: pointer;
    transition: border-color 0.16s ease, background 0.16s ease;

    &:hover { border-color: $ink-3; }
    &:disabled { opacity: 0.55; cursor: not-allowed; }

    &--on {
      border-color: $signal;
      background: $wash;
      &:hover { border-color: $signal; }
      .ev__pilltag { background: $card; }
    }

    &--row {
      flex-direction: row;
      align-items: flex-start;
      gap: 12px;
      padding: 13px 16px;

      > .ev__radio, > .ev__check { margin-top: 3px; }
    }
  }

  &__choice-head { display: flex; align-items: center; gap: 10px; }
  &__choice-body { flex: 1; min-width: 0; display: flex; flex-direction: column; gap: 3px; }
  &__choice-name {
    font-family: $display;
    font-size: 1.1538em;
    font-weight: 700;
    color: $ink;
  }
  &__choice-desc { font-size: 1em; color: $ink-2; line-height: 1.45; }
  &__choice-tags { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 6px; }
  &__choice-price {
    flex-shrink: 0;
    align-self: center;
    font-family: $mono;
    font-size: 0.9231em;
    font-weight: 600;
    color: $ink-2;
    white-space: nowrap;
  }

  &__pilltag {
    font-family: $sans;
    font-size: 0.8462em;
    font-weight: 650;
    color: $signal;
    background: $wash;
    border-radius: 6px;
    padding: 2px 8px;
    white-space: nowrap;

    &--muted { color: $ink-2; background: $paper; }
  }

  // "Because you chose …" follow-up block
  &__followup {
    margin-top: 20px;
    padding: 18px 20px 20px;
    border-radius: 14px;
    background: $paper;

    .ev__q { margin-top: 16px; }
  }
  &__followup-eyebrow { font-size: 0.9231em; font-weight: 650; color: $ink-2; }

  // checkbox used as a real <button> (models table, "save traces")
  &__check {
    padding: 0;
    &:disabled { opacity: 0.45; cursor: not-allowed; }
  }
  button#{&}__check { cursor: pointer; }

  // ---- main + side panel split (Models step) ------------------------------
  &__split {
    flex: 1;
    min-height: 0;
    display: grid;
    grid-template-columns: minmax(0, 1fr) 390px;
    grid-template-rows: minmax(0, 1fr);
    gap: 20px;
  }
  &__split-main { min-width: 0; min-height: 0; display: flex; flex-direction: column; }
  // model cards inside the split: slightly narrower minimum so two or more
  // fit beside the 390px panel, and every card is the same size — equal
  // row heights, cards stretched to fill, stats pinned to the bottom edge
  &__split &__models-scroll { margin-top: 0; }
  &__split &__grid--wide {
    gap: 10px;
    grid-template-columns: repeat(auto-fill, minmax(264px, 1fr));
    grid-auto-rows: 1fr;
    align-items: stretch;
  }
  &__split &__mcard { height: 100%; }
  &__split &__mcard-stats { margin-top: auto; }

  &__step-toolbar { flex-wrap: wrap; }
  &__viewchips { flex: 0 1 auto; display: flex; flex-wrap: wrap; gap: 8px; }
  &__split &__toolbar-search { flex: 1 1 200px; }
  &__split &__toolbar-refresh { margin-left: auto; }

  // Side panel: square corners, bordered on all sides, runs the full height
  // of the step.
  &__panel {
    align-self: stretch;
    min-height: 0;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 10px;
    padding: 18px;
    border: 1px solid $line;
    border-radius: 14px;
    background: $paper;
  }
  // Pinned variant (Models step): the top block stays put, the rest scrolls.
  &__panel--pinned { overflow: hidden; padding: 0; gap: 0; }
  &__panel-fixed {
    flex-shrink: 0;
    display: flex;
    flex-direction: column;
    gap: 10px;
    padding: 18px;
    border-bottom: 1px solid $line;
    background: $paper;
  }
  &__panel-scroll {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 10px;
    padding: 18px;
  }
  // ---- per-model item ("In this run") ------------------------------------
  // Header: health dot, model name + provider, remove. In "Per model" mode a
  // tinted body underneath holds that model's two steppers, so each model
  // reads as one self-contained unit.
  &__pm {
    border: 1px solid $line;
    border-radius: 10px;
    background: $card;
    overflow: hidden;
  }
  &__pm-head { display: flex; align-items: center; gap: 10px; padding: 10px 12px; }
  &__pm-dot {
    flex-shrink: 0;
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: $ink-3;

    &--ok { background: $ok; }
    &--fail { background: $danger; }
  }
  &__pm-name {
    flex: 1;
    min-width: 0;
    font-size: 1em;
    font-weight: 700;
    color: $ink;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;

    small { display: block; font-size: 0.8846em; font-weight: 500; color: $ink-2; overflow: hidden; text-overflow: ellipsis; }
  }
  &__pm-body { padding: 10px 12px 12px; border-top: 1px solid $line-2; background: $paper; }

  // ---- stepper fields (retries / timeout) --------------------------------
  &__stepfields { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
  &__stepfield { min-width: 0; display: flex; flex-direction: column; gap: 6px; }
  &__stepfield-label {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    font-size: 0.8846em;
    font-weight: 650;
    color: $ink-2;

    svg { color: $signal; }
  }

  &__stepper {
    display: flex;
    align-items: stretch;
    height: 34px;
    border: 1.5px solid $line;
    border-radius: 9px;
    background: $card;
    overflow: hidden;
    transition: border-color 0.15s ease, box-shadow 0.15s ease;

    &:focus-within { border-color: $signal; box-shadow: $ring; }

    button {
      flex: 0 0 30px;
      display: grid;
      place-items: center;
      border: 0;
      background: $paper;
      color: $ink-2;
      cursor: pointer;
      transition: background 0.12s ease, color 0.12s ease;

      &:hover:not(:disabled) { background: $wash; color: $signal; }
      &:disabled { opacity: 0.35; cursor: not-allowed; }
    }

    input {
      flex: 1;
      min-width: 0;
      width: 100%;
      border: 0;
      border-left: 1px solid $line-2;
      border-right: 1px solid $line-2;
      background: transparent;
      text-align: center;
      font-family: $mono;
      font-size: 1em;
      font-weight: 700;
      color: $ink;
      -moz-appearance: textfield;
      appearance: textfield;

      &:focus { outline: none; }
      &::-webkit-outer-spin-button,
      &::-webkit-inner-spin-button { -webkit-appearance: none; margin: 0; }
    }
  }

  // ---- judge panel (Metrics step) ----------------------------------------
  // Heading row with a chip showing the current judge (or "Required").
  &__panel-headrow { display: flex; align-items: center; justify-content: space-between; gap: 10px; }
  &__panel-chip {
    min-width: 0;
    display: inline-flex;
    align-items: center;
    gap: 5px;
    padding: 3px 9px;
    border-radius: 999px;
    background: $wash;
    font-size: 0.8846em;
    font-weight: 700;
    color: $signal;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;

    svg { flex-shrink: 0; }
    &--req { background: $danger-wash; color: $danger; }
  }
  &__panel-fixed .ev__sbar { flex: none; min-width: 0; }

  // Judge candidate card: radio, icon tile, name + provider, an "Under test"
  // flag where it applies, and a row of figures underneath.
  &__jcard {
    flex-shrink: 0;
    display: flex;
    flex-direction: column;
    gap: 10px;
    width: 100%;
    text-align: left;
    padding: 12px 14px;
    border: 1.5px solid $line;
    border-radius: 12px;
    background: $card;
    font-family: $sans;
    cursor: pointer;
    transition: border-color 0.16s ease, background 0.16s ease, box-shadow 0.16s ease;

    &:hover { border-color: $ink-3; box-shadow: $soft; }

    &--on {
      border-color: $signal;
      background: $wash;
      box-shadow: 0 8px 18px -12px rgba($signal, 0.6);
      &:hover { border-color: $signal; }
      .ev__srow-icon { background: $signal; border-color: $signal; color: #fff; }
      .ev__jcard-stats { border-top-color: rgba($signal, 0.18); }
      .ev__jcard-flag { background: $card; }
    }
  }
  &__jcard-head { display: flex; align-items: center; gap: 10px; }
  &__jcard-id { flex: 1; min-width: 0; display: flex; flex-direction: column; gap: 1px; }
  &__jcard-name {
    font-family: $display;
    font-size: 1.0769em;
    font-weight: 700;
    color: $ink;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  &__jcard-provider { font-size: 0.9231em; color: $ink-2; }
  &__jcard-flag {
    flex-shrink: 0;
    padding: 2px 8px;
    border: 1px solid $line;
    border-radius: 999px;
    background: $paper;
    font-size: 0.8077em;
    font-weight: 650;
    color: $ink-2;
    white-space: nowrap;
  }
  &__jcard-stats {
    display: flex;
    gap: 18px;
    padding-top: 10px;
    border-top: 1px solid $line-2;
  }

  &__panel-title { font-family: $display; font-size: 1.0769em; font-weight: 800; color: $ink; }
  &__panel-sub { margin-top: -6px; font-size: 0.9231em; color: $ink-2; }
  &__panel-list { display: flex; flex-direction: column; gap: 8px; }
  &__panel-item {
    display: flex;
    flex-direction: column;
    gap: 10px;
    padding: 10px 12px;
    border: 1px solid $line;
    border-radius: 10px;
    background: $card;
    font-size: 1em;
    font-weight: 600;
    color: $ink;

    small { display: block; font-size: 0.9231em; font-weight: 500; color: $ink-2; }

    &--off { background: transparent; border-style: dashed; font-weight: 500; color: $ink-2; }
  }
  &__panel-item-row { display: flex; align-items: center; justify-content: space-between; gap: 10px; }
  &__panel-cov { display: flex; align-items: center; gap: 10px; }
  &__panel-x {
    flex-shrink: 0;
    display: inline-flex;
    padding: 2px;
    border: 0;
    background: transparent;
    color: $ink-2;
    cursor: pointer;
    &:hover { color: $ink; }
  }
  &__panel-divider { height: 1px; margin: 6px 0; background: $line; }
  &__panel-stats {
    display: flex;
    flex-direction: column;
    gap: 6px;
    margin-top: 4px;
    padding-top: 12px;
    border-top: 1px solid $line;

    div { display: flex; justify-content: space-between; gap: 12px; font-size: 1em; color: $ink-2; }
    b { font-family: $mono; font-weight: 700; color: $ink; }
  }
  &__panel-note { font-size: 0.9231em; color: $ink-2; line-height: 1.45; }

  &__dot {
    flex-shrink: 0;
    width: 16px;
    height: 16px;
    border-radius: 50%;
    border: 1.5px solid $ink-3;
    display: grid;
    place-items: center;
    color: #fff;

    &--on { background: $signal; border-color: $signal; }
  }

  // ---- Models step: health-check progress strip + "more cards" sentinel ---
  &__hq {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 10px;
    padding: 8px 12px;
    border: 1px solid $line;
    border-radius: 10px;
    background: $paper;
    font-size: 0.9615em;
    color: $ink-2;

    > svg { flex-shrink: 0; color: $signal; }
    b { font-weight: 700; color: $ink; }
  }
  &__hq-text { white-space: nowrap; }
  &__hq-bar {
    flex: 1;
    min-width: 60px;
    height: 4px;
    border-radius: 999px;
    background: $line;
    overflow: hidden;

    span { display: block; height: 100%; border-radius: 999px; background: $signal; transition: width 0.3s ease; }
  }
  &__hq-note { flex: 0 1 auto; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; color: $ink-3; }
  &__models-more {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    padding: 16px 0 8px;
    font-size: 0.9231em;
    color: $ink-2;
  }

  // ---- Type step: "Agent setup" panel -------------------------------------
  // The follow-up choices for Agent, as one panel: a header with a status
  // chip, then numbered steps joined by a rail (1 how to test, 2 agents or
  // framework). Choice cards use the same anatomy as the suite/model cards.
  &__asetup {
    flex-shrink: 0;
    margin-top: 16px;
    border: 1px solid $line;
    border-radius: 14px;
    background: $paper;
    overflow: hidden;
  }
  &__asetup-head {
    display: flex;
    align-items: center;
    gap: 14px;
    padding: 16px 20px;
    border-bottom: 1px solid $line;
    background: $card;

    .ev__option-icon { width: 40px; height: 40px; border-radius: 11px; }
  }
  &__asetup-title {
    flex: 1;
    min-width: 0;

    h3 { font-family: $display; font-size: 1.2308em; font-weight: 800; letter-spacing: -0.01em; color: $ink; }
    p { margin-top: 2px; font-size: 1.0385em; color: $ink-2; }
  }
  &__asetup-status {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 4px 11px;
    border-radius: 999px;
    background: $ok-wash;
    font-size: 0.9231em;
    font-weight: 700;
    color: $ok;

    &--todo { background: $danger-wash; color: $danger; }
  }

  &__asetup-step {
    position: relative;
    display: grid;
    grid-template-columns: 26px minmax(0, 1fr);
    gap: 14px;
    padding: 18px 20px 0;

    &:last-child { padding-bottom: 20px; }

    // rail down to the next step's marker
    &:not(:last-child)::before {
      content: '';
      position: absolute;
      left: 32px;
      top: 50px;
      bottom: -14px;
      width: 2px;
      border-radius: 2px;
      background: $line;
    }
  }
  &__asetup-n {
    position: relative;
    z-index: 1;
    width: 26px;
    height: 26px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    border: 1.5px solid $line;
    background: $card;
    font-family: $mono;
    font-size: 0.9231em;
    font-weight: 700;
    color: $ink-3;

    &--active { border-color: $signal; color: $signal; box-shadow: 0 0 0 4px rgba($signal, 0.14); }
    &--done { border-color: $signal; background: $signal; color: #fff; }
  }
  &__asetup-body { min-width: 0; display: flex; flex-direction: column; gap: 12px; }
  &__asetup-q {
    padding-top: 3px;
    font-family: $display;
    font-size: 1.1538em;
    font-weight: 700;
    color: $ink;

    span {
      margin-left: 8px;
      padding: 2px 8px;
      border-radius: 999px;
      background: $card;
      border: 1px solid $line;
      font-family: $sans;
      font-size: 0.7667em;
      font-weight: 650;
      color: $ink-2;
      vertical-align: 2px;
    }
  }
  &__asetup-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 400px)); gap: 12px; }

  &__acard {
    display: flex;
    flex-direction: column;
    gap: 10px;
    text-align: left;
    padding: 14px 16px;
    border: 1.5px solid $line;
    border-radius: 12px;
    background: $card;
    font-family: $sans;
    cursor: pointer;
    transition: border-color 0.16s ease, box-shadow 0.16s ease, transform 0.16s ease, background 0.16s ease;

    &:hover { border-color: $ink-3; box-shadow: $lift; transform: translateY(-2px); }

    &--on {
      border-color: $signal;
      background: $wash;
      &:hover { border-color: $signal; }
      .ev__srow-icon { background: $signal; border-color: $signal; color: #fff; }
      .ev__pilltag { background: $card; }
    }
  }
  &__acard-head { display: flex; align-items: center; gap: 10px; }
  &__acard-name { font-family: $display; font-size: 1.1538em; font-weight: 700; color: $ink; }
  &__acard-desc { font-size: 1.0385em; color: $ink-2; line-height: 1.5; }
  &__acard-tags { display: flex; flex-wrap: wrap; gap: 6px; margin-top: auto; }

  // one-line consequence of the current choice
  &__asetup-sum {
    display: flex;
    align-items: flex-start;
    gap: 8px;
    padding: 10px 12px;
    border-radius: 10px;
    background: $card;
    border: 1px solid $line;
    font-size: 1em;
    color: $ink-2;
    line-height: 1.45;

    svg { flex-shrink: 0; margin-top: 2px; color: $signal; }
    b { font-weight: 700; color: $ink; }

    &--req {
      border-color: rgba($danger, 0.3);
      background: $danger-wash;
      color: $danger;
      font-weight: 650;
      svg { color: $danger; }
    }
  }
  &__asetup + &__about { margin-top: 16px; margin-bottom: 22px; }

  // ---- Type step: "About" panel -------------------------------------------
  // Sits under the three type cards and describes the selected one: what it
  // measures, what it's good for, and how a run of that type works.
  &__about {
    // the stage body is a flex column; without this the panel (overflow:
    // hidden) would be squeezed to nothing when the step's content is tall
    flex-shrink: 0;
    margin-top: 16px;
    border: 1px solid $line;
    border-radius: 14px;
    background: $paper;
    overflow: hidden;
  }
  &__about-head {
    display: flex;
    align-items: center;
    gap: 14px;
    padding: 16px 20px;
    border-bottom: 1px solid $line;
    background: $card;

    .ev__option-icon { width: 40px; height: 40px; border-radius: 11px; }
    h3 { font-family: $display; font-size: 1.2308em; font-weight: 800; letter-spacing: -0.01em; color: $ink; }
    p { margin-top: 2px; font-size: 1.0385em; color: $ink-2; }
  }
  &__about-cols { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); }
  &__about-col {
    padding: 18px 20px 20px;
    & + & { border-left: 1px solid $line; }
  }
  &__about-k { @extend %micro; font-size: 0.7692em; color: $ink-3; margin-bottom: 12px; }

  &__about-list,
  &__about-flow {
    display: flex;
    flex-direction: column;
    gap: 10px;
    list-style: none;
    font-size: 1.0385em;
    color: $ink;
    line-height: 1.45;

    li { display: grid; grid-template-columns: 20px minmax(0, 1fr); align-items: start; gap: 8px; }
    svg { margin-top: 3px; color: $signal; }
  }
  &__about-flow span {
    width: 20px;
    height: 20px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    background: $signal;
    color: #fff;
    font-family: $mono;
    font-size: 0.7692em;
    font-weight: 700;
  }
  // below the agent options it needs a little more room above
  &__section + &__about { margin-top: 26px; margin-bottom: 22px; }

  &__about-empty {
    flex-shrink: 0;
    margin-top: 16px;
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 16px 18px;
    border: 1px dashed $line;
    border-radius: 12px;
    background: $paper;
    font-size: 1em;
    color: $ink-2;

    svg { flex-shrink: 0; color: $signal; }
  }

  // ---- Name step ----------------------------------------------------------
  // Two columns: the form on the left, a live "Preview in History" card on
  // the right.
  &__namegrid {
    display: grid;
    grid-template-columns: minmax(0, 620px) minmax(260px, 340px);
    justify-content: space-between;
    align-items: start;
    gap: 40px;

    .ev__quick { margin-top: 24px; }
    .ev__quick + .ev__quick { margin-top: 18px; }
  }
  // the name form is a white card on the tinted working area
  &__namegrid-main {
    min-width: 0;
    padding: 22px 24px 24px;
    border: 1px solid $line;
    border-radius: 14px;
    background: $card;
  }

  &__name-wrap {
    position: relative;

    .ev__name-input { padding-right: 34px; }
  }
  &__name-clear {
    position: absolute;
    right: 2px;
    top: 50%;
    transform: translateY(-60%);
    width: 26px;
    height: 26px;
    display: grid;
    place-items: center;
    border: 0;
    border-radius: 50%;
    background: $paper;
    color: $ink-2;
    cursor: pointer;
    transition: background 0.12s ease, color 0.12s ease;

    &:hover { background: $line; color: $ink; }
  }
  &__name-caption--ok { color: $ok; font-weight: 600; }

  &__hprev {
    position: sticky;
    top: 0;
    padding: 18px;
    border: 1px solid $line;
    border-radius: 14px;
    background: $paper;
  }
  &__hprev-head { @extend %micro; font-size: 0.7692em; color: $ink-3; margin-bottom: 12px; }

  &__hprev-card {
    display: flex;
    flex-direction: column;
    gap: 10px;
    padding: 14px;
    border: 1.5px solid $line;
    border-radius: 12px;
    background: $card;
    box-shadow: $soft;
    transition: border-color 0.2s ease, box-shadow 0.2s ease;

    &--live { border-color: $signal; box-shadow: 0 10px 22px -14px rgba($signal, 0.6); }
  }
  &__hprev-top { display: flex; align-items: center; gap: 10px; }
  &__hprev-icon {
    flex-shrink: 0;
    width: 32px;
    height: 32px;
    border-radius: 9px;
    display: grid;
    place-items: center;
    background: $wash;
    color: $signal;
  }
  &__hprev-name {
    min-width: 0;
    font-family: $display;
    font-size: 1.1538em;
    font-weight: 700;
    color: $ink;
    overflow-wrap: anywhere;

    &[data-empty='true'] { color: $ink-3; font-weight: 600; }
  }
  &__hprev-badges { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; }
  &__hprev-status {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    padding: 2px 8px;
    border-radius: 999px;
    background: $wash;
    font-family: $mono;
    font-size: 0.7692em;
    font-weight: 700;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: $signal;

    &::before { content: ''; width: 5px; height: 5px; border-radius: 50%; background: $signal; }
  }
  &__hprev-meta {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    padding-top: 10px;
    border-top: 1px solid $line-2;
    font-size: 0.9231em;
    color: $ink-2;
  }
  &__hprev-note { margin-top: 12px; font-size: 0.9231em; color: $ink-3; line-height: 1.45; }

  // ---- list header (Providers / Models / Test Suite) ---------------------
  // Title + live count on the left, search and refresh on the right, filter
  // chips on a second row, and a rule underneath separating it from the list.
  &__lhead {
    flex-shrink: 0;
    display: flex;
    flex-direction: column;
    gap: 12px;
    margin-bottom: 16px;
    padding-bottom: 14px;
    border-bottom: 1px solid $line;

    // inside a scrolling list (Test Suite) the header stays in view
    &--sticky {
      position: sticky;
      top: -2px;
      z-index: 2;
      padding-top: 2px;
      background: $card;
      // soft edge so the rule still reads when cards scroll underneath
      box-shadow: 0 8px 10px -10px rgba(20, 22, 27, 0.28);
    }


  }

  &__lhead-row { display: flex; align-items: center; gap: 16px; }

  &__lhead-title {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 2px;

    h3 { font-family: $display; font-size: 1.1538em; font-weight: 800; letter-spacing: -0.01em; color: $ink; }
    span { font-size: 0.9231em; color: $ink-2; }
    b { font-weight: 700; color: $signal; }
  }

  // ---- search bar ---------------------------------------------------------
  // A plain, compact search field on the right of the list title: magnifier,
  // field, live result count, "/" hint or clear button, then refresh behind
  // a divider. One flat border at rest; on focus the border turns signal
  // with a soft ring. No gradients, shadows or movement.
  &__sbar {
    position: relative;
    display: flex;
    align-items: center;
    flex: 0 1 340px;
    min-width: 220px;
    gap: 8px;
    height: 38px;
    padding: 0 5px 0 12px;
    border: 1px solid $line;
    border-radius: 10px;
    background: $card;
    cursor: text;
    transition: border-color 0.15s ease, box-shadow 0.15s ease;

    &:hover { border-color: $ink-3; }
    &--active { border-color: $signal; }
    &:focus-within { border-color: $signal; box-shadow: 0 0 0 3px rgba($signal, 0.12); }

    input {
      flex: 1;
      min-width: 0;
      height: 100%;
      border: 0;
      background: transparent;
      font-family: $sans;
      font-size: 1em;
      font-weight: 500;
      color: $ink;
      outline: none;

      &::placeholder { color: $ink-3; font-weight: 400; }
    }
  }

  &__sbar-icon {
    flex-shrink: 0;
    display: grid;
    place-items: center;
    color: $ink-3;
    transition: color 0.15s ease;
  }
  &__sbar:focus-within &__sbar-icon,
  &__sbar--active &__sbar-icon { color: $signal; }

  // live result count, shown while there's a query
  &__sbar-count {
    flex-shrink: 0;
    padding: 2px 8px;
    border-radius: 999px;
    background: $wash;
    font-family: $sans;
    font-size: 0.8077em;
    font-weight: 700;
    color: $signal;
    white-space: nowrap;
    animation: ev-rise 0.2s ease both;

    &--none { background: $danger-wash; color: $danger; }
  }

  &__sbar-kbd {
    flex-shrink: 0;
    min-width: 20px;
    padding: 1px 5px;
    border: 1px solid $line;
    border-radius: 5px;
    background: $paper;
    text-align: center;
    font-family: $mono;
    font-size: 0.7692em;
    font-weight: 700;
    color: $ink-3;
  }
  &__sbar:focus-within &__sbar-kbd { display: none; }

  &__sbar-clear {
    flex-shrink: 0;
    width: 20px;
    height: 20px;
    display: grid;
    place-items: center;
    border: 0;
    border-radius: 50%;
    background: $line;
    color: $ink-2;
    cursor: pointer;
    transition: background 0.12s ease, color 0.12s ease;

    &:hover { background: $ink-2; color: #fff; }
  }

  &__sbar-sep { flex-shrink: 0; width: 1px; height: 18px; background: $line; }

  &__sbar-refresh {
    flex-shrink: 0;
    width: 28px;
    height: 28px;
    display: grid;
    place-items: center;
    border: 0;
    border-radius: 8px;
    background: transparent;
    color: $ink-2;
    cursor: pointer;
    transition: background 0.15s ease, color 0.15s ease;

    &:hover:not(:disabled) { background: $wash; color: $signal; }
    &:disabled { cursor: default; color: $signal; }
  }

  &__lhead-filters { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }

  // ---- rich list header (Models step) -------------------------------------
  // The header as a card: title + search, a row of figures,
  // labelled provider filters, and a progress footer while availability
  // checks are running.
  &__lhead--rich {
    gap: 14px;
    margin-bottom: 14px;
    padding: 16px 16px 14px;
    border: 1px solid $line;
    border-radius: 14px;
    background: linear-gradient(180deg, $card 0%, $paper 100%);
    box-shadow: 0 1px 2px rgba($ink, 0.04);
    overflow: hidden;

    .ev__lhead-title h3 { font-size: 1.2692em; }
    .ev__lhead-filters { padding-top: 12px; border-top: 1px dashed $line; }
  }
  // one equal column per figure, however many there are
  &__lhead-stats { display: grid; grid-auto-flow: column; grid-auto-columns: minmax(0, 1fr); gap: 10px; }
  // Providers step: 200px cards from the left, any spare room stays empty
  &__lhead-stats--compact {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;

    .ev__lhead-stat { flex: 0 0 200px; }
  }
  // Each figure sits on a light tint of its own meaning: neutral for plain
  // counts, green for healthy, red for failing, signal for the selection.
  // The icon is a white tile on that tint.
  &__lhead-stat {
    display: flex;
    align-items: center;
    gap: 10px;
    min-width: 0;
    padding: 10px 12px;
    border: 1px solid $line-2;
    border-radius: 11px;
    background: $paper;

    &--ok { border-color: rgba($ok, 0.18); background: $ok-wash; }
    &--ok .ev__lhead-stat-icon { color: $ok; }
    &--ok b { color: $ok; }

    &--bad { border-color: rgba($danger, 0.16); background: $danger-wash; }
    &--bad .ev__lhead-stat-icon { color: $danger; }
    &--bad b { color: $danger; }

    &--signal { border-color: rgba($signal, 0.2); background: $wash; }
    &--signal .ev__lhead-stat-icon { color: $signal; }
    &--signal b { color: $signal; }
    // extra accents for plain counts, so every figure has its own tint
    &--sky { border-color: rgba($stat-sky, 0.18); background: $stat-sky-wash; }
    &--sky .ev__lhead-stat-icon { color: $stat-sky; }
    &--sky b { color: $stat-sky; }

    &--violet { border-color: rgba($stat-violet, 0.18); background: $stat-violet-wash; }
    &--violet .ev__lhead-stat-icon { color: $stat-violet; }
    &--violet b { color: $stat-violet; }

    &--amber { border-color: rgba($stat-amber, 0.2); background: $stat-amber-wash; }
    &--amber .ev__lhead-stat-icon { color: $stat-amber; }
    &--amber b { color: $stat-amber; }
  }
  &__lhead-stat-icon {
    flex-shrink: 0;
    width: 28px;
    height: 28px;
    border-radius: 8px;
    display: grid;
    place-items: center;
    background: $card;
    box-shadow: 0 1px 2px rgba($ink, 0.06);
    color: $ink-2;
  }
  &__lhead-stat-text {
    min-width: 0;
    display: flex;
    flex-direction: column;
    line-height: 1.15;

    b { font-family: $mono; font-size: 1.2308em; font-weight: 700; color: $ink; }
    span { font-size: 0.8846em; color: $ink-2; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  }

  &__lhead-flabel { @extend %micro; margin-right: 4px; color: $ink-3; }
  &__filter-chip-av {
    display: inline-grid;
    place-items: center;
    width: 20px;
    height: 20px;
    margin-left: -5px;
    border-radius: 50%;
    background: $paper;
    border: 1px solid $line;
    font-family: $mono;
    font-size: 0.6923em;
    font-weight: 700;
    color: $ink-2;
  }
  &__filter-chip--on &__filter-chip-av { background: $card; border-color: rgba($signal, 0.35); color: $signal; }

  &__lhead-progress {
    display: flex;
    align-items: center;
    gap: 10px;
    margin: 0 -16px -14px;
    padding: 9px 16px;
    border-top: 1px solid $line;
    background: $wash;
    font-size: 0.9615em;
    color: $ink-2;

    > svg { flex-shrink: 0; color: $signal; }
    b { font-weight: 700; color: $ink; }
  }
  &__lhead-progress-text { white-space: nowrap; }
  &__lhead-progress-bar {
    flex: 1;
    min-width: 60px;
    height: 5px;
    border-radius: 999px;
    background: rgba($signal, 0.16);
    overflow: hidden;

    span {
      display: block;
      height: 100%;
      border-radius: 999px;
      background: linear-gradient(90deg, $signal, $signal-2);
      transition: width 0.3s ease;
    }
  }
  &__lhead-progress-pct { font-family: $mono; font-weight: 700; color: $signal; }
  &__lhead-progress-note { flex: 0 1 auto; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; color: $ink-2; }

  // ---- provider cards (Providers step) -----------------------------------
  // Same card as the Type step's options (&__option: icon tile on the left,
  // name + description, selection mark on the right), with the provider's
  // initials in the tile, a "Connected" status beside the name and the model
  // count as a last line.
  &__grid--providers {
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    grid-auto-rows: 1fr;
    gap: 10px;
  }

  &__option--provider {
    height: 100%;

    .ev__option-icon {
      font-family: $display;
      font-size: 1.3846em;
      font-weight: 800;
      letter-spacing: -0.02em;
    }
    .ev__option-name { flex-wrap: wrap; gap: 4px 10px; }
    .ev__option-desc {
      display: -webkit-box;
      -webkit-box-orient: vertical;
      -webkit-line-clamp: 3;
      line-clamp: 3;
      overflow: hidden;
    }
  }
  &__option--provider.ev__option--on .ev__option-icon { background: $signal; }

  &__pv-status {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    font-family: $sans;
    font-size: 0.6944em; // back to ~0.96em of the base inside the larger name
    font-weight: 650;
    color: $ok;

    &::before { content: ''; width: 6px; height: 6px; border-radius: 50%; background: $ok; }
  }

  &__option-meta {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    margin-top: 4px;
    font-size: 1em;
    color: $ink-2;

    svg { color: $ink-3; }
    b { font-family: $mono; font-weight: 700; color: $ink; }
  }

  // ---- segmented control --------------------------------------------------
  &__segctl {
    display: inline-flex;
    gap: 2px;
    padding: 3px;
    border: 1px solid $line;
    border-radius: 10px;
    background: $paper;

    &--full { display: flex; background: $card; .ev__segbtn { flex: 1; } }
  }
  &__segbtn {
    border: 0;
    border-radius: 8px;
    padding: 8px 14px;
    background: transparent;
    font-family: $sans;
    font-size: 1em;
    font-weight: 650;
    color: $ink-2;
    cursor: pointer;
    transition: background 0.15s ease, color 0.15s ease;

    &:hover { color: $ink; }
    &--on { background: $signal; color: #fff; &:hover { color: #fff; } }
  }

  // ---- data table ---------------------------------------------------------
  &__table-wrap {
    flex: 0 1 auto;
    min-height: 0;
    overflow: auto;
    border: 1px solid $line;
    border-radius: 0;

    &--static { flex: none; overflow: visible; }
  }

  &__table {
    width: 100%;
    border-collapse: collapse;
    font-size: 1em;

    th {
      position: sticky;
      top: 0;
      z-index: 1;
      padding: 10px 14px;
      background: $paper;
      border-bottom: 1px solid $line;
      text-align: left;
      font-family: $sans;
      font-size: 0.9231em;
      font-weight: 650;
      color: $ink-2;
      white-space: nowrap;
    }

    td {
      padding: 11px 14px;
      border-bottom: 1px solid $line-2;
      color: $ink;
      vertical-align: middle;
    }
    tbody tr:last-child td { border-bottom: 0; }
    tbody tr { cursor: pointer; transition: background 0.12s ease; }
    tbody tr:hover td { background: $paper; }

    th.ev__table-num,
    td.ev__table-num { text-align: right; white-space: nowrap; }
    td.ev__table-num { font-family: $mono; font-size: 0.9615em; }

    tbody tr.ev__table-row--on td { background: $wash; }
    tbody tr.ev__table-row--locked { cursor: default; }

    // Health check in flight: a soft signal sheen sweeps across the whole
    // row and a bar pulses on its left edge. The sheen lives on the <tr>
    // (cells go transparent) so it travels as one band, not per cell.
    tbody tr.ev__table-row--checking {
      background-image: linear-gradient(100deg, transparent 30%, rgba($signal, 0.1) 50%, transparent 70%);
      background-size: 200% 100%;
      background-repeat: no-repeat;
      animation: ev-mcard-sheen 1.6s ease-in-out infinite;

      td { background: transparent; }
      td:first-child { animation: ev-row-bar 1.6s ease-in-out infinite; }
      &:hover td { background: transparent; }
    }
    tbody tr.ev__table-row--checking.ev__table-row--on { background-color: $wash; }

    &--static {
      th { position: static; }
      tbody tr { cursor: default; }
      tbody tr:hover td { background: transparent; }
      td.ev__table-num { font-family: $sans; font-size: 1em; }
    }
  }

  &__table-model {
    display: flex;
    align-items: center;
    gap: 12px;

    b { display: block; font-family: $display; font-weight: 700; color: $ink; }
    small { display: block; font-size: 0.9231em; color: $ink-2; }
  }
  &__table-health { display: flex; align-items: center; gap: 8px; color: $ink-2; white-space: nowrap; }

  // ---- suite rows (Test Suite step) --------------------------------------
  // Suite cards: as many per row as fit, all the same height. Each card
  // shows everything the dataset carries — name, tags, description, how it's
  // scored (harness), its subgroups, and question / subgroup counts.
  &__slist {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(264px, 1fr));
    grid-auto-rows: 1fr;
    gap: 10px;
  }

  &__srow {
    display: flex;
    flex-direction: column;
    gap: 9px;
    height: 100%;
    min-height: 216px;
    padding: 15px;
    // everything inside is sized in em, so this scales the whole card's text
    font-size: 0.965em;
    border: 1.5px solid $line;
    border-radius: 12px;
    background: $card;
    cursor: pointer;
    transition: border-color 0.16s ease, box-shadow 0.16s ease, transform 0.16s ease, background 0.16s ease;

    &:hover { border-color: $ink-3; box-shadow: $lift; transform: translateY(-2px); }

    &--on {
      border-color: $signal;
      background: $wash;
      &:hover { border-color: $signal; }
      .ev__pilltag { background: $card; }
      .ev__srow-icon { background: $signal; border-color: $signal; color: #fff; }
      .ev__srow-side { border-top-color: rgba($signal, 0.18); }
    }
    &--empty { border-color: rgba($danger, 0.3); }
  }

  &__srow-head { display: flex; align-items: center; gap: 10px; }
  &__srow-icon {
    flex-shrink: 0;
    width: 30px;
    height: 30px;
    border-radius: 8px;
    display: grid;
    place-items: center;
    border: 1px solid $line;
    background: $paper;
    color: $ink;
    transition: background 0.16s ease, border-color 0.16s ease, color 0.16s ease;
  }
  &__srow-name {
    min-width: 0;
    font-family: $display;
    font-size: 1.2308em;
    font-weight: 700;
    color: $ink;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  &__srow-tags { display: flex; flex-wrap: wrap; gap: 6px; }
  &__srow-tags .ev__pilltag { display: inline-flex; align-items: center; gap: 4px; }

  &__srow-desc {
    font-size: 1.0385em;
    color: $ink-2;
    line-height: 1.5;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 3;
    line-clamp: 3;
    overflow: hidden;

    &--none { color: $ink-3; font-style: italic; }
  }
  &__srow-scoring {
    font-size: 0.9615em;
    color: $ink-2;
    line-height: 1.45;
    b { font-weight: 700; color: $ink; }
  }

  &__srow-subs { display: flex; flex-direction: column; gap: 6px; }
  &__srow-k { @extend %micro; font-size: 0.6923em; color: $ink-3; }
  &__srow-chips { display: flex; flex-wrap: wrap; gap: 5px; }

  // Model cards (Models step) use this same card at the same size (they
  // inherit &__srow's minimum height; the grid below matches the suite
  // grid's column width). Locked = can't be selected until its health check
  // passes.
  &__srow--model { gap: 10px; }
  &__srow--locked {
    cursor: default;
    &:hover { border-color: $line; box-shadow: none; transform: none; }
  }
  // health badge sits at the end of the tags row
  &__srow-health { margin-left: auto; display: inline-flex; }
  &__srow-none { font-size: 0.9231em; color: $ink-3; }

  // footer: stats on the left, Preview pushed to the right
  &__srow-side {
    margin-top: auto;
    display: flex;
    align-items: flex-end;
    gap: 17px;
    padding-top: 11px;
    border-top: 1px solid $line-2;

    .ev__stat-v { font-size: 1.1538em; }
  }
  &__srow-side .ev__stat-v.ev__srow-count--empty { color: $danger; }
  &__srow-preview {
    margin-left: auto;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 6px 12px;
    border: 1px solid $line;
    border-radius: 999px;
    background: $card;
    font-family: $sans;
    font-size: 0.9231em;
    font-weight: 650;
    color: $ink-2;
    cursor: pointer;
    transition: border-color 0.15s ease, color 0.15s ease, background 0.15s ease;

    &:hover { border-color: $signal; color: $signal; background: $wash; }
  }

  // the Subgroups rail matches the side panel: white, rounded, bordered
  &__rail { border: 1px solid $line; border-radius: 14px; background: $card; box-shadow: 0 1px 2px rgba($ink, 0.05); }

  // ---- sectioned form rows (Scoring step) --------------------------------
  &__form { display: flex; flex-direction: column; }

  // Scoring step: the form is the main column of an &__split (judge panel
  // on the right), so it scrolls on its own.
  &__form--scroll { min-width: 0; min-height: 0; overflow-y: auto; padding-right: 8px; }
  &__split &__frow { grid-template-columns: 180px minmax(0, 1fr); gap: 22px; }
  &__form &__toolbar-refresh { margin-left: 0; }
  &__panel &__toolbar-search { flex: none; max-width: none; }
  &__panel-req { font-size: 0.9231em; font-weight: 700; color: $danger; }

  // ---- side panels, clean pass ---------------------------------------------
  // (Retries and timeout / Scorecard coverage / Who judges.) Clean, but with
  // clear layers: the panel is a white card with a firm border, its settings
  // block on top is a tinted band, and controls are white fields on that
  // tint. The active choice is filled in the signal colour.
  &__panel { gap: 14px; padding: 20px; border-color: $line; background: $card; box-shadow: 0 1px 2px rgba($ink, 0.05); }
  &__panel--pinned { padding: 0; gap: 0; }
  &__panel-fixed { gap: 14px; padding: 20px; background: $paper; border-bottom: 1px solid $line; }
  &__panel-scroll { gap: 6px; padding: 18px 20px 20px; background: $card; }
  &__panel-title { font-size: 1.0769em; font-weight: 800; }
  &__panel-sub { margin-top: -10px; }
  &__panel-note { color: $ink-2; }

  // segmented control: white track with a border, signal-filled choice
  &__panel &__segctl--full { padding: 3px; border: 1px solid $line; background: $card; }
  &__panel &__segbtn { padding: 7px 12px; color: $ink-2; }
  &__panel &__segbtn--on {
    background: $signal;
    color: #fff;
    &:hover { color: #fff; }
  }

  // steppers: white fields on the tint, thin dividers between − value +
  &__panel &__stepfield-label { font-weight: 650; color: $ink; svg { color: $signal; } }
  &__panel &__stepper {
    height: 36px;
    border: 1px solid $line;
    border-radius: 8px;
    background: $card;

    button { background: $card; color: $ink-2; }
    button:hover:not(:disabled) { background: $wash; color: $signal; }
    input { border-left: 1px solid $line; border-right: 1px solid $line; }
  }

  // selected models: rows split by a line; per-model fields sit in a tinted box
  &__panel &__panel-list { gap: 0; }
  &__panel &__pm {
    border: 0;
    border-bottom: 1px solid $line;
    border-radius: 0;
    background: transparent;
    overflow: visible;

    &:last-child { border-bottom: 0; }
  }
  &__panel &__pm-head { padding: 12px 0; }
  &__panel &__pm-name { font-weight: 700; small { color: $ink-2; } }
  &__panel &__pm-body {
    margin: 0 0 14px;
    padding: 12px;
    border: 1px solid $line-2;
    border-radius: 10px;
    background: $paper;
  }
  &__panel-x {
    width: 24px;
    height: 24px;
    align-items: center;
    justify-content: center;
    padding: 0;
    border-radius: 6px;
    color: $ink-2;
    transition: background 0.12s ease, color 0.12s ease;

    &:hover { background: $danger-wash; color: $danger; }
  }

  // coverage: rows with the state at the end
  &__panel &__panel-item {
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
    padding: 11px 0;
    border: 0;
    border-bottom: 1px solid $line;
    border-radius: 0;
    background: transparent;

    &:last-child { border-bottom: 0; }
    &--off { color: $ink-2; }
  }
  &__panel-state { padding: 2px 8px; border-radius: 999px; background: $ok-wash; font-size: 0.8462em; font-weight: 650; color: $ok; }
  &__panel-item--off &__panel-state { background: $paper; color: $ink-2; }
  &__panel-stats { margin-top: 0; padding-top: 14px; border-top-color: $line; gap: 8px; }

  // ---- two-pane steps (Models / Test Suite / Metrics) ----------------------
  // Same structure as the Datasets detail split (&__detail-scroll--split
  // with &__detail-col and &__detail-col--rag): the step fills the working
  // area edge to edge, each column scrolls on its own with its own padding,
  // and the side column is a flush pane — a left border and its own
  // background, no rounded card.
  &__split,
  &__suite {
    margin: 0 -30px -26px;
    grid-template-columns: minmax(0, 1fr) minmax(340px, 440px);
    gap: 0;

    // flush under the step header when nothing sits above it
    &:first-child { margin-top: -22px; }
    // otherwise (tabs or a field above) a rule closes off what's above
    &:not(:first-child) { margin-top: 16px; border-top: 1px solid $line; }
  }

  // main column
  &__split-main { padding: 26px 30px 0; }
  &__split &__models-scroll { margin: 0 -6px; padding: 4px 6px 26px; }
  &__split > &__form--scroll,
  &__suite-scroll { margin: 0; padding: 26px 30px 40px; }

  // side column
  &__split > &__panel,
  &__suite > &__panel,
  &__suite > &__rail {
    border: 0;
    border-left: 1px solid $line;
    border-radius: 0;
    box-shadow: none;
    background: $card;
  }
  &__split > &__panel:not(&__panel--pinned),
  &__suite > &__panel:not(&__panel--pinned) { padding: 26px 24px 40px; }
  &__split > &__panel &__panel-fixed,
  &__suite > &__panel &__panel-fixed { padding: 26px 24px 20px; }
  &__split > &__panel &__panel-scroll,
  &__suite > &__panel &__panel-scroll { padding: 20px 24px 40px; }

  // ---- side pane, RAG-panel standard -------------------------------------
  // Follows &__detail-col--rag + RagPanel in the Test Suite Library: the pane
  // has its own tinted background, opens with a header (icon tile, eyebrow,
  // title, status on the right), and its content sits in white section cards.
  // The working area is already on $paper, so the pane uses the next neutral
  // ($line-2) to stay a different tone from the main column.
  &__split > &__panel,
  &__suite > &__panel,
  &__suite > &__rail { background: $line-2; }

  &__split > &__panel:not(&__panel--pinned),
  &__suite > &__panel:not(&__panel--pinned) { gap: 16px; }
  &__split > &__panel &__panel-fixed,
  &__suite > &__panel &__panel-fixed { gap: 16px; padding: 26px 24px 0; border-bottom: 0; background: transparent; }
  &__split > &__panel &__panel-scroll,
  &__suite > &__panel &__panel-scroll { gap: 10px; padding: 16px 24px 40px; background: transparent; }

  &__phdr {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px 12px;
  }
  &__phdr-info {
    display: flex;
    align-items: center;
    gap: 10px;
    min-width: 0;

    h2 {
      margin: 2px 0 0;
      font-family: $display;
      font-size: 1.2308em;
      font-weight: 700;
      letter-spacing: -0.01em;
      color: $ink;
    }
  }
  &__phdr-icon {
    flex-shrink: 0;
    width: 32px;
    height: 32px;
    border-radius: 10px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background: $wash;
    color: $signal;
  }
  &__phdr-eyebrow {
    margin: 0;
    font-family: $mono;
    font-size: 0.6923em;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: $ink-3;
  }
  &__phdr-actions { display: flex; align-items: center; gap: 12px; margin-left: auto; min-width: 0; }
  &__panel-chip--ok { background: $ok-wash; color: $ok; }

  // section card
  &__psec {
    display: flex;
    flex-direction: column;
    gap: 12px;
    padding: 18px;
    border: 1px solid $line;
    border-radius: 16px;
    background: $card;
  }
  &__psec-hdr {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 2px;

    h3 {
      display: flex;
      align-items: center;
      gap: 8px;
      margin: 0;
      font-family: $display;
      font-size: 1.0769em;
      font-weight: 700;
      color: $ink;

      em {
        padding: 1px 8px;
        border: 1px solid $line;
        border-radius: 99px;
        background: $paper;
        font-family: $mono;
        font-style: normal;
        font-size: 0.7143em;
        font-weight: 700;
        color: $ink-3;
      }
    }
  }
  &__psec-hint { font-family: $mono; font-size: 0.7692em; color: $ink-3; text-align: right; }
  &__psec &__panel-stats { padding-top: 0; border-top: 0; }
  &__psec &__pm:first-child &__pm-head { padding-top: 2px; }
  &__psec &__pm:last-child &__pm-head { padding-bottom: 2px; }
  &__psec &__panel-item:first-child { padding-top: 2px; }
  &__psec &__panel-item:last-child { padding-bottom: 2px; }

  // judge cards: thin border, no glow
  &__panel &__jcard {
    border-width: 1px;
    border-radius: 10px;
    &:hover { box-shadow: none; }
    &--on { box-shadow: none; }
  }
  &__panel &__jcard-stats { border-top-color: $line-2; }

  &__frow {
    display: grid;
    grid-template-columns: 200px minmax(0, 1fr);
    gap: 28px;
    padding: 22px 0;
    border-bottom: 1px solid $line-2;

    &:first-child { padding-top: 0; }
    &:last-child { border-bottom: 0; padding-bottom: 0; }
  }

  &__frow-side {
    h3 { font-family: $display; font-size: 1.1538em; font-weight: 800; color: $ink; }
    p { margin-top: 4px; font-size: 1em; color: $ink-2; line-height: 1.45; }
    .ev__metrics-actions { margin-top: 10px; }
    .ev__frow-req { margin-top: 8px; font-weight: 700; color: $danger; }
    .ev__link:disabled { opacity: 0.5; cursor: not-allowed; text-decoration: none; }
  }

  &__frow-main { min-width: 0; display: flex; flex-direction: column; gap: 12px; }

  &__inline { display: flex; flex-wrap: wrap; align-items: center; gap: 12px; }
  &__inline-note { font-size: 1em; color: $ink-2; line-height: 1.45; }

  &__num {
    width: 88px;
    border: 1.5px solid $line;
    border-radius: 10px;
    padding: 9px 12px;
    font-family: $sans;
    font-size: 1.0769em;
    font-weight: 650;
    color: $ink;
    background: $card;
    transition: border-color 0.15s ease, box-shadow 0.15s ease;

    &:focus { outline: none; border-color: $signal; box-shadow: $ring; }
  }
  &__numfield {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 6px;

    label { font-size: 0.9231em; font-weight: 650; color: $ink; }
    .ev__num { width: 100%; }
  }
  &__inline &__numfield { flex: 0 0 120px; }

  &__formula {
    padding: 10px 12px;
    border-radius: 10px;
    background: $wash;
    font-size: 1em;
    color: $ink;
    b { font-weight: 800; }
  }

  &__sublabel {
    display: flex;
    align-items: center;
    gap: 14px;
    font-size: 0.9231em;
    font-weight: 650;
    color: $ink-2;
  }

  &__chips { flex: none; margin: 0; padding: 0; }

  &__jgrid { display: grid; grid-template-columns: repeat(auto-fill, minmax(270px, 1fr)); gap: 8px; }

  &__checkline {
    display: inline-flex;
    align-items: center;
    gap: 9px;
    padding: 0 0 10px;
    border: 0;
    background: transparent;
    font-family: $sans;
    font-size: 1em;
    font-weight: 650;
    color: $ink;
    cursor: pointer;
  }

  // ---- review -------------------------------------------------------------
  &__banner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
    padding: 18px 20px;
    border-radius: 14px;
    background: $wash;
  }
  &__banner-title { font-family: $display; font-size: 1.3846em; font-weight: 800; color: $ink; overflow-wrap: anywhere; }
  &__banner-sub { margin-top: 4px; font-size: 1em; color: $ink-2; }
  &__banner-stats {
    flex-shrink: 0;
    display: flex;
    gap: 28px;

    div { display: flex; flex-direction: column; gap: 2px; }
    span { font-size: 0.9231em; color: $ink-2; }
    b { font-family: $display; font-size: 1.6923em; font-weight: 800; line-height: 1.1; color: $ink; }
  }

  &__sechead {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 16px;
    margin: 24px 0 10px;

    h3 { font-family: $display; font-size: 1.1538em; font-weight: 800; color: $ink; }
    span { font-size: 1em; color: $ink-2; text-align: right; }
  }
  &__secnote { margin-top: 10px; font-size: 1em; color: $ink-2; }

  &__settings { border: 1px solid $line; border-radius: 12px; overflow: hidden; }
  &__settings-row {
    display: grid;
    grid-template-columns: 140px minmax(0, 1fr) auto;
    align-items: baseline;
    gap: 16px;
    padding: 14px 16px;
    border-bottom: 1px solid $line-2;

    &:last-child { border-bottom: 0; }
  }
  &__settings-k { font-size: 1em; color: $ink-2; }
  &__settings-v { font-size: 1em; font-weight: 700; color: $ink; line-height: 1.45; overflow-wrap: anywhere; }
}

// ===========================================================================
// Dataset preview slider (Change-2) — right-to-left panel opened from a
// Test Suite card's "Preview" button. Kept as top-level (non-&__) classes
// since it's an overlay outside the .ev tree, same pattern as .ev-toast.
// ===========================================================================
.ev-preview-overlay {
  // master scale control for this subtree — cascades to .ev-preview-panel
  // and its descendants below. See $ev-base-font above.
  font-size: $ev-base-font;

  @media (min-width: 1800px) {
    font-size: 1rem;
  }

  position: fixed;
  inset: 0;
  z-index: 70;
  background: rgba(10, 11, 15, 0.38);
  display: flex;
  justify-content: flex-end;
  animation: ev-fade-in 0.2s ease both;
}

.ev-preview-panel {
  width: min(440px, 100vw);
  height: 100%;
  background: $card;
  border-left: 1px solid $line;
  box-shadow: -20px 0 40px -16px rgba(0, 0, 0, 0.28);
  display: flex;
  flex-direction: column;
  min-height: 0;
  animation: ev-slide-in 0.28s cubic-bezier(0.22, 0.72, 0.16, 1) both;
}

.ev-preview-head {
  flex-shrink: 0;
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
  padding: 20px 20px 16px;
  border-bottom: 1px solid $line-2;
}

.ev-preview-head-main { min-width: 0; }

.ev-preview-eyebrow {
  @extend %micro;
  font-size: 0.7692em; color: $signal; } // 0.625rem / 0.8125rem

.ev-preview-title {
  margin-top: 6px;
  font-family: $display;
  font-size: 1.3077em; // 1.0625rem / 0.8125rem
  font-weight: 800;
  letter-spacing: -0.015em;
  color: $ink;
  line-height: 1.25;
  overflow-wrap: anywhere;
}

.ev-preview-close {
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  border: 1px solid $line;
  border-radius: 9px;
  background: $paper;
  color: $ink-2;
  cursor: pointer;
  transition: border-color 0.15s ease, color 0.15s ease, background 0.15s ease;

  &:hover { border-color: $ink-3; color: $ink; }
}

// ---- image lightbox (MinIO object-preview style) — a centered modal for
// viewing a question's input.images[], distinct from the slide-in
// .ev-preview-* panel it's launched from. ------------------------------
.ev-imgview-overlay {
  font-size: $ev-base-font;

  @media (min-width: 1800px) {
    font-size: 1rem;
  }

  position: fixed;
  inset: 0;
  z-index: 80;
  background: rgba(10, 11, 15, 0.62);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 32px;
  animation: ev-fade-in 0.18s ease both;
}

.ev-imgview-panel {
  width: min(720px, 100%);
  max-height: 100%;
  background: $ink-solid;
  border-radius: 16px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 30px 60px -20px rgba(0, 0, 0, 0.55);
  animation: ev-toast-in 0.22s cubic-bezier(0.22, 0.72, 0.16, 1) both;
}

.ev-imgview-head {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 12px 12px 16px;
  background: rgba(255, 255, 255, 0.04);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.ev-imgview-path {
  flex: 1;
  min-width: 0;
  display: flex;
  align-items: center;
  gap: 7px;
  font-family: $mono;
  font-size: 0.9231em; // 0.75rem / 0.8125rem
  font-weight: 600;
  color: #fff;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;

  svg { flex-shrink: 0; color: rgba(255, 255, 255, 0.55); }
}

.ev-imgview-count {
  flex-shrink: 0;
  font-family: $mono;
  font-size: 0.8462em; // 0.6875rem / 0.8125rem
  color: rgba(255, 255, 255, 0.55);
}

.ev-imgview-close {
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 8px;
  background: transparent;
  color: rgba(255, 255, 255, 0.75);
  cursor: pointer;
  transition: border-color 0.15s ease, color 0.15s ease, background 0.15s ease;

  &:hover { border-color: rgba(255, 255, 255, 0.4); color: #fff; background: rgba(255, 255, 255, 0.08); }
}

.ev-imgview-body {
  position: relative;
  min-height: 260px;
  max-height: calc(100vh - 180px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 16px;
  overflow: auto;
}

.ev-imgview-img {
  display: block;
  max-width: 100%;
  max-height: calc(100vh - 220px);
  border-radius: 6px;
  object-fit: contain;
}

.ev-imgview-status {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  color: rgba(255, 255, 255, 0.7);
  font-size: 0.9231em; // 0.75rem / 0.8125rem

  .ev__error { color: $danger; }
}

.ev-imgview-nav {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  z-index: 1;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 999px;
  background: rgba(0, 0, 0, 0.35);
  color: #fff;
  cursor: pointer;
  transition: border-color 0.15s ease, background 0.15s ease, opacity 0.15s ease;

  &:hover:not(:disabled) { border-color: rgba(255, 255, 255, 0.4); background: rgba(0, 0, 0, 0.55); }
  &:disabled { opacity: 0.3; cursor: not-allowed; }
}
.ev-imgview-nav--prev { left: 12px; }
.ev-imgview-nav--next { right: 12px; }

.ev-preview-controls {
  flex-shrink: 0;
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 14px;
  padding: 16px 20px;
  border-bottom: 1px solid $line-2;
  background: $paper;
}

.ev-preview-limit { min-width: 0; }

.ev-preview-limit-label {
  @extend %micro;
  font-size: 0.7692em; // 0.625rem / 0.8125rem
  color: $ink-2;
  display: block;
  margin-bottom: 8px;
}

.ev-preview-limit-range {
  font-family: $sans;
  letter-spacing: 0;
  text-transform: none;
  font-weight: 500;
  color: $ink-3;
}

.ev-preview-limit-controls {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.ev-preview-stepper-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border: 1.5px solid $line;
  border-radius: 8px;
  background: $card;
  color: $ink-2;
  cursor: pointer;
  transition: border-color 0.15s ease, color 0.15s ease;

  &:hover:not(:disabled) { border-color: $signal; color: $signal; }
  &:disabled { cursor: not-allowed; opacity: 0.4; }
}

.ev-preview-body {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  padding: 18px 20px 24px;
}

.ev-preview-skel-list,
.ev-preview-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.ev-preview-skel-card {
  display: flex;
  flex-direction: column;
  gap: 9px;
  padding: 14px 15px;
  border: 1px solid $line;
  border-radius: 12px;
  background: $paper;
}

.ev-preview-q {
  padding: 14px 15px;
  border: 1px solid $line;
  border-radius: 12px;
  background: $paper;
}

.ev-preview-q-head {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
}

.ev-preview-q-index {
  font-family: $mono;
  font-size: 0.8462em; // 0.6875rem / 0.8125rem
  font-weight: 700;
  color: $signal;
  background: $wash;
  border-radius: 6px;
  padding: 2px 7px;
}

.ev-preview-q-cat {
  font-family: $mono;
  font-size: 0.8077em; // 0.65625rem / 0.8125rem
  font-weight: 600;
  color: $ink-3;
  background: $card;
  border: 1px solid $line;
  border-radius: 6px;
  padding: 2px 7px;
}

.ev-preview-q-prompt {
  font-size: 1.0385em; // 0.84375rem / 0.8125rem
  color: $ink;
  line-height: 1.5;
}

.ev-preview-q-source {
  margin-top: 4px;
  font-size: 0.9231em; // 0.75rem / 0.8125rem
  color: $ink-2;
  line-height: 1.4;

  span {
    @extend %micro;
    font-size: 0.7308em; // 0.59375rem / 0.8125rem
    color: $ink-3;
    margin-right: 6px;
  }
}

// Thumbnail-style trigger buttons for a question's input.images[] — click
// opens the MinIO image lightbox (.ev-imgview-* below) for that image.
.ev-preview-q-images {
  margin-top: 9px;
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.ev-preview-q-image-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  max-width: 220px;
  padding: 5px 10px;
  border: 1px solid $line;
  border-radius: 8px;
  background: $card;
  color: $ink-2;
  font-family: $sans;
  font-size: 0.8462em; // 0.6875rem / 0.8125rem
  font-weight: 600;
  cursor: pointer;
  transition: border-color 0.15s ease, color 0.15s ease, background 0.15s ease;

  svg { flex-shrink: 0; color: $signal; }

  // Truncate a long filename rather than wrapping/overflowing the pill.
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;

  &:hover { border-color: $signal; color: $signal; background: $wash; }
}

.ev-preview-q-choices {
  margin-top: 9px;
  display: flex;
  flex-direction: column;
  gap: 5px;

  li {
    font-size: 0.9615em; // 0.78125rem / 0.8125rem
    color: $ink-2;
    padding: 6px 9px;
    border: 1px solid $line;
    border-radius: 8px;
    background: $card;
  }
}

.ev-preview-q-answer {
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px dashed $line-2;
  font-size: 1em; // 0.8125rem / 0.8125rem (base)
  font-weight: 600;
  color: $ok;

  span {
    @extend %micro;
    font-size: 0.7308em; // 0.59375rem / 0.8125rem
    color: $ink-3;
    margin-right: 7px;
  }

  // A second .ev-preview-q-answer block (e.g. Expected followed by
  // Reference) shouldn't repeat the divider directly under the first one.
  & + & {
    margin-top: 6px;
    padding-top: 0;
    border-top: 0;
  }
}

.ev-preview-q-meta {
  margin-top: 10px;
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.ev-preview-q-meta-item {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 0.8462em; // 0.6875rem / 0.8125rem
  color: $ink-2;
  background: $paper;
  border: 1px solid $line;
  border-radius: 6px;
  padding: 3px 8px;

  b {
    @extend %micro;
    font-size: 0.7692em; // 0.625rem / 0.8125rem
    color: $ink-3;
    font-weight: 700;
  }
}

@keyframes ev-fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}
@keyframes ev-slide-in {
  from { transform: translateX(100%); }
  to { transform: translateX(0); }
}

// ---- toast (fixed-dark chip, same reasoning as .ev__btn--primary) ---------
.ev-toast {
  // master scale control for this subtree — see $ev-base-font above
  font-size: $ev-base-font;

  @media (min-width: 1800px) {
    font-size: 1rem;
  }

  position: fixed;
  right: 24px;
  bottom: 24px;
  z-index: 60;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 18px 14px 14px;
  background: $ink-solid;
  color: #fff;
  border-radius: 14px;
  box-shadow: 0 20px 40px -16px rgba(0, 0, 0, 0.5);
  animation: ev-toast-in 0.32s cubic-bezier(0.22, 0.72, 0.16, 1) both;

  &__icon {
    width: 34px;
    height: 34px;
    border-radius: 9px;
    display: grid;
    place-items: center;
    background: rgba($ok, 0.2);
    color: $ink-solid-ok;
  }
  &__title { font-family: $display; font-weight: 700; font-size: 1.0385em; } // 0.84375rem / 0.8125rem
  &__sub { font-size: 0.9231em; color: rgba(255, 255, 255, 0.6); margin-top: 1px; } // 0.75rem / 0.8125rem
}

// ---- keyframes ------------------------------------------------------------
@keyframes ev-spin { to { transform: rotate(360deg); } }
@keyframes ev-shimmer {
  0% { background-position: 100% 50%; }
  100% { background-position: 0 50%; }
}
@keyframes ev-pulse {
  0%, 100% { box-shadow: 0 0 0 0 rgba(43, 43, 245, 0.5); }
  50% { box-shadow: 0 0 0 4px rgba(43, 43, 245, 0); }
}
@keyframes ev-mcard-pulse {
  0%, 100% { box-shadow: 0 0 0 0 rgba(43, 43, 245, 0.16); }
  50% { box-shadow: 0 0 0 5px rgba(43, 43, 245, 0); }
}
@keyframes ev-row-bar {
  0%, 100% { box-shadow: inset 3px 0 0 rgba(43, 43, 245, 0.25); }
  50% { box-shadow: inset 3px 0 0 rgba(43, 43, 245, 0.9); }
}
@keyframes ev-mcard-sheen {
  0% { background-position: 140% 0; }
  100% { background-position: -40% 0; }
}
@keyframes ev-rise {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: none; }
}
@keyframes ev-toast-in {
  from { opacity: 0; transform: translateY(12px) scale(0.98); }
  to { opacity: 1; transform: none; }
}

// ---- responsive -----------------------------------------------------------
@media (max-width: 1040px) {
  .ev__shell { grid-template-columns: 1fr; }
  .ev__manifest { display: none; }
  .ev__suite, .ev__metrics { grid-template-columns: 1fr; }
  .ev__samples-instruction-row { grid-template-columns: 1fr; }
  .ev__split, .ev__frow, .ev__choice-row, .ev__namegrid { grid-template-columns: 1fr; }
  .ev__hq-note { display: none; }
  // stacked: the side pane drops under the main column
  .ev__split > .ev__panel, .ev__suite > .ev__panel, .ev__suite > .ev__rail { border-left: 0; border-top: 1px solid $line; }
  .ev__lhead-stats { grid-auto-flow: row; grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .ev__lhead-progress-note { display: none; }
  .ev__asetup-grid { grid-template-columns: 1fr; }
  .ev__about-cols { grid-template-columns: 1fr; }
  .ev__about-col + .ev__about-col { border-left: 0; border-top: 1px solid $line; }
  .ev__hprev { position: static; }
  .ev__split { grid-template-rows: none; }
  .ev__frow { gap: 12px; }
  .ev__rail, .ev__judge { max-height: 15rem; }
}

@media (max-width: 640px) {
  .ev__header { padding: 20px 18px 16px; flex-direction: column; align-items: flex-start; gap: 10px; }
  .page { padding: 16px 14px 22px; }
  .ev__stage-head { padding: 18px 18px 15px; }
  .ev__stage-body { padding: 18px; }
  .ev__footer { padding: 14px 18px; }
  .ev__fw-grid, .ev__choice-grid { grid-template-columns: 1fr; }
  .ev__blocker { display: none; }
  .ev__banner { flex-direction: column; align-items: flex-start; }
  .ev__settings-row { grid-template-columns: minmax(0, 1fr) auto; }
  .ev__settings-k { grid-column: 1 / -1; }
  .ev__summary { grid-template-columns: 1fr; }
  .ev__hint { display: none; }
  .ev__name-input { font-size: 1.6923em; } // 1.375rem / 0.8125rem
  .ev__step-toolbar { flex-direction: column; align-items: stretch; }
  .ev__toolbar-search { max-width: none; }
  .ev-preview-panel { width: 100vw; }
  .ev-preview-controls { flex-direction: column; align-items: stretch; }
}

@media (prefers-reduced-motion: reduce) {
  .ev-preview-overlay, .ev-preview-panel { animation: none !important; }
  .ev__skel-block { animation: none !important; }
}

@media (prefers-reduced-motion: reduce) {
  .ev *, .ev-toast { animation: none !important; transition: none !important; }
}

// ===========================================================================
// Harness Metrics step (n_tasks, timeout, GET /harbor/metrics) and the
// Review step's scroll area. Same tokens as the rest of the wizard.
// ===========================================================================
.ev {
  &__hm { display: flex; flex-direction: column; gap: 16px; }
  &__hm-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; }
  &__hm-card {
    display: flex;
    flex-direction: column;
    gap: 14px;
    padding: 18px 20px;
    border: 1px solid $line;
    border-radius: 14px;
    background: $card;
    box-shadow: 0 1px 2px rgba($ink, 0.05);
  }
  &__hm-head { display: flex; align-items: flex-start; gap: 12px; }
  &__hm-icon {
    flex-shrink: 0;
    width: 34px;
    height: 34px;
    border-radius: 10px;
    display: grid;
    place-items: center;
    background: $wash;
    color: $signal;
  }
  &__hm-title { font-family: $display; font-size: 1.0769em; font-weight: 800; color: $ink; }
  &__hm-sub { margin-top: 2px; font-size: 0.9231em; color: $ink-2; line-height: 1.45; }
  &__hm-head-side {
    margin-left: auto;
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 0.9231em;
    color: $ink-2;
    white-space: nowrap;
    b { color: $ink; }
  }
  &__hm-value { display: flex; align-items: center; flex-wrap: wrap; gap: 10px; }
  &__hm-step {
    width: 36px;
    height: 36px;
    border-radius: 10px;
    border: 1.5px solid $line;
    background: $card;
    color: $ink-2;
    display: grid;
    place-items: center;
    cursor: pointer;
    transition: all 0.15s ease;
    &:hover:not(:disabled) { border-color: $ink-3; color: $ink; }
    &:disabled { opacity: 0.4; cursor: not-allowed; }
  }
  &__hm-input {
    width: 130px;
    height: 42px;
    padding: 0 12px;
    border: 1.5px solid $line;
    border-radius: 10px;
    background: $card;
    font-family: $display;
    font-size: 1.3846em;
    font-weight: 800;
    color: $ink;
    text-align: center;
    transition: border-color 0.15s ease, box-shadow 0.15s ease;
    &:focus { outline: none; border-color: $signal; box-shadow: 0 0 0 3px rgba($signal, 0.14); }
  }
  &__hm-of { font-size: 1em; color: $ink-2; b { color: $ink; font-weight: 700; } }
  &__hm-meter {
    height: 6px;
    border-radius: 999px;
    background: $line-2;
    overflow: hidden;
    i { display: block; height: 100%; border-radius: inherit; background: $signal; transition: width 0.2s ease; }
  }
  &__hm-presets { display: flex; flex-wrap: wrap; gap: 6px; }
  &__hm-preset {
    padding: 5px 12px;
    border: 1.5px solid $line;
    border-radius: 999px;
    background: $card;
    color: $ink-2;
    font-size: 0.8846em;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.15s ease;
    &:hover { border-color: $ink-3; color: $ink; }
    &--on, &--on:hover { border-color: $signal; background: $wash; color: $signal; }
  }
  &__hm-err { font-size: 0.9231em; font-weight: 600; color: $danger; }
  &__hm-metrics { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 10px; }
  &__hm-metric {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    padding: 14px;
    border: 1.5px solid $line;
    border-radius: 12px;
    background: $card;
    font: inherit;
    text-align: left;
    cursor: pointer;
    transition: all 0.15s ease;
    &:hover { border-color: $ink-3; }
    &--on, &--on:hover { border-color: $signal; background: $wash; }
    &--locked { cursor: default; }
  }
  &__hm-check {
    flex-shrink: 0;
    width: 18px;
    height: 18px;
    margin-top: 1px;
    border-radius: 5px;
    border: 1.5px solid $ink-3;
    background: $card;
    display: grid;
    place-items: center;
    color: transparent;
    transition: all 0.14s ease;
    &--on { background: $signal; border-color: $signal; color: #fff; }
  }
  &__hm-metric-name {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px;
    font-size: 1em;
    font-weight: 700;
    color: $ink;
  }
  &__hm-metric-desc { display: block; margin-top: 4px; font-size: 0.8846em; color: $ink-2; line-height: 1.45; }
  &__hm-badge {
    padding: 2px 8px;
    border-radius: 999px;
    background: rgba($signal, 0.12);
    color: $signal;
    font-size: 0.7692em;
    font-weight: 700;
    letter-spacing: 0.02em;
  }

  @media (max-width: 1100px) {
    &__hm-grid { grid-template-columns: minmax(0, 1fr); }
  }

  // Review step: the stage body has a fixed height, so the review content
  // scrolls inside it when the settings list is long.
  &__review-scroll {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
    padding-right: 8px;
    padding-bottom: 8px;
  }
}

// ===========================================================================
// Test Suite cards: keep the footer (Questions / Categories / Preview) inside
// the card at every width. The grid never asks for a column wider than its
// container, the card can shrink, and the footer wraps so Preview drops to
// its own line (still right-aligned) instead of overflowing.
// ===========================================================================
.ev {
  &__slist { grid-template-columns: repeat(auto-fill, minmax(min(264px, 100%), 1fr)); }
  &__srow { min-width: 0; }
  &__srow-side {
    flex-wrap: wrap;
    row-gap: 10px;
    column-gap: 17px;
    min-width: 0;

    .ev__stat { min-width: 0; }
  }
  &__srow-preview {
    flex-shrink: 0;
    white-space: nowrap;
  }
}


































//index.ts
// ---------- Auth ----------
export interface SsoLoginRequest {
  token: string;
  data: string;
}
export interface SsoLoginResult {
  token: string;
  username: string;
  email: string;
  language: string;
  profile_name: string;
}
export interface SsoLoginResponse {
  status: string;
  message: string;
  result: SsoLoginResult;
}

// ---------- Providers ----------
export interface Provider {
  id: string;
  name: string;
  description: string;
  logo_url: string | null;
  base_url: string | null;
  url_template: string | null;
  model_count: number;
  status: 'connected' | 'not_connected' | string;
}
export interface ConnectProviderRequest {
  api_key: string;
}
export interface ConnectProviderResponse {
  status: 'connected';
  provider_id: string;
  models_synced: number;
}
export interface DisconnectProviderResponse {
  status: 'disconnected';
  provider_id: string;
}

// ---------- Models ----------
export interface Model {
  id: string;
  name: string;
  provider_id: string;
  category: string;
  capabilities: string[];
  context_window: number;
  input_price: number | null;
  output_price: number | null;
  accuracy_score: number | null;
  agent_score: number | null;
  is_active: boolean;
  base_url: string | null;
}
export interface CustomModelRequest {
  base_url: string;
  category: string;
  api_key: string;
  model_id: string;
  name: string;
  context_window: number;
  description: string;
}

// ---------- Benchmarks ----------
export interface BenchmarkTask {
  name: string;
  value: string;
}
export interface Benchmark {
  name: string;
  description: string;
  // ⚠️ Not always present on the real API response — normalized to [] at the
  // fetch boundary (benchmarksApi.list), so consumers can trust these are
  // always arrays. See spec §5 "Known data-contract gap".
  tasks: BenchmarkTask[];
  task_count: number;
  required_capabilities: string[];
  huggingface_dataset: string;
  type: string;
}
export interface BenchmarksResponse {
  benchmarks: Benchmark[];
  total: number;
}

// ---------- Datasets (Test Suite step) ----------
// `dataset_type` distinguishes the built-in DeepEval suites from datasets a
// user uploaded themselves. Both are shown in the Test Suite grid; only
// 'custom' gets the "Custom" tag, and both are filterable via the
// All / Custom / Deepeval chip group in the step header (spec: Test Suite
// Change-1).
export type DatasetType = 'custom' | 'deepeval' | string;

export interface Dataset {
  id: string;
  name: string;
  description?: string;
  category: string;
  eval_type: string;
  dataset_type: DatasetType;
  question_count: number;
  dataset_categories: string[];
  // When true, this dataset's questions include images (MinIO object keys
  // under input.images[] — see DatasetPreviewQuestion below). Selecting
  // such a dataset triggers a POST /models/check-multimodal pre-flight
  // check (every selected model + the judge model) before the evaluation
  // is created — see NewEvaluation.tsx `launch`. Optional/absent on
  // datasets that predate this field, treated the same as false.
  has_images?: boolean;
  // Document-agent harness only — which scorecard use case this suite covers
  // ('Tool Calling' | 'Document reading' | 'Spreadsheet editing' |
  // 'Document editing'). Drives the use-case filter chips in the Test Suite
  // step. Absent on every non-harness dataset.
  use_case?: string;
  // Document-agent harness only — how the suite is scored (display text).
  scoring?: string;
  // Document-agent harness only — name used for
  // GET /harbour/datasets/{name}/categories (BFCL v4 -> 'bfcl'). When set,
  // dataset_categories / question_count are loaded from that endpoint once
  // the suite is selected.
  harbour_dataset_name?: string;
}
export interface DatasetsResponse {
  datasets: Dataset[];
}

// GET /datasets/{id}/preview?limit={limit}&offset={offset} — paginated,
// 20 per page by default. Powers the right-to-left preview slider on each
// dataset card.
//
// Two response shapes are both observed in practice for `input`/`expected`
// (and whether `choices`/`metadata`/`subgroup` are present at all depends
// on the dataset), so every field below is optional except `id` — the UI
// renders whichever subset actually shows up rather than assuming one
// fixed shape:
//   Shape A (e.g. multiple-choice): input.prompt, expected.answer, choices
//   Shape B (e.g. RAG/retrieval):   input.question/source/type,
//                                   expected.answer/doc_id/section_id,
//                                   metadata, subgroup
//   Shape C (e.g. vision/multimodal): input.prompt, input.images (MinIO
//                                   object keys — see evaluationsApi.
//                                   getImageBlobUrl and NewEvaluation.tsx's
//                                   image lightbox), input.language
export interface DatasetPreviewQuestion {
  id: string;
  input?: {
    prompt?: string;
    question?: string;
    source?: string;
    type?: string;
    // MinIO object keys (e.g. "datasets/ds-001/images/image1.jpg"), not
    // usable directly as <img src> — resolve each one to a blob URL via
    // evaluationsApi.getImageBlobUrl (POST /datasets/image) first.
    images?: string[];
    language?: string;
    [key: string]: unknown;
  };
  expected?: {
    answer?: string;
    doc_id?: string;
    section_id?: number;
    [key: string]: unknown;
  };
  metadata?: Record<string, unknown>;
  category?: string;
  subgroup?: string;
  choices?: string[];
  // Seen alongside the Shape C vision payload — a free-text tag, not to be
  // confused with input.type.
  question_type?: string;
}
export interface DatasetPreviewResponse {
  dataset_id: string;
  questions: DatasetPreviewQuestion[];
}

// ---------- Metrics ----------
// GET /metrics?eval_type={type}
export interface CustomMetric {
  id: string;
  name: string;
  metrics_type: string;
  // When true, this specific custom metric needs a judge model to grade
  // it — surfaced as a small indicator on its chip. Doesn't gate whether
  // the Judge Model picker itself shows (that's now always shown/mandatory
  // regardless of metric selection — see NewEvaluation.tsx).
  required_judge: boolean;
  eval_types: string[];
  description: string;
}
export interface MetricsResponse {
  eval_type: string;
  all_metrics: string[];
  custom: CustomMetric[];
}

// ---------- Evaluations: create/start ----------
// Per-model retry/timeout config, set in the Models step. max_retries: 1–30.
// timeout: 60–900 (seconds). Also reused verbatim inside judge_config below.
export interface ModelRetryConfig {
  max_retries: number;
  timeout: number;
}
export interface JudgeConfig extends ModelRetryConfig {
  model_id: string;
  base_url: string;
  // NOTE: populated with the judge model's own id, not a real credential —
  // the Judge API Key field was removed from the UI entirely (spec §1.4).
  api_key: string;
}
export interface CreateEvaluationRequest {
  name: string;
  description?: string;
  eval_type: 'model' | 'agent' | 'rag' | string;
  dataset_id: string;
  benchmark?: string;
  // For eval_type 'rag': holds only the selected LLM model id(s) — the
  // Embedding and Reranker selections (each exactly one, enforced in the
  // Models step) go in the two fields below instead, not in this array.
  // For 'model'/'agent': every selected model, as before.
  model_ids: string[];
  // RAG-only — the Models step's single-select Embedding/Reranker
  // columns. Always present together when eval_type is 'rag'; omitted
  // entirely for 'model'/'agent'.
  embedding_model_id?: string;
  reranker_model_id?: string;
  // The Models step lets the user apply retry/timeout either the same way
  // to every selected model, or individually per model — exactly one of
  // these two shapes is sent, never both:
  //   "Apply to all" -> top-level max_retries/timeout, no model_retry_config
  //   "Individually"  -> model_retry_config (one entry per id in model_ids),
  //                       no top-level max_retries/timeout
  max_retries?: number;
  timeout?: number;
  model_retry_config?: Record<string, ModelRetryConfig>;
  metrics_config?: Record<string, unknown>;
  selected_metrics: string[];
  // The subset of selected_metrics that are custom metrics (their `id`s,
  // as opposed to the plain name strings used for built-in metrics) —
  // selected_metrics itself still contains both mixed together (see
  // NewEvaluation.tsx draft.metrics), this is purely additive so the
  // backend can tell which entries are custom. Omitted when no custom
  // metric is selected.
  selected_metric_ids?: string[];
  dataset_limit?: number;
  // null when the wizard's Run Samples is set to "Full" — the backend
  // treats a null run_samples as "use the whole dataset" for this endpoint
  // (POST /evaluations), distinct from the agent-benchmark endpoints below
  // which use 0 for the same "full" concept.
  run_samples: number | null;
  selected_category?: string[];
  judge_config?: JudgeConfig;
  // RAG-only — how many retrieved documents/chunks to consider per query.
  // Test Suite step shows this input only when draft.type === 'rag'
  // (default 5, 1–50); omitted entirely for Model/Agent.
  top_k?: number;
  // Free-text evaluation instruction — optional. Either typed by the user
  // directly or pre-filled via POST /evaluations/generate-instruction and
  // then edited. See GenerateInstructionRequest/Response below.
  instruction?: string;
  // Model and RAG — Metrics step's "Retest on Wrong" control. Always sent
  // for eval_type 'model'/'rag'; retest_max_rounds/retest_verify_metric
  // are only included when retest_on_wrong is true.
  retest_on_wrong?: boolean;
  retest_max_rounds?: number;
  retest_verify_metric?: string;
}
export interface CreateEvaluationResponse {
  id?: string;
  evaluation_id?: string;
  [key: string]: unknown;
}

// POST /evaluations/generate-instruction — Metrics step's "Generate
// Instruction" button. `questions` is built from a 5-question dataset
// preview (see NewEvaluation.tsx `generateInstruction`), reusing the same
// `input`/`expected` shapes as DatasetPreviewQuestion.
export interface GenerateInstructionQuestion {
  input?: DatasetPreviewQuestion['input'];
  expected?: DatasetPreviewQuestion['expected'];
}
export interface GenerateInstructionRequest {
  model_id: string;
  eval_type: string;
  questions: GenerateInstructionQuestion[];
}
export interface GenerateInstructionResponse {
  instruction: string;
}

// ---------- Evaluations: agent-benchmark launch ----------
// draft.type === 'agent'. Which request shape is sent depends on whether
// an agent framework was chosen in Step 2 (see NewEvaluation.tsx `launch`):
//   no framework  -> POST /agent-benchmark/run       (AgentBenchmarkRunRequest)
//   framework set -> POST /agent-benchmark/run-multi (AgentBenchmarkRunMultiRequest)
export interface AgentBenchmarkRunRequest {
  dataset_id: string;
  model_ids: string[];
  evaluation_name: string;
  run_samples: number;
  // Same retry/timeout shape as CreateEvaluationRequest — exactly one of
  // the two is sent, matching the Models step's "Apply to all" /
  // "Individually" toggle. See NewEvaluation.tsx `launch`.
  max_retries?: number;
  timeout?: number;
  model_retry_config?: Record<string, ModelRetryConfig>;
}
export interface AgentBenchmarkRunMultiRequest {
  dataset_id: string;
  model_ids: string[];
  evaluation_name: string;
  selected_metrics: string[];
  // Same as CreateEvaluationRequest.selected_metric_ids — the subset of
  // selected_metrics that are custom metric ids. Omitted when none selected.
  selected_metric_ids?: string[];
  selected_categories: string[];
  run_samples: number;
  // Same retry/timeout shape as CreateEvaluationRequest — exactly one of
  // the two is sent, matching the Models step's "Apply to all" /
  // "Individually" toggle. See NewEvaluation.tsx `launch`.
  max_retries?: number;
  timeout?: number;
  model_retry_config?: Record<string, ModelRetryConfig>;
  // Same as CreateEvaluationRequest's Retest on Wrong control — always
  // sent for this endpoint (an agent framework is selected, so metrics
  // config applies); retest_max_rounds/retest_verify_metric only included
  // when retest_on_wrong is true. See NewEvaluation.tsx `launch`.
  retest_on_wrong?: boolean;
  retest_max_rounds?: number;
  retest_verify_metric?: string;
}

// ---------- Evaluations: document-agent harness launch ----------
// draft.type === 'agent' && draft.agentHarness. One harness, one adapter per
// agent (Hermes / Co-Work), every task in a clean sandbox, traces stored for
// replay. Launched with POST /evaluations (HarnessCreateEvaluationRequest below).
export type HarnessAdapterId = 'hermes' | 'cowork';

// GET /harbour/datasets/{dataset_name}/categories
export interface HarbourDatasetCategory {
  name: string;
  n_tasks: number;
}
export interface HarbourDatasetCategoriesResponse {
  dataset: string;
  version: string;
  n_tasks: number;
  n_categories: number;
  categories: HarbourDatasetCategory[];
}

export interface HarnessSettings {
  max_steps: number; // 1–100, default 30
  task_timeout: number; // seconds, 60–900, default 300
  save_traces: boolean; // keep every run in the trace store, default true
}

// POST /evaluations — harness evaluation (draft.type === 'agent' &&
// draft.agentHarness). Most harbor_config values are hardcoded for now
// (see NewEvaluation.tsx `launch`); task_names are the BFCL categories
// ticked on the Test Suite step, n_tasks and timeout come from the Metrics step.
// GET /harbor/metrics — metrics offered on the harness Metrics step.
export interface HarborMetric {
  name: string;
  display_name: string;
  always_computed: boolean;
  description: string;
}
export interface HarborMetricsResponse {
  metrics: HarborMetric[];
}

export interface HarborConfig {
  dataset_source: 'registry';
  registry_dataset: string; // 'bfcl'
  registry_version: string; // '1.0'
  task_names: string[];
  n_tasks: number;
  agent: string; // 'hermes'
  n_concurrent_trails: number; // 4 (spelled as the backend contract gives it)
  dimensions: string[]; // names of the metrics picked on the Metrics step (GET /harbor/metrics)
  timeout: number; // seconds, default 7200
}
// Every top-level field is always sent, with the fixed values shown in
// NewEvaluation.tsx `launch` (field names exactly as agreed with the backend).
export interface HarnessCreateEvaluationRequest {
  name: string;
  description: string | null;
  eval_type: 'harness';
  dataset_id: string | null;
  datasets_config: unknown[];
  benchmark: string | null;
  model_ids: string[];
  selected_metrics: string[];
  selected_metrics_ids: string[];
  run_samples: number | null;
  selected_category: string[];
  instruction: string | null;
  max_retries: number;
  timeout: number;
  model_retry_config: Record<string, ModelRetryConfig> | null;
  retest_on_wrong: boolean;
  retest_max_round: number;
  retest_verify_metric: string | null;
  harbor_config: HarborConfig;
}
// Kept as an alias so store/slices/evaluationsSlice.ts (runAgentHarness
// thunk) compiles unchanged.
export type AgentHarnessRunRequest = HarnessCreateEvaluationRequest;

// ---------- Evaluations: list (History) ----------
export type EvaluationStatusValue = 'pending' | 'running' | 'completed' | 'failed' | 'canceled';

// Nested summary of the report generated for this evaluation, if any.
// Only present once the backend has created a report row for the eval —
// absent/undefined while the eval is still pending/running with no report yet.
export interface EvaluationReportSummary {
  report_id: string;
  title: string;
  status: string;
  created_at: string;
}

export interface EvaluationListItem {
  id: string;
  name: string;
  description: string;
  eval_type: string;
  dataset_id: string;
  datasets_config: { dataset_id: string }[];
  benchmark: string;
  model_ids: string[];
  selected_metrics: string[];
  run_samples: number;
  selected_category: string[];
  status: EvaluationStatusValue;
  progress: number;
  total_questions: number;
  top_model: string | null;
  top_score: number | null;
  created_at: string;
  started_at: string | null;
  completed_at: string | null;
  // Present once a report has been generated for this evaluation (spec: new
  // "download from History" requirement). When `report.report_id` is set,
  // History should offer the same download options as the Reports page.
  report?: EvaluationReportSummary | null;
}
export interface EvaluationsListResponse {
  evaluations: EvaluationListItem[];
}

// ---------- Evaluations: results ----------
export interface TestDetail {
  task: string;
  input: string;
  expected_output: string;
  actual_output: string;
  passed: boolean;
}
export interface ModelResult {
  model_id: string;
  provider: string | null;
  rank: number;
  score: number;
  accuracy: number;
  passed_tests: number;
  failed_tests: number;
  // Normalized from the API's `total_test` (singular) at the fetch boundary
  // (evaluationsApi.results) — see benchmarksApi.list for the same pattern.
  total_tests: number;
  metric_scores: Record<string, number>;
  details: TestDetail[];
}
export interface EvaluationResultsResponse {
  evaluation_id: string;
  name: string;
  eval_type: string;
  dataset_id: string;
  benchmark: string;
  model_ids: string[];
  selected_metrics: string[];
  status: EvaluationStatusValue;
  total_questions: number;
  top_model: string;
  top_score: number;
  started_at: string | null;
  results: ModelResult[];
}

// UI-only draft built up across the wizard's 7 steps (spec §6).
export interface EvaluationDraft {
  name: string;
  type: 'model' | 'agent' | 'rag' | null;
  providers: string[];
  models: string[];
  // How the Models step's max_retries/timeout are applied: 'all' sends one
  // shared value for every selected model (top-level max_retries/timeout
  // on the request); 'individual' sends model_retry_config, one entry per
  // model. retryConfigAll is only meaningful in 'all' mode; modelRetryConfig
  // entries are still kept in sync with `models` regardless of mode, so
  // switching modes never loses previously-entered per-model values.
  retryConfigMode: 'all' | 'individual'; // default 'individual'
  retryConfigAll: ModelRetryConfig; // default { max_retries: 1, timeout: 60 }
  modelRetryConfig: Record<string, ModelRetryConfig>;
  dataset: string | null;
  subgroup: string[];
  // 'custom': runSamples is a user-entered count, sent as-is.
  // 'full': the whole dataset is used — runSamples is sent as 0 regardless
  // of the last custom value entered (see NewEvaluation.tsx `launch`).
  runSamplesMode: 'custom' | 'full'; // default 'custom'
  runSamples: number; // default 10 — only meaningful when runSamplesMode === 'custom'
  metrics: string[];
  judgeModelId: string | null;
  // judgeApiKey intentionally omitted — no longer collected (spec §1.4)
  agentFramework: string | null;
  // RAG-only — see CreateEvaluationRequest.top_k. Only meaningful (and
  // only shown in the UI) when type === 'rag'.
  topK: number; // default 5, 1–50
  // Optional free-text evaluation instruction (Metrics step). Either
  // typed directly or pre-filled via the "Generate Instruction" button
  // and then edited — always editable either way.
  instruction: string; // default ''
  // Model-only (Metrics step) — retest a wrong answer against the judge up
  // to retestMaxRounds times, using retestVerifyMetric (a single built-in
  // metric name) to decide pass/fail on each retest. retestMaxRounds/
  // retestVerifyMetric are only meaningful — and only shown in the UI —
  // when retestOnWrong is true.
  retestOnWrong: boolean; // default false
  retestMaxRounds: number; // default 3, 1–30
  retestVerifyMetric: string | null; // default null
  // Agent-only. false = Standard (benchmark / Hermes framework flows,
  // unchanged); true = Document-agent harness (this file's harness types).
  // Mutually exclusive with agentFramework.
  agentHarness: boolean; // default false
  harnessAgents: HarnessAdapterId[]; // agents to compare, default []
  harnessSuiteIds: string[]; // multi-select Test Suite, default []
  harnessSettings: HarnessSettings;
}




































//History.tsx
import { useEffect, useMemo, useRef, useState } from 'react';
import { useSearchParams, useNavigate } from 'react-router-dom';
import {
  Search, Sparkles, Bot, Layers, Loader2, Download, ListTree, CheckCircle2, XCircle,
  Award, ListChecks, Clock, History as HistoryIcon, SlidersHorizontal, CalendarDays, X, PlaySquare,
  StopCircle, AlertTriangle, Trash2, ChevronLeft, ChevronRight,
} from 'lucide-react';
import { useAppDispatch, useAppSelector } from '../../hooks/redux';
import {
  fetchEvaluations, fetchEvaluationResults, cancelEvaluation, deleteEvaluation, fetchEvaluationProgress,
} from '../../store/slices/evaluationsSlice';
import { downloadReport } from '../../store/slices/reportsSlice';
import type { ReportDownloadFormat } from '../../api/endpoints/reports';
import type { EvaluationListItem, EvaluationStatusValue, ModelResult, TestDetail } from '../../types';
import { SkeletonListRows } from '../common/Skeleton';
// Harness evaluations (eval_type 'harness'): HarnessScorecard renders their
// detail view from GET /harbor/runs/{id}.
import HarnessScorecard from './HarnessScorecard';
import { formatDate, parseApiDate } from '../../utils/formatDate';
import styles from './History.module.scss';

const TYPE_ICON: Record<string, typeof Sparkles> = { model: Sparkles, agent: Bot, rag: Layers, agent_harness: Bot, harness: Bot };
const TYPE_LABEL: Record<string, string> = {
  model: 'AI Model',
  agent: 'Agent',
  rag: 'RAG',
  agent_harness: 'Agent harness',
  harness: 'Agent harness',
};

// Document-agent harness runs get their own detail view (HarnessScorecard)
// instead of the per-model results table, and never go through
// GET /evaluations/{id}/results. GET /evaluations returns them with
// eval_type 'harness' (the scorecard is loaded from GET /harbor/runs/{id},
// see api/endpoints/harnessResults.ts); 'agent_harness' is accepted too.
const HARNESS_EVAL_TYPES = ['harness', 'agent_harness'];
const isHarnessEval = (e: { eval_type: string } | null | undefined) =>
  Boolean(e && HARNESS_EVAL_TYPES.includes(e.eval_type));

// Shown in place of the per-model results table whenever there's nothing to
// show there yet — either because the evaluation hasn't finished (results
// fetched for every status now, not just 'completed'), or because a fetch
// for a not-yet-completed run came back empty/errored.
const RESULTS_PLACEHOLDER: Partial<Record<EvaluationStatusValue, string>> = {
  running: 'This evaluation is still running — results will appear once it completes.',
  pending: "This evaluation hasn't started yet.",
  failed: 'This evaluation failed to complete.',
  canceled: 'This evaluation was canceled.',
  completed: 'No results available.',
};

// Mirrors Reports.tsx — same base four formats, same download endpoint.
// HTML is agent-only (appended at render time — see the detail header
// download buttons below) since it's not a meaningful export for
// model/RAG evaluations.
const DOWNLOAD_OPTIONS: { format: ReportDownloadFormat; label: string }[] = [
  { format: 'json', label: 'JSON' },
  { format: 'csv', label: 'CSV' },
  { format: 'csv_detailed', label: 'CSV (Detailed)' },
  { format: 'pdf', label: 'PDF' },
];
const HTML_DOWNLOAD_OPTION: { format: ReportDownloadFormat; label: string } = { format: 'html', label: 'HTML' };

const PAGE_SIZE_OPTIONS = [20, 30, 40, 50];

// Maps a raw status to the module status-pill variant suffix.
function statusVariant(status: EvaluationStatusValue): string {
  switch (status) {
    case 'completed': return 'completed';
    case 'running': return 'running';
    case 'pending': return 'pending';
    case 'failed': return 'failed';
    case 'canceled': return 'canceled';
    default: return 'pending';
  }
}

function withinDateRange(iso: string | null | undefined, range: string): boolean {
  if (range === 'all') return true;
  if (!iso) return false;
  const parsed = parseApiDate(iso);
  if (!parsed) return false;
  const time = parsed.getTime();
  const days = range === '7' ? 7 : 30;
  const cutoff = Date.now() - days * 86400000;
  return time >= cutoff;
}

// Dates are formatted by the shared helper in utils/formatDate.ts
// (timestamps without a timezone are read as UTC).

export default function History() {
  const dispatch = useAppDispatch();
  const navigate = useNavigate();
  const [searchParams, setSearchParams] = useSearchParams();
  const selectedId = searchParams.get('id');

  const { list: rawList, total, listStatus, listError, resultsByEvalId, resultsStatusByEvalId, resultsErrorByEvalId } = useAppSelector((s) => s.evaluations);
  const serverList = rawList || [];
  const models = useAppSelector((s) => s.models.items) || [];
  const providers = useAppSelector((s) => s.providers.items) || [];
  const downloadingId = useAppSelector((s) => s.reports.downloadingId);
  const cancelingId = useAppSelector((s) => s.evaluations.cancelingId);
  const deletingId = useAppSelector((s) => s.evaluations.deletingId);
  const progressByEvalId = useAppSelector((s) => s.evaluations.progressByEvalId);

  const [search, setSearch] = useState('');
  const [typeFilter, setTypeFilter] = useState('All');
  const [dateFilter, setDateFilter] = useState('all');
  const [statusFilter, setStatusFilter] = useState('All');
  const [activeFilter, setActiveFilter] = useState<'search' | 'type' | 'date' | 'status' | null>(null);
  const [detailsModel, setDetailsModel] = useState<ModelResult | null>(null);
  // Which metric the drawer's test list is scoped to — null means "no
  // metric breakdown for this model, show every test case" (the fallback
  // row). Set alongside detailsModel by openDrawer below.
  const [detailsMetric, setDetailsMetric] = useState<string | null>(null);
  // Row + action awaiting "are you sure?" confirmation before calling the
  // cancel/delete API — one dialog handles both.
  const [confirmTarget, setConfirmTarget] = useState<{ evaluation: EvaluationListItem; action: 'cancel' | 'delete' } | null>(null);
  const searchInputRef = useRef<HTMLInputElement>(null);

  // typeFilter/statusFilter are now server-side (query params on GET
  // /evaluations), so changing either means a genuinely different result
  // set — jump back to page 1 rather than potentially landing on an
  // out-of-range page for the new filter.
  const changeTypeFilter = (value: string) => {
    setTypeFilter(value);
    setPage(1);
  };
  const changeStatusFilter = (value: string) => {
    setStatusFilter(value);
    setPage(1);
  };

  const toggleFilter = (key: 'search' | 'type' | 'date' | 'status') => {
    setActiveFilter((prev) => (prev === key ? null : key));
  };

  useEffect(() => {
    if (activeFilter === 'search') searchInputRef.current?.focus();
  }, [activeFilter]);

  const DATE_LABEL: Record<string, string> = { all: 'All time', '30': 'Last 30 days', '7': 'Last 7 days' };
  const STATUS_LABEL: Record<string, string> = {
    All: 'All',
    completed: 'Completed',
    running: 'Running',
    pending: 'Pending',
    failed: 'Failed',
  };

  // Local page/page-size state drives the server request — Redux's `page`/
  // `pageSize` (set above) just echo back whatever the most recent fetch
  // actually requested, once it resolves.
  const [pageState, setPage] = useState(1);
  const [pageSizeState, setPageSizeState] = useState(20);
  const changePageSize = (value: number) => {
    setPageSizeState(value);
    setPage(1);
  };

  // Harness runs arrive from GET /evaluations like any other row.
  const list = serverList;

  // Initial load + refetch on page/page-size/filter change, plus a silent
  // 10s background poll of whatever's currently being viewed (spec §2.4) —
  // the poll never disrupts the loading/error UI over data already on
  // screen (see fetchEvaluations.pending in the slice).
  //
  // After each fetch resolves, kick off a progress poll (GET
  // /evaluations/{id}/status) for every row that came back 'running' —
  // that's the only status this endpoint is meaningful for, so it's never
  // called for anything else.
  useEffect(() => {
    const loadList = async (silent: boolean) => {
      const result = await dispatch(
        fetchEvaluations({ page: pageState, pageSize: pageSizeState, status: statusFilter, evalType: typeFilter, silent })
      );
      if (fetchEvaluations.fulfilled.match(result)) {
        result.payload.evaluations
          .filter((e) => e.status === 'running')
          .forEach((e) => dispatch(fetchEvaluationProgress(e.id)));
      }
    };
    loadList(false);
    const interval = setInterval(() => loadList(true), 10000);
    return () => clearInterval(interval);
  }, [dispatch, pageState, pageSizeState, statusFilter, typeFilter]);

  const totalPages = Math.max(1, Math.ceil(total / pageSizeState));
  const rangeStart = total === 0 ? 0 : (pageState - 1) * pageSizeState + 1;
  const rangeEnd = Math.min(pageState * pageSizeState, total);

  // search/date remain client-side, applied only to the current page's rows
  // — the API doesn't take a search or date-range param yet. type/status
  // are now handled server-side (see the fetch effect above) rather than
  // filtered here.
  const filtered = useMemo(() => {
    return list.filter((e) => {
      if (search && !(e.name || '').toLowerCase().includes(search.toLowerCase())) return false;
      if (!withinDateRange(e.created_at, dateFilter)) return false;
      return true;
    });
  }, [list, search, dateFilter]);

  const selected = list.find((e) => e.id === selectedId) || filtered[0] || null;

  // Handles the initial/default selection (mount, or URL navigation to an
  // id we haven't fetched yet). Explicit row clicks trigger their own fetch
  // in selectRow below regardless of cache, so this only needs to cover the
  // "selection changed without a click" case — hence the cache guard stays
  // here, but not in selectRow.
  //
  // Fetched for every status now, not just 'completed' — a pending/failed/
  // canceled evaluation still has a run configuration (dataset, benchmark,
  // metrics tested, metrics_config) worth showing even with no per-model
  // results yet. The render below falls back gracefully when `results` is
  // empty/absent for a given status.
  useEffect(() => {
    if (selected && !isHarnessEval(selected) && !resultsByEvalId[selected.id]) {
      dispatch(fetchEvaluationResults(selected.id));
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [selected?.id]);

  // When the selected evaluation's status changes while it stays selected
  // (e.g. running -> completed or failed, picked up by the 10s list poll),
  // reload its details so the panel shows the final result or the failure
  // without a re-click. Harness runs reload their scorecard via reloadKey.
  const [harnessReloadKey, setHarnessReloadKey] = useState(0);
  const lastSelectedRef = useRef<{ id: string | null; status: string | null }>({ id: null, status: null });
  useEffect(() => {
    const prev = lastSelectedRef.current;
    const id = selected?.id ?? null;
    const status = selected?.status ?? null;
    lastSelectedRef.current = { id, status };
    if (!selected || prev.id !== id || prev.status === null || prev.status === status) return;
    if (isHarnessEval(selected)) setHarnessReloadKey((k) => k + 1);
    else dispatch(fetchEvaluationResults(selected.id));
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [selected?.id, selected?.status]);

  // Re-fetches on every click, including re-clicking the already-selected
  // row — results can change server-side (e.g. a report finishing after the
  // eval completed), so cached data shouldn't block a manual refresh.
  const selectRow = (id: string) => {
    const clicked = list.find((e) => e.id === id);
    // Running evaluations aren't selectable — there's nothing to show yet
    // (no results, no report), and the "Stop evaluation" button is the only
    // interactive element on that card. Same for a card mid-delete.
    if (clicked && (clicked.status === 'running' || deletingId === clicked.id)) return;
    setSearchParams({ id });
    setDetailsModel(null);
    // Harness runs load their own scorecard (HarnessScorecard) instead.
    if (clicked && !isHarnessEval(clicked)) {
      dispatch(fetchEvaluationResults(id));
    }
  };

  // Drives the delete animation: the row pulses (red border + sheen) while
  // the API call is in flight, then — once it actually succeeds — collapses
  // and fades out over ~320ms instead of disappearing the instant Redux
  // removes it from `list`. We keep a stashed copy of the row (plus its
  // original position) so it can keep rendering through both phases even
  // after the real data is already gone from the store.
  const [deleteAnim, setDeleteAnim] = useState<{ item: EvaluationListItem; index: number; exiting: boolean } | null>(null);
  const DELETE_EXIT_MS = 320;

  // Confirm-and-act flow shared by the "Stop" (running cards) and "Delete"
  // (non-running cards) buttons.
  const requestConfirm = (e: React.MouseEvent, evaluation: EvaluationListItem, action: 'cancel' | 'delete') => {
    e.stopPropagation(); // don't let this bubble into selectRow
    setConfirmTarget({ evaluation, action });
  };
  const runConfirmedAction = async () => {
    if (!confirmTarget) return;
    const { evaluation, action } = confirmTarget;
    setConfirmTarget(null);

    if (action === 'cancel') {
      dispatch(cancelEvaluation(evaluation.id));
      return;
    }

    const index = filtered.findIndex((e) => e.id === evaluation.id);
    setDeleteAnim({ item: evaluation, index: index === -1 ? filtered.length : index, exiting: false });

    const result = await dispatch(deleteEvaluation(evaluation.id));
    if (deleteEvaluation.fulfilled.match(result)) {
      // If the row being deleted is currently selected/showing in the
      // detail panel, clear the selection so it doesn't linger on screen.
      if (selectedId === evaluation.id) setSearchParams({});
      // Flip to the collapse/fade-out phase, then drop the stashed row
      // once the CSS transition has had time to finish.
      setDeleteAnim((prev) => (prev && prev.item.id === evaluation.id ? { ...prev, exiting: true } : prev));
      window.setTimeout(() => {
        setDeleteAnim((prev) => (prev && prev.item.id === evaluation.id ? null : prev));
      }, DELETE_EXIT_MS);
    } else {
      // Delete failed — the row is still in the store, so just drop the
      // stashed copy and let it re-render normally.
      setDeleteAnim(null);
    }
  };

  // Merges the stashed row back into the rendered list for as long as
  // deleteAnim is active — covers both the brief window where the API call
  // has already succeeded and Redux has removed it from `list`/`filtered`,
  // and the exit-animation phase that follows.
  const displayList = useMemo(() => {
    if (!deleteAnim || filtered.some((e) => e.id === deleteAnim.item.id)) return filtered;
    const merged = [...filtered];
    merged.splice(Math.min(deleteAnim.index, merged.length), 0, deleteAnim.item);
    return merged;
  }, [filtered, deleteAnim]);

  // Opens the test-details drawer for a model, scoped to one metric row's
  // worth of test cases when opened from a metric-specific row in the
  // results table (metric === null for the no-breakdown fallback row,
  // which shows every test case for that model).
  const openDrawer = (model: ModelResult, metric: string | null) => {
    setDetailsModel(model);
    setDetailsMetric(metric);
    setTestFilter('all');
  };

  // ---- drawer width, drag-to-resize from the left edge -------------------
  const DRAWER_MIN_WIDTH = 380;
  // Matches the CSS max-width below (calc(100vw - 256px)) — 256px is the
  // app's global sidebar width, so the drawer can never be dragged wide
  // enough to sit underneath/behind it.
  const getDrawerMaxWidth = () => window.innerWidth - 256;
  const [drawerWidth, setDrawerWidth] = useState(480);
  const [isResizingDrawer, setIsResizingDrawer] = useState(false);
  const resizeStartRef = useRef<{ x: number; width: number } | null>(null);

  const startDrawerResize = (e: React.MouseEvent) => {
    e.preventDefault();
    resizeStartRef.current = { x: e.clientX, width: drawerWidth };
    setIsResizingDrawer(true);
  };

  useEffect(() => {
    if (!isResizingDrawer) return;
    const onMove = (e: MouseEvent) => {
      if (!resizeStartRef.current) return;
      // Drawer is anchored to the right edge and the handle sits on its
      // left edge, so dragging left (clientX decreasing) should widen it.
      const delta = resizeStartRef.current.x - e.clientX;
      const next = Math.min(getDrawerMaxWidth(), Math.max(DRAWER_MIN_WIDTH, resizeStartRef.current.width + delta));
      setDrawerWidth(next);
    };
    const onUp = () => setIsResizingDrawer(false);
    window.addEventListener('mousemove', onMove);
    window.addEventListener('mouseup', onUp);
    // Keep the resize cursor and prevent text selection for the whole page
    // while dragging, not just while the pointer is exactly over the handle.
    document.body.style.cursor = 'ew-resize';
    document.body.style.userSelect = 'none';
    return () => {
      window.removeEventListener('mousemove', onMove);
      window.removeEventListener('mouseup', onUp);
      document.body.style.cursor = '';
      document.body.style.userSelect = '';
    };
  }, [isResizingDrawer]);

  // ---- test-details pass/fail filter --------------------------------------
  const [testFilter, setTestFilter] = useState<'all' | 'passed' | 'failed'>('all');

  // Close the details drawer with Escape.
  useEffect(() => {
    if (!detailsModel) return;
    const onKey = (e: KeyboardEvent) => {
      if (e.key === 'Escape') setDetailsModel(null);
    };
    window.addEventListener('keydown', onKey);
    return () => window.removeEventListener('keydown', onKey);
  }, [detailsModel]);

  // Close the stop/delete confirm dialog with Escape.
  useEffect(() => {
    if (!confirmTarget) return;
    const onKey = (e: KeyboardEvent) => {
      if (e.key === 'Escape') setConfirmTarget(null);
    };
    window.addEventListener('keydown', onKey);
    return () => window.removeEventListener('keydown', onKey);
  }, [confirmTarget]);

  const modelName = (id: string) => models.find((m) => m.id === id)?.name || id;
  const providerName = (id: string) => {
    const model = models.find((m) => m.id === id);
    return providers.find((p) => p.id === model?.provider_id)?.name || model?.provider_id || '—';
  };

  const results = selected ? resultsByEvalId[selected.id] : undefined;
  const resultsStatus = selected ? resultsStatusByEvalId[selected.id] : undefined;
  const resultsError = selected ? resultsErrorByEvalId[selected.id] : undefined;

  // Whether the Run Configuration panel has anything worth showing —
  // top-level max_retries/timeout are deliberately excluded from display,
  // so their presence alone shouldn't be enough to render an otherwise-
  // empty panel (just a title with nothing under it).
  const mc = results?.metrics_config;
  const hasConfigToShow = !!(
    mc &&
    (mc.retest_on_wrong != null ||
      mc.retest_verify_metric ||
      (mc.model_retry_config && Object.keys(mc.model_retry_config).length > 0))
  );

  const StatusBadge = ({ status }: { status: EvaluationStatusValue }) => (
    <span className={`${styles.status} ${styles[`status--${statusVariant(status)}`]}`}>
      {status === 'running' && <span className={styles['live-dot']} />}
      {status}
    </span>
  );

  return (
    <div className={`page-enter pg-shell ${styles.history}`}>
      <div className={styles['history__header']}>
        <div>
          <p className={styles['history__header-eyebrow']}>Activity</p>
          <h1>History</h1>
          <p className={styles['history__header-sub']}>All past and in-progress evaluations</p>
        </div>
        <div className={styles['history__header-meta']}>
          <HistoryIcon size={13} />
          {list.length} evaluation{list.length === 1 ? '' : 's'} tracked
        </div>
      </div>

      {/* List + detail panels scroll independently, so pg-body itself doesn't
          scroll here — .shell fills it instead. */}
      <div className={`pg-body ${styles['pg-body-fixed']}`}>
        <div className={styles.shell}>
          {/* ---------- Sidebar list ---------- */}
          <div className={styles.sidebar}>
            <div className={styles.filters}>
              <div className={styles['filter-toolbar']}>
                <span className={styles['filter-toolbar__label']}>Filters</span>
                <div className={styles['filter-toolbar__divider']} />
                <button
                  type="button"
                  className={`${styles['filter-toolbar__btn']} ${activeFilter === 'search' ? styles.on : ''}`}
                  onClick={() => toggleFilter('search')}
                  title="Search"
                >
                  <Search size={15} />
                  {search && <span className={styles['filter-toolbar__dot']} />}
                </button>
                <button
                  type="button"
                  className={`${styles['filter-toolbar__btn']} ${activeFilter === 'type' ? styles.on : ''}`}
                  onClick={() => toggleFilter('type')}
                  title="Filter by type"
                >
                  <SlidersHorizontal size={15} />
                  {typeFilter !== 'All' && <span className={styles['filter-toolbar__dot']} />}
                </button>
                <button
                  type="button"
                  className={`${styles['filter-toolbar__btn']} ${activeFilter === 'date' ? styles.on : ''}`}
                  onClick={() => toggleFilter('date')}
                  title="Filter by date"
                >
                  <CalendarDays size={15} />
                  {dateFilter !== 'all' && <span className={styles['filter-toolbar__dot']} />}
                </button>
                <button
                  type="button"
                  className={`${styles['filter-toolbar__btn']} ${activeFilter === 'status' ? styles.on : ''}`}
                  onClick={() => toggleFilter('status')}
                  title="Filter by status"
                >
                  <ListChecks size={15} />
                  {statusFilter !== 'All' && <span className={styles['filter-toolbar__dot']} />}
                </button>

                <div className={styles['filter-toolbar__summary']}>
                  {search && (
                    <span className={styles['filter-chip']}>
                      <span>“{search}”</span>
                      <X size={11} onClick={() => setSearch('')} />
                    </span>
                  )}
                  {typeFilter !== 'All' && (
                    <span className={styles['filter-chip']}>
                      <span>{TYPE_LABEL[typeFilter]}</span>
                      <X size={11} onClick={() => changeTypeFilter('All')} />
                    </span>
                  )}
                  {dateFilter !== 'all' && (
                    <span className={styles['filter-chip']}>
                      <span>{DATE_LABEL[dateFilter]}</span>
                      <X size={11} onClick={() => setDateFilter('all')} />
                    </span>
                  )}
                  {statusFilter !== 'All' && (
                    <span className={styles['filter-chip']}>
                      <span>{STATUS_LABEL[statusFilter]}</span>
                      <X size={11} onClick={() => changeStatusFilter('All')} />
                    </span>
                  )}
                </div>
              </div>

              <div className={`${styles['filter-panel']} ${activeFilter ? styles['filter-panel--open'] : ''}`}>
                {activeFilter === 'search' && (
                  <div>
                    <div className={styles['panel-search']}>
                      <Search size={16} />
                      <input
                        ref={searchInputRef}
                        placeholder="Search evaluations…"
                        value={search}
                        onChange={(e) => setSearch(e.target.value)}
                      />
                    </div>
                  </div>
                )}
                {activeFilter === 'type' && (
                  <div>
                    <div className={styles['panel-pills']}>
                      {['All', 'model', 'agent', 'rag'].map((t) => (
                        <button
                          key={t}
                          className={`${styles['panel-pill']} ${typeFilter === t ? styles.on : ''}`}
                          onClick={() => {
                            changeTypeFilter(t);
                            setActiveFilter(null);
                          }}
                        >
                          {t === 'All' ? 'All' : TYPE_LABEL[t]}
                        </button>
                      ))}
                    </div>
                  </div>
                )}
                {activeFilter === 'date' && (
                  <div>
                    <div className={styles['panel-pills']}>
                      {Object.entries(DATE_LABEL).map(([value, label]) => (
                        <button
                          key={value}
                          className={`${styles['panel-pill']} ${dateFilter === value ? styles.on : ''}`}
                          onClick={() => {
                            setDateFilter(value);
                            setActiveFilter(null);
                          }}
                        >
                          {label}
                        </button>
                      ))}
                    </div>
                  </div>
                )}
                {activeFilter === 'status' && (
                  <div>
                    <div className={styles['panel-pills']}>
                      {Object.entries(STATUS_LABEL).map(([value, label]) => (
                        <button
                          key={value}
                          className={`${styles['panel-pill']} ${statusFilter === value ? styles.on : ''}`}
                          onClick={() => {
                            changeStatusFilter(value);
                            setActiveFilter(null);
                          }}
                        >
                          {label}
                        </button>
                      ))}
                    </div>
                  </div>
                )}
              </div>

              {listStatus === 'failed' && list.length === 0 && (
                <div className={styles.empty}>{listError || 'Failed to load evaluations.'}</div>
              )}
              {listStatus !== 'loading' && total > 0 && (list.length === 0 || filtered.length === 0) && (
                <div className={styles.empty}>No evaluations match your filters.</div>
              )}
            </div>

            <div className={styles.rows}>
              {listStatus === 'loading' && list.length === 0 && <SkeletonListRows count={5} />}

              {/* True empty state — the account has no evaluations at all yet
                  (total === 0), as opposed to "no evaluations match your
                  current page/filters" (handled above via styles.empty),
                  which can now happen even with list.length === 0 if a
                  server-side status/type filter or a later page just has no
                  rows while other pages/filters still do. */}
              {listStatus === 'succeeded' && total === 0 && list.length === 0 && (
                <div className={styles['sidebar-empty']}>
                  <div className={styles['sidebar-empty__icon']}>
                    <HistoryIcon size={22} />
                  </div>
                  <h3 className={styles['sidebar-empty__title']}>No evaluations yet</h3>
                  <p className={styles['sidebar-empty__sub']}>
                    Once you launch an evaluation, it'll show up here so you can track progress and review results.
                  </p>
                  <button type="button" className={styles['sidebar-empty__cta']} onClick={() => navigate('/evaluations/new')}>
                    <PlaySquare size={14} />
                    Start your first evaluation
                  </button>
                </div>
              )}

              {displayList.map((e) => {
                const Icon = TYPE_ICON[e.eval_type] || Sparkles;
                const isSelected = selected?.id === e.id;
                const isRunning = e.status === 'running';
                const isDeletingRow = deleteAnim?.item.id === e.id;
                const isExitingRow = isDeletingRow && deleteAnim.exiting;
                return (
                  <div
                    key={e.id}
                    className={`${styles.row} ${isSelected ? styles.selected : ''} ${isRunning ? `${styles['row--running']} ${styles['row--unselectable']}` : ''} ${isDeletingRow && !isExitingRow ? `${styles['row--deleting']} ${styles['row--unselectable']}` : ''} ${isExitingRow ? styles['row--exiting'] : ''}`}
                    onClick={() => selectRow(e.id)}
                  >
                    <div className={styles.row__top}>
                      <div className={styles.row__icon}>
                        <Icon size={16} />
                      </div>
                      <div className={styles.row__name}>{e.name}</div>
                    </div>
                    <div className={styles.row__badges}>
                      <span className={styles['type-tag']}>{TYPE_LABEL[e.eval_type] || e.eval_type}</span>
                      <StatusBadge status={e.status} />
                      {isRunning ? (
                        <button
                          type="button"
                          className={styles['row__stop-btn']}
                          onClick={(evt) => requestConfirm(evt, e, 'cancel')}
                          disabled={cancelingId === e.id}
                          title="Stop this evaluation"
                        >
                          {cancelingId === e.id ? <Loader2 size={11} className={styles.spin} /> : <StopCircle size={11} />}
                          {cancelingId === e.id ? 'Stopping…' : 'Stop'}
                        </button>
                      ) : (
                        <button
                          type="button"
                          className={styles['row__delete-btn']}
                          onClick={(evt) => requestConfirm(evt, e, 'delete')}
                          disabled={deletingId === e.id}
                          title="Delete this evaluation"
                        >
                          {deletingId === e.id ? <Loader2 size={12} className={styles.spin} /> : <Trash2 size={12} />}
                        </button>
                      )}
                    </div>
                    <div className={styles.row__meta}>{formatDate(e.created_at, false)}</div>
                    {isRunning &&
                      (() => {
                        const p = progressByEvalId[e.id];
                        const current = p?.celeryState?.current ?? 0;
                        const total = p?.celeryState?.total ?? 0;
                        const pct = total > 0 ? Math.min(100, Math.round((current / total) * 100)) : 0;
                        return (
                          <div className={styles['row__progress']}>
                            <div className={styles['row__progress-top']}>
                              <span className={styles['row__progress-caption']}>Progress</span>
                              <span className={styles['row__progress-pct']}>{pct}%</span>
                            </div>
                            <div className={styles['row__progress-track']}>
                              <div className={styles['row__progress-fill']} style={{ width: `${pct}%` }} />
                            </div>
                            {total > 0 && (
                              <div className={styles['row__progress-count']}>
                                {current} / {total} completed
                              </div>
                            )}
                          </div>
                        );
                      })()}
                    <div className={styles.row__stats}>
                      <span>{e.top_model ? `🏆 ${e.top_model}` : '—'}</span>
                      <span>{e.top_score != null ? `${e.top_score}%` : '—'}</span>
                      <span>{(e.model_ids || []).length} models</span>
                    </div>
                  </div>
                );
              })}
            </div>

            {/* Pagination bar — only worth showing once there's more than
                one page, or the page-size control is worth exposing even at
                exactly one page so it's discoverable before it's needed. */}
            {total > 0 && (
              <div className={styles.pagination}>
                <div className={styles['pagination__info']}>
                  {rangeStart}–{rangeEnd} of {total}
                </div>
                <div className={styles['pagination__controls']}>
                  <select
                    className={styles['pagination__size-select']}
                    value={pageSizeState}
                    onChange={(e) => changePageSize(Number(e.target.value))}
                    title="Rows per page"
                  >
                    {PAGE_SIZE_OPTIONS.map((n) => (
                      <option key={n} value={n}>
                        {n} / page
                      </option>
                    ))}
                  </select>
                  <button
                    type="button"
                    className={styles['pagination__nav-btn']}
                    onClick={() => setPage((p) => Math.max(1, p - 1))}
                    disabled={pageState <= 1 || listStatus === 'loading'}
                    title="Previous page"
                  >
                    <ChevronLeft size={14} />
                  </button>
                  <span className={styles['pagination__page-label']}>
                    {pageState} / {totalPages}
                  </span>
                  <button
                    type="button"
                    className={styles['pagination__nav-btn']}
                    onClick={() => setPage((p) => Math.min(totalPages, p + 1))}
                    disabled={pageState >= totalPages || listStatus === 'loading'}
                    title="Next page"
                  >
                    <ChevronRight size={14} />
                  </button>
                </div>
              </div>
            )}
          </div>

          {/* ---------- Detail panel ---------- */}
          <div className={styles.detail}>
            {!selected ? (
              <div className={styles['detail-empty']}>Select an evaluation to see its details.</div>
            ) : (
              <>
                <div className={styles['detail-hdr']}>
                  <div>
                    <div className={styles['detail-hdr__badges']}>
                      <span className={styles['type-tag']}>{TYPE_LABEL[selected.eval_type] || selected.eval_type}</span>
                      <StatusBadge status={selected.status} />
                    </div>
                    <h2 className={styles['detail-hdr__name']}>{selected.name || 'Untitled evaluation'}</h2>
                    <div className={styles['detail-hdr__date']}>Created {formatDate(selected.created_at, true)}</div>
                  </div>
                  {/* Only offered once the backend has generated a report row
                      for this evaluation (selected.report.report_id present) —
                      same options/behavior as the Reports page. HTML is only
                      offered when the results fetch reports has_html_report
                      === true (not available until that fetch resolves, so
                      the HTML button can pop in a moment after the others). */}
                  {selected.report?.report_id && (
                    <div className={styles['detail-hdr__actions']}>
                      {[...DOWNLOAD_OPTIONS, ...(results?.has_html_report ? [HTML_DOWNLOAD_OPTION] : [])].map((opt) => (
                        <button
                          key={opt.format}
                          className={styles['dl-btn']}
                          disabled={downloadingId === selected.report?.report_id}
                          onClick={() => {
                            if (!selected.report?.report_id) return;
                            dispatch(
                              downloadReport({
                                reportId: selected.report.report_id,
                                format: opt.format,
                                filenameHint: selected.report.title || selected.name,
                              })
                            );
                          }}
                        >
                          {downloadingId === selected.report?.report_id ? (
                            <Loader2 size={12} className={styles.spin} />
                          ) : (
                            <Download size={12} />
                          )}
                          {opt.label}
                        </button>
                      ))}
                    </div>
                  )}
                </div>

                <div className={styles['summary-cards']}>
                  <div className={styles['summary-card']}>
                    <span className={`${styles['summary-card__icon']} ${styles['summary-card__icon--win']}`}>
                      <Award size={16} />
                    </span>
                    <div>
                      <div className={styles['summary-card__label']}>Winner</div>
                      <div className={styles['summary-card__val']}>
                        {selected.top_model || '—'}
                        {selected.top_score != null ? ` · ${selected.top_score}%` : ''}
                      </div>
                    </div>
                  </div>
                  <div className={styles['summary-card']}>
                    <span className={`${styles['summary-card__icon']} ${styles['summary-card__icon--info']}`}>
                      <ListChecks size={16} />
                    </span>
                    <div>
                      <div className={styles['summary-card__label']}>
                        {isHarnessEval(selected) ? 'Tasks / Models' : 'Questions / Models'}
                      </div>
                      <div className={styles['summary-card__val']}>
                        {(selected.total_questions ?? 0).toLocaleString()} &middot; {(selected.model_ids || []).length} models
                      </div>
                    </div>
                  </div>
                  <div className={styles['summary-card']}>
                    <span className={`${styles['summary-card__icon']} ${styles['summary-card__icon--status']}`}>
                      <Clock size={16} />
                    </span>
                    <div>
                      <div className={styles['summary-card__label']}>Status</div>
                      <div className={styles['summary-card__val']}>
                        {selected.status || '—'}
                        {selected.completed_at ? ` · ${formatDate(selected.completed_at, false)}` : ''}
                      </div>
                    </div>
                  </div>
                </div>

                {/* Results — fetched for every status now (not just
                    'completed'), so pending/running/failed/canceled runs
                    still surface benchmark/dataset/metrics-tested/started
                    via the meta-strip even with no per-model rows yet. */}
                {/* Document-agent harness runs: agent scorecard, per-use-case
                    breakdown, error analysis and trace store — see
                    HarnessScorecard.tsx. Everything else keeps the existing
                    results flow below, unchanged. */}
                {isHarnessEval(selected) ? (
                  <HarnessScorecard evaluationId={selected.id} modelName={modelName} reloadKey={harnessReloadKey} />
                ) : (
                <>
                {resultsStatus === 'loading' && !results && (
                  <div className={styles.empty}>
                    <Loader2 size={16} className={styles.spin} /> Loading evaluation details…
                  </div>
                )}
                {resultsStatus === 'failed' && !results && (
                  <div className={styles['status-message']}>
                    {selected.status === 'completed'
                      ? resultsError || 'Failed to load results.'
                      : RESULTS_PLACEHOLDER[selected.status] || 'No results available yet.'}
                  </div>
                )}
                {results && (
                  <>
                    {/* Run configuration (metrics_config) — comes from the
                        results fetch (GET /evaluations/{id}/results), not
                        the list item. Genuinely dynamic on the wire (can be
                        {}, a subset, or the full shape), so every piece
                        below renders only if that specific field is
                        actually present rather than assuming a fixed shape. */}
                    {hasConfigToShow && (
                      <div className={styles['config-panel']}>
                        <div className={styles['config-panel__title']}>Run configuration</div>
                        <div className={styles['config-panel__grid']}>
                          {/* Top-level max_retries/timeout deliberately not shown —
                              only the per-model overrides below are relevant here. */}
                          {results.metrics_config.retest_on_wrong != null && (
                            <div className={styles['config-panel__item']}>
                              <span className={styles['config-panel__label']}>Retest on wrong</span>
                              <span className={styles['config-panel__val']}>{results.metrics_config.retest_on_wrong ? 'Yes' : 'No'}</span>
                            </div>
                          )}
                          {results.metrics_config.retest_on_wrong && results.metrics_config.retest_max_rounds != null && (
                            <div className={styles['config-panel__item']}>
                              <span className={styles['config-panel__label']}>Retest max rounds</span>
                              <span className={styles['config-panel__val']}>{results.metrics_config.retest_max_rounds}</span>
                            </div>
                          )}
                          {results.metrics_config.retest_verify_metric && (
                            <div className={styles['config-panel__item']}>
                              <span className={styles['config-panel__label']}>Retest verify metric</span>
                              <span className={styles['config-panel__val']}>{results.metrics_config.retest_verify_metric}</span>
                            </div>
                          )}
                        </div>

                        {results.metrics_config.model_retry_config &&
                          Object.keys(results.metrics_config.model_retry_config).length > 0 && (
                            <div className={styles['config-panel__models']}>
                              <span className={styles['config-panel__label']}>Per-model retry overrides</span>
                              <div className={styles['config-panel__model-list']}>
                                {Object.entries(results.metrics_config.model_retry_config).map(([modelId, cfg]) => (
                                  <div key={modelId} className={styles['config-panel__model-row']}>
                                    <span className={styles['config-panel__model-name']}>{modelName(modelId)}</span>
                                    <span className={styles['config-panel__model-vals']}>
                                      {cfg?.max_retries != null && <span>Retries: {cfg.max_retries}</span>}
                                      {cfg?.timeout != null && <span>Timeout: {cfg.timeout}s</span>}
                                    </span>
                                  </div>
                                ))}
                              </div>
                            </div>
                          )}
                      </div>
                    )}

                    {/* Extra fields from GET /evaluations/{id}/results — benchmark,
                        dataset, metrics tested, and when the run actually started. */}
                    <div className={styles['meta-strip']}>
                      {results.benchmark && (
                        <div className={styles['meta-strip__item']}>
                          <span className={styles['meta-strip__label']}>Benchmark</span>
                          <span className={styles['meta-strip__val']}>{results.benchmark}</span>
                        </div>
                      )}
                      {results.dataset_id && (
                        <div className={styles['meta-strip__item']}>
                          <span className={styles['meta-strip__label']}>Dataset</span>
                          <span className={styles['meta-strip__val']}>{results.dataset_id}</span>
                        </div>
                      )}
                      {results.started_at && (
                        <div className={styles['meta-strip__item']}>
                          <span className={styles['meta-strip__label']}>Started</span>
                          <span className={styles['meta-strip__val']}>{formatDate(results.started_at, true)}</span>
                        </div>
                      )}
                      {(results.selected_metrics || []).length > 0 && (
                        <div className={styles['meta-strip__item']}>
                          <span className={styles['meta-strip__label']}>Metrics tested</span>
                          <span className={styles['meta-strip__chips']}>
                            {(results.selected_metrics || []).map((m) => (
                              <span key={m} className={styles['type-tag']}>{m}</span>
                            ))}
                          </span>
                        </div>
                      )}
                    </div>

                    {(results.results || []).length > 0 ? (
                      <div className={styles.results}>
                        <table className={styles['results-table']}>
                          <thead>
                            <tr>
                              <th>Rank</th>
                              <th>Model</th>
                              <th>Provider</th>
                              <th>Metric</th>
                              <th>Score</th>
                              <th>Passed</th>
                              <th>Failed</th>
                              <th />
                            </tr>
                          </thead>
                          <tbody>
                            {(results.results || []).map((r) => {
                              const breakdown = Object.entries(r.metric_breakdown || {});
                              const rowSpan = breakdown.length || 1;
                              const winnerClass = r.rank === 1 ? styles.winner : '';

                              // One row per metric when the model has a
                              // breakdown — Rank/Model/Provider are merged
                              // across those rows via rowSpan rather than
                              // repeated on each line.
                              if (breakdown.length > 0) {
                                return breakdown.map(([metricLabel, m], idx) => (
                                  <tr key={`${r.model_id}-${metricLabel}`} className={winnerClass}>
                                    {idx === 0 && (
                                      <>
                                        <td className={styles['cell-rank']} rowSpan={rowSpan}>
                                          {r.rank === 1 ? '🏆 ' : ''}
                                          {r.rank ?? '—'}
                                        </td>
                                        <td className={styles['cell-model']} rowSpan={rowSpan}>{modelName(r.model_id)}</td>
                                        <td className={styles['cell-provider']} rowSpan={rowSpan}>{r.provider || providerName(r.model_id)}</td>
                                      </>
                                    )}
                                    <td className={styles['cell-metric']}>{metricLabel}</td>
                                    <td className={styles['cell-num']}>{Math.round(Math.max(0, Math.min(1, m.score ?? 0)) * 100)}%</td>
                                    <td className={styles['cell-pass']}>{m.passed ?? 0}</td>
                                    <td className={styles['cell-fail']}>{m.failed ?? 0}</td>
                                    <td className={styles['cell-details']}>
                                      {(r.details?.some((d) => d.metric_passed && metricLabel in d.metric_passed) ?? false) && (
                                        <button
                                          type="button"
                                          className={styles['details-btn']}
                                          title={`View test-by-test details for ${metricLabel}`}
                                          onClick={() => openDrawer(r, metricLabel)}
                                        >
                                          <ListTree size={14} />
                                        </button>
                                      )}
                                    </td>
                                  </tr>
                                ));
                              }

                              // No metric breakdown for this model — a
                              // single plain row, details icon (if any)
                              // shows every test case unscoped.
                              return (
                                <tr key={r.model_id} className={winnerClass}>
                                  <td className={styles['cell-rank']}>
                                    {r.rank === 1 ? '🏆 ' : ''}
                                    {r.rank ?? '—'}
                                  </td>
                                  <td className={styles['cell-model']}>{modelName(r.model_id)}</td>
                                  <td className={styles['cell-provider']}>{r.provider || providerName(r.model_id)}</td>
                                  <td className={styles['cell-metric']}>—</td>
                                  <td className={styles['cell-num']}>{r.score ?? 0}%</td>
                                  <td className={styles['cell-pass']}>{r.passed_tests ?? 0}</td>
                                  <td className={styles['cell-fail']}>{r.failed_tests ?? 0}</td>
                                  <td className={styles['cell-details']}>
                                    {(r.details?.length ?? 0) > 0 && (
                                      <button
                                        type="button"
                                        className={styles['details-btn']}
                                        title="View test-by-test details"
                                        onClick={() => openDrawer(r, null)}
                                      >
                                        <ListTree size={14} />
                                      </button>
                                    )}
                                  </td>
                                </tr>
                              );
                            })}
                          </tbody>
                        </table>
                      </div>
                    ) : (
                      <div className={styles['status-message']}>
                        {RESULTS_PLACEHOLDER[selected.status] || 'No results available.'}
                      </div>
                    )}
                  </>
                )}
                </>
                )}
              </>
            )}
          </div>
        </div>
      </div>

      {/* ---------- Test-detail / metric-score slide-over ---------- */}
      <div className={`${styles['drawer-overlay']} ${detailsModel ? styles['drawer-overlay--open'] : ''}`} onClick={() => setDetailsModel(null)} />
      <div
        className={`${styles.drawer} ${detailsModel ? styles['drawer--open'] : ''} ${isResizingDrawer ? styles['drawer--resizing'] : ''}`}
        style={{ width: drawerWidth }}
        role="dialog"
        aria-hidden={!detailsModel}
      >
        {/* Drag left/right from here to resize. Only meaningful once the
            drawer is actually open, but kept mounted (not conditionally
            rendered) so a drag in progress doesn't get cut off mid-gesture
            if detailsModel changes. */}
        <div
          className={styles['drawer__resize-handle']}
          onMouseDown={startDrawerResize}
          role="separator"
          aria-orientation="vertical"
          title="Drag to resize"
        />
        {detailsModel && (
          <>
            {(() => {
              // Scoped to one metric's test cases when opened from a metric
              // row (detailsMetric set) — a test case belongs to that scope
              // when it has an entry for this metric in metric_passed, since
              // one test case can be scored against several metrics at once.
              // Otherwise every test case for the model (no-breakdown
              // fallback row).
              const scopedDetails = (detailsModel.details || []).filter(
                (d) => !detailsMetric || (d.metric_passed && detailsMetric in d.metric_passed)
              );
              // Pass/fail state for a given test case, resolved for the
              // current scope — the metric-specific verdict when scoped to
              // one metric (a test case can pass overall but fail a
              // particular metric, or vice versa), otherwise its overall
              // passed flag.
              const isPassed = (d: TestDetail) =>
                detailsMetric ? d.metric_passed?.[detailsMetric] ?? d.passed : d.passed;

              const metricEntry = detailsMetric ? detailsModel.metric_breakdown?.[detailsMetric] : undefined;
              const headerScorePct = metricEntry
                ? Math.round(Math.max(0, Math.min(1, metricEntry.score ?? 0)) * 100)
                : detailsModel.score ?? 0;
              const total = scopedDetails.length;
              const passedCount = scopedDetails.filter(isPassed).length;
              const failedCount = total - passedCount;
              const visible = scopedDetails.filter((d) =>
                testFilter === 'all' ? true : testFilter === 'passed' ? isPassed(d) : !isPassed(d)
              );
              const filters: { key: 'all' | 'passed' | 'failed'; label: string; count: number }[] = [
                { key: 'all', label: 'All', count: total },
                { key: 'passed', label: 'Passed', count: passedCount },
                { key: 'failed', label: 'Failed', count: failedCount },
              ];

              return (
                <>
                  <div className={styles['drawer__header']}>
                    <div>
                      <div className={styles['drawer__eyebrow']}>
                        Test-by-test details{detailsMetric ? ` · ${detailsMetric}` : ''}
                      </div>
                      <h3 className={styles['drawer__title']}>{modelName(detailsModel.model_id)}</h3>
                      <div className={styles['drawer__sub']}>
                        {(detailsModel.provider || providerName(detailsModel.model_id))} · {headerScorePct}% score
                      </div>
                    </div>
                    <button type="button" className={styles['drawer__close']} onClick={() => setDetailsModel(null)} title="Close">
                      <X size={16} />
                    </button>
                  </div>

                  <div className={styles['drawer__filterbar']}>
                    {filters.map((f) => (
                      <button
                        key={f.key}
                        type="button"
                        className={`${styles['test-filter']} ${styles[`test-filter--${f.key}`]} ${testFilter === f.key ? styles.on : ''}`}
                        onClick={() => setTestFilter(f.key)}
                      >
                        {f.key === 'passed' && <CheckCircle2 size={12} />}
                        {f.key === 'failed' && <XCircle size={12} />}
                        {f.label}
                        <span className={styles['test-filter__count']}>{f.count}</span>
                      </button>
                    ))}
                  </div>

                  <div className={styles['drawer__body']}>
                    {visible.length === 0 ? (
                      <div className={styles['drawer__empty']}>
                        {testFilter === 'passed' && 'No passed tests to show.'}
                        {testFilter === 'failed' && 'No failed tests to show.'}
                        {testFilter === 'all' && 'No test details available.'}
                      </div>
                    ) : (
                      visible.map((d, i) => {
                        const passedHere = isPassed(d);
                        const metricScorePct =
                          detailsMetric && d.metric_scores?.[detailsMetric] != null
                            ? Math.round(Math.max(0, Math.min(1, d.metric_scores[detailsMetric])) * 100)
                            : null;
                        return (
                          <div key={i} className={`${styles['detail-card']} ${passedHere ? styles['detail-card--pass'] : styles['detail-card--fail']}`}>
                            <div className={styles['detail-card__hdr']}>
                              <span className={styles['detail-card__task']}>{d.task || `Test ${i + 1}`}</span>
                              <span className={`${styles['detail-card__badge']} ${passedHere ? styles['detail-card__badge--pass'] : styles['detail-card__badge--fail']}`}>
                                {passedHere ? <CheckCircle2 size={12} /> : <XCircle size={12} />}
                                {passedHere ? 'Passed' : 'Failed'}
                                {metricScorePct != null && ` · ${metricScorePct}%`}
                              </span>
                            </div>
                            <div className={styles['detail-card__field']}>
                              <span className={styles['detail-card__label']}>Input</span>
                              <div className={styles['detail-card__text']}>{d.input || '—'}</div>
                            </div>
                            <div className={styles['detail-card__row']}>
                              <div className={styles['detail-card__field']}>
                                <span className={styles['detail-card__label']}>Expected</span>
                                <div className={styles['detail-card__text']}>{d.expected_output || '—'}</div>
                              </div>
                              <div className={styles['detail-card__field']}>
                                <span className={styles['detail-card__label']}>Actual</span>
                                <div className={`${styles['detail-card__text']} ${!passedHere ? styles['detail-card__text--fail'] : ''}`}>
                                  {d.actual_output || '—'}
                                </div>
                              </div>
                            </div>
                          </div>
                        );
                      })
                    )}
                  </div>
                </>
              );
            })()}
          </>
        )}
      </div>

      {/* ---------- Stop / delete confirm dialog ---------- */}
      {confirmTarget && (
        <div className={styles['confirm-overlay']} onClick={() => setConfirmTarget(null)}>
          <div className={styles['confirm-dialog']} role="alertdialog" aria-modal="true" onClick={(evt) => evt.stopPropagation()}>
            <div className={styles['confirm-dialog__icon']}>
              <AlertTriangle size={20} />
            </div>
            {confirmTarget.action === 'cancel' ? (
              <>
                <h3 className={styles['confirm-dialog__title']}>Stop this evaluation?</h3>
                <p className={styles['confirm-dialog__body']}>
                  <strong>{confirmTarget.evaluation.name || 'This evaluation'}</strong> is still running. Stopping it
                  now will end the run early — progress made so far won't be recoverable.
                </p>
                <div className={styles['confirm-dialog__actions']}>
                  <button type="button" className={styles['confirm-dialog__btn--ghost']} onClick={() => setConfirmTarget(null)}>
                    Keep running
                  </button>
                  <button type="button" className={styles['confirm-dialog__btn--danger']} onClick={runConfirmedAction}>
                    <StopCircle size={14} />
                    Stop evaluation
                  </button>
                </div>
              </>
            ) : (
              <>
                <h3 className={styles['confirm-dialog__title']}>Delete this evaluation?</h3>
                <p className={styles['confirm-dialog__body']}>
                  <strong>{confirmTarget.evaluation.name || 'This evaluation'}</strong> and its results will be
                  permanently deleted. This can't be undone.
                </p>
                <div className={styles['confirm-dialog__actions']}>
                  <button type="button" className={styles['confirm-dialog__btn--ghost']} onClick={() => setConfirmTarget(null)}>
                    Cancel
                  </button>
                  <button type="button" className={styles['confirm-dialog__btn--danger']} onClick={runConfirmedAction}>
                    <Trash2 size={14} />
                    Delete evaluation
                  </button>
                </div>
              </>
            )}
          </div>
        </div>
      )}
    </div>
  );
}



























//Evaluations.ts
//Evaluations.ts
import api from '../axiosInstance';
import type {
  AgentHarnessRunRequest,
  AgentBenchmarkRunMultiRequest,
  AgentBenchmarkRunRequest,
  CreateEvaluationRequest,
  CreateEvaluationResponse,
  DatasetPreviewResponse,
  EvaluationsListResponse,
  EvaluationResultsResponse,
  EvaluationListItem,
  ModelResult,
  GenerateInstructionRequest,
  GenerateInstructionResponse,
  MetricsResponse,
  HarbourDatasetCategoriesResponse,
  HarborMetric,
  HarborMetricsResponse,
} from '../../types';

// Re-exported for convenience so existing imports of these two request
// types from this module (e.g. in evaluationsSlice.ts) keep working —
// the canonical definitions now live in ../../types.
export type { AgentBenchmarkRunRequest, AgentBenchmarkRunMultiRequest };

// Normalizes one list-item so array fields the UI iterates over
// (model_ids.length, selected_metrics.map, etc.) are never null/undefined,
// even if the backend omits them for a given row. Same normalize-at-the-
// boundary pattern as benchmarksApi.list's `tasks`.
function normalizeListItem(e: EvaluationListItem): EvaluationListItem {
  return {
    ...e,
    model_ids: e.model_ids || [],
    selected_metrics: e.selected_metrics || [],
    selected_category: e.selected_category || [],
    datasets_config: e.datasets_config || [],
  };
}

export const evaluationsApi = {
  // Populates the History sidebar list. Called on mount and every 10s
  // (silent poll) — see History.tsx.
  list: () =>
    api.get<EvaluationsListResponse>('/evaluations').then((r) => (r.data.evaluations || []).map(normalizeListItem)),

  create: (payload: CreateEvaluationRequest) =>
    api.post<CreateEvaluationResponse>('/evaluations', payload).then((r) => r.data),

  start: (evaluationId: string) =>
    api.post<void>(`/evaluations/${evaluationId}/start`).then(() => undefined),

  // Only ever called when the selected evaluation's status === 'completed'.
  // The backend returns 400 with { detail: "Execution not completed." } if
  // called too early — callers should surface err.response.data.detail.
  //
  // Also normalizes at the boundary: `total_test` (singular, as sent by the
  // API) -> `total_tests`; and `results`/`metric_scores`/`details`/
  // `selected_metrics` default to []/{} when the backend omits them, so
  // downstream code can rely on them always being iterable.
  results: (evaluationId: string) =>
    api.get<EvaluationResultsResponse>(`/evaluations/${evaluationId}/results`).then((r) => {
      const data = r.data;
      return {
        ...data,
        selected_metrics: data.selected_metrics || [],
        results: (data.results || []).map((m) => {
          const raw = m as unknown as ModelResult & { total_test?: number };
          return {
            ...raw,
            total_tests: raw.total_tests ?? raw.total_test ?? 0,
            metric_scores: raw.metric_scores || {},
            details: raw.details || [],
          };
        }),
      };
    }),

  // Convenience helper used by the wizard's "Start Evaluation" (step 7):
  // create, then immediately start. Only for draft.type 'model' | 'rag'.
  createAndStart: async (payload: CreateEvaluationRequest) => {
    const created = await evaluationsApi.create(payload);
    const id = created.id || created.evaluation_id;
    if (!id) {
      throw new Error('Evaluation was created but no id was returned by the server.');
    }
    await evaluationsApi.start(id);
    return id;
  },

  // POST /agent-benchmark/run — draft.type === 'agent', no framework selected.
  // 200 OK response means successful submission; no meaningful body is relied upon.
  runAgentBenchmark: (payload: AgentBenchmarkRunRequest) =>
    api.post<void>('/agent-benchmark/run', payload).then(() => undefined),

  // POST /agent-benchmark/run-multi — draft.type === 'agent', framework selected.
  // 200 OK response means successful submission; no meaningful body is relied upon.
  runAgentBenchmarkMulti: (payload: AgentBenchmarkRunMultiRequest) =>
    api.post<void>('/agent-benchmark/run-multi', payload).then(() => undefined),

  // Harness evaluation — draft.type === 'agent' && draft.agentHarness.
  // POST /evaluations with { name, eval_type: 'harness', model_ids,
  // harbor_config, judge_config }, then POST /evaluations/{id}/start, the same
  // two calls Model/RAG use (createAndStart).
  runAgentHarness: async (payload: AgentHarnessRunRequest): Promise<void> => {
    const created = await api.post<CreateEvaluationResponse>('/evaluations', payload).then((r) => r.data);
    const id = created.id || created.evaluation_id;
    if (!id) {
      throw new Error('Evaluation was created but no id was returned by the server.');
    }
    await evaluationsApi.start(id);
  },

  // GET /harbour/datasets/{dataset_name}/categories — task categories of a
  // harness suite (BFCL v4 -> dataset_name 'bfcl'). Called by
  // NewEvaluation.tsx when the user selects the suite in the Test Suite
  // step.
  // Response: { dataset, version, n_tasks, n_categories,
  //             categories: [{ name, n_tasks }] }
  // GET /harbor/metrics — metrics for the harness Metrics step. Entries
  // without a name are dropped; the list is always an array.
  getHarborMetrics: (): Promise<HarborMetric[]> =>
    api
      .get<HarborMetricsResponse>('/harbor/metrics')
      .then((r) => (Array.isArray(r?.data?.metrics) ? r.data.metrics : []).filter((m) => Boolean(m?.name))),

  getHarbourDatasetCategories: (datasetName: string) =>
    api
      .get<HarbourDatasetCategoriesResponse>(`/harbour/datasets/${encodeURIComponent(datasetName)}/categories`)
      .then((r) => r.data),

  // GET /metrics?eval_type=agent_harness — scorer list for harness mode
  // (same MetricsResponse shape as the normal metrics endpoint). Used by
  // metricsSlice.fetchMetrics. (The harness Metrics step itself no longer
  // shows scorers, so NewEvaluation.tsx doesn't request it for harness.)
  getHarnessMetrics: () =>
    api.get<MetricsResponse>('/metrics', { params: { eval_type: 'agent_harness' } }).then((r) => r.data),

  // GET /datasets/{id}/preview?limit={limit}&offset={offset} — lives here
  // (not in the datasets API module) since it's only ever used from the
  // evaluation wizard's Test Suite step preview slider. Paginated, 20
  // questions per page by default (limit=20, offset starts at 0). Total
  // page count is derived on the caller's side from the dataset's own
  // `question_count` (from the /datasets list), not from this response.
  previewDataset: (datasetId: string, limit: number, offset: number) =>
    api
      .get<DatasetPreviewResponse>(`/datasets/${datasetId}/preview`, { params: { limit, offset } })
      .then((r) => r.data),

  // POST /evaluations/generate-instruction — Metrics step's "Generate
  // Instruction" button. See NewEvaluation.tsx `generateInstruction` for
  // how model_id/eval_type/questions are assembled.
  generateInstruction: (payload: GenerateInstructionRequest) =>
    api.post<GenerateInstructionResponse>('/evaluations/generate-instruction', payload).then((r) => r.data),

  // POST /datasets/image — resolves a MinIO object key (as seen in a
  // preview question's input.images[]) to the actual image bytes. Response
  // is a raw blob, so this is fetched with responseType 'blob' and turned
  // into an object URL for the <img> tag; the caller (the image lightbox
  // in NewEvaluation.tsx) revokes it on close/navigate.
  getImageBlobUrl: async (imagePath: string): Promise<string> => {
    const { data } = await api.post('/datasets/image', { path: imagePath }, { responseType: 'blob' });
    return URL.createObjectURL(data as Blob);
  },

  // GET /code-execution-metrics — used instead of GET /metrics?eval_type=
  // {type} on the Metrics step, but ONLY when eval_type is 'model' and the
  // selected Test Suite dataset's `name` is one of the two code-execution
  // built-ins ('Livecodebench_code_generation_lite' / 'MdEval') — see NewEvaluation.tsx's
  // metrics-fetch effect for that gating. Same response shape as GET
  // /metrics?eval_type={type} (MetricsResponse).
  getCodeExecutionMetrics: () =>
    api.get<MetricsResponse>('/code-execution-metrics').then((r) => r.data),

  // POST /models/check-multimodal — pre-flight check run by NewEvaluation.
  // tsx's `launch` before creating/starting ANY evaluation (Model, Agent,
  // or RAG) whose dataset has has_images: true (GET /datasets?eval_type=
  // {type}). model_ids is every selected model plus the judge model. A
  // non-2xx response (thrown by axios) means at least one model can't
  // handle image input — the caller catches that and skips the create/run
  // call entirely rather than calling this for its response body, since
  // only the status code carries meaning here.
  checkMultimodal: (modelIds: string[]) =>
    api.post<void>('/models/check-multimodal', { model_ids: modelIds }).then(() => undefined),
};
