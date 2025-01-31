# Custom Error Pages

To enable custom error pages, add a folder containing your `html`, `js`, `css` files to `/app/error_pages` within the _go-proxy_ container. Note that subfolders are not considered.

**Instructions for Setup:**

- **Directory Structure:** Ensure that all files for error pages reside in the root directory of the `error_pages` folder.
- **Mount it to GoDoxy**

  ```yaml
  services:
    app:
      container_name: godoxy
      ...
      volumes:
        ...
        - ./error_pages:/app/error_pages
  ```

- **Using Links in HTML:** Any `<a>` tags (e.g., `<link>` for CSS) within your error pages must begin with `/$gperrorpage/`. For example:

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

- **Supported Actions:**
  - **Editing Files:** You can modify, rename, or delete files without restarting the application. Changes will be applied as soon as the page is refreshed.
- **Conditions for Serving the Error Page:**

  - **Non-Existent Route or Domain Mismatch**: If the requested route doesn't exist or doesn't match the `match_domains`, an error page will be served.
  - **HTTP Status Code Out of the 200-300 Range**: If the HTTP status code is not in this range and the content type is `text/html`, `application/xhtml+xml`, or `text/plain`, an error page will be served.
  - **Middleware Configuration**: Error pages can also be enabled for specific routes as a middleware.

- **Serving Error Pages from:**
  - The file matching `<statusCode>.html` if present.
  - Optionally, if no status-specific file exists, serve the `404.html` file.
  - If neither exists, the original response is returned.
