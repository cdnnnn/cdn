winget install FiloSottile.mkcert
# close and reopen PowerShell, then:
mkcert -install
mkdir C:\nginx\certs
cd C:\nginx\certs
mkcert -cert-file cert.pem -key-file key.pem 192.168.1.10 localhost













server {
    listen 8443 ssl;
    server_name 192.168.1.10 localhost;

    ssl_certificate     C:/nginx/certs/cert.pem;
    ssl_certificate_key C:/nginx/certs/key.pem;

    # send http requests on this port to https
    error_page 497 =301 https://$host:$server_port$request_uri;

    root  C:/nginx/html/react;
    index index.html;

    location / {
        try_files $uri /index.html;
    }

    # only if you have a backend on port 5000
    location /api/ {
        proxy_pass http://127.0.0.1:5000;
    }
}
