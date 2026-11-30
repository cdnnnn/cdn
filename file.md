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
