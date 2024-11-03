# Custom Error Pages

To enable custom error pages, mount a folder containing your `html`, `js`, `css` files to `/app/error_pages` of _go-proxy_ container **(subfolders are ignored, please place all files in root directory)**

Any path under `error_pages` directory (e.g. `href` tag), should starts with `/$gperrorpage/`

Example:
```html
<html>
<head>
    <title>404 Not Found</title>
    <link type="text/css" rel="stylesheet" href="/$gperrorpage/style.css" />
</head>
<body>
    ...
</body>
</html>
```

Hot-reloading is **supported**, you can **edit**, **rename** or **delete** files **without restarting**. Changes will be reflected after page reload

Error page will be served if:

- route does not exist or domain does not match any of `match_domains`

or 

- status code is not in range of 200 to 300, and
- content type is `text/html`, `application/xhtml+xml` or `text/plain`

or 

- enabled in routes as a middleware

Error page will be served from:

- file `<statusCode>.html` if exists
- otherwise `404.html` if exists
- else original response will be served
