# Deploying the Hiddenly landing page on hiddenly.org

The whole site is two static files: `index.html` and `logo.png`. No build step, no dependencies.

## 1. Get the files onto the server

```bash
git clone https://github.com/ayush263/hiddenly-website.git
sudo mkdir -p /var/www/hiddenly-site
sudo cp hiddenly-website/index.html hiddenly-website/logo.png /var/www/hiddenly-site/
```

## 2. Serve it at the root of hiddenly.org

The Django app currently answers everything on hiddenly.org. The landing page should take over `/` only — API, websockets, media and admin keep going to Django.

In the nginx server block for hiddenly.org, add the static root and keep the existing Django locations:

```nginx
server {
    # ... existing listen / server_name / ssl lines ...

    # Landing page (static)
    root /var/www/hiddenly-site;
    index index.html;

    location = / {
        try_files /index.html =404;
    }
    location = /logo.png {
        try_files /logo.png =404;
    }

    # Everything the app uses stays on Django exactly as it is now:
    # location /api/    { proxy_pass ...; }
    # location /ws/     { proxy_pass ...; }   # websockets
    # location /media/  { ... }
    # location /admin/  { proxy_pass ...; }
}
```

Then:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## 3. Check

- https://hiddenly.org shows the landing page
- The mobile app still works (it only uses /api, /ws and /media — untouched)

## Updating the site later

Copy the new `index.html` over the old one and reload nothing — nginx serves the new file immediately.
