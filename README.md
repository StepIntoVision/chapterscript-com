# chapterscript.com

This site introduces two open source projects from [Step Into Vision](https://stepinto.vision),
the **ChapterScript** format and the **ChapterPlayer** runtime.

Hostinger serves the HTML, CSS, and JavaScript directly. The site has no build step.
Google Fonts supplies Space Grotesk, Inter, and JetBrains Mono.
The homepage form uses PHP and MariaDB. It works with or without JavaScript.

## Local development

Serve the repository from the domain root. Use Laravel Herd at
`http://chapterscript.test/` if you have that site configured.
Start a standalone preview from the repository root with this command.

```sh
php -S 127.0.0.1:8080
```

Open [the local homepage](http://127.0.0.1:8080/). The preview does not need a database.
Run `node tests/early-access-browser.mjs` to test the form locally without a database.
That test uses Chrome and simulates server responses.

## Hostinger deployment

Hostinger automatically deploys changes from `main` in `StepIntoVision/chapterscript-com`.
GitHub Pages can display the same HTML, but it cannot run the PHP form.

| File or directory | Purpose |
| --- | --- |
| `index.html`, `format.html`, `player.html`, `404.html` | Public pages |
| `assets/` | Images, [site styles](assets/css/site.css), [page interactions](assets/js/site.js), and the [form script](assets/js/early-access.js) |
| `api/` | [Form endpoint](api/early-access.php) and [validation and database functions](api/early-access-lib.php) |
| `.htaccess` | Security headers, Markdown access restrictions, and the custom 404 page |
| `setup/`, `tests/` | Database setup and local tests |
| `CNAME`, `.nojekyll` | GitHub Pages settings |

Copy the public pages, `assets/`, and `api/` into `public_html/` for a manual deployment.
Merge the repository’s [access rules](.htaccess) with the Hostinger rules.
Preserve the HTTPS redirect. Keep setup files, tests, Git metadata, and documentation private.

### Configure a new host

1. Enable PHP 8.2 or later with PDO MySQL.
2. Enable PHP error logging. Disable public error messages.
3. Create a separate ChapterScript database and database user.
4. Import [the schema](setup/schema.sql) into the empty database with phpMyAdmin.
5. Create the `private/` directory beside `public_html/`.
6. Copy [the configuration example](setup/config.example.php) to `private/config.php`.
7. Enter the full database name, username, password, and host in the private file.
8. Set `rate_limit_secret` to the output of `php -r 'echo bin2hex(random_bytes(32)), PHP_EOL;'`.
9. Keep both production HTTPS origins in `allowed_origins`.
10. Restrict access to the private file to the hosting account and PHP process.
11. Configure database backups.

Keep credentials and the secret outside Git and the public directory.
Add the exact HTTPS origin of any temporary site without a path or trailing slash.
Remove that origin after testing.

## Test the form

### Check the connection without saving an application

Open [the homepage](https://chapterscript.com/#early-access) in the affected browser.
Run this code in the developer console. It sends an empty POST and leaves the form fields intact.
Each attempt that reaches the rate limiter counts toward the limit.

```js
(async () => {
  const endpoint = document.querySelector('#access-form')?.dataset.endpoint;
  if (endpoint !== '/api/early-access.php') {
    throw new Error('Open the ChapterScript homepage before running this test.');
  }

  const response = await fetch(endpoint, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', Accept: 'application/json' },
    body: '{}',
    mode: 'same-origin',
    cache: 'no-store',
  });
  const data = await response.json().catch(() => null);
  const reachedValidation = response.status === 422 && data?.ok === false &&
    ['name', 'email', 'story'].every(field => typeof data.errors?.[field] === 'string');

  console.table({
    host: location.host,
    status: response.status,
    server: response.headers.get('server'),
    platform: response.headers.get('platform'),
    contentType: response.headers.get('content-type'),
    redirected: response.redirected,
    reachedValidation,
  });
})();
```

| Result | Meaning |
| --- | --- |
| `422` and `reachedValidation: true` | PHP connected to the database, checked the rate limit, and rejected the empty fields as expected. |
| `405` on POST | Check the remote address and response headers in the Network tab. |
| `403` from the form | Check the page origin against `allowed_origins`. |
| `429` from the form | Wait for the interval in the `Retry-After` header. |
| `503` from the form | Check the PHP error log for `[chapterscript early access]` and the failing stage. |

Opening the endpoint directly sends a GET. The PHP handler always returns `405` for GET.

After a DNS change, a browser can keep using the previous server.
During the move, GitHub Pages returned `405` with `Server: Varnish` on POST.
Hostinger returned `Server: LiteSpeed` and `Platform: hostinger`.
Both servers displayed the latest homepage. Compare the remote address with the current Hostinger address.
Try a fresh browser session if they differ.

### Verify a saved application

Submit the form with a new test email address.
Check for the matching row in `early_access_applications` through phpMyAdmin.
A repeat submission with the same email preserves the original answers and consent.
The form sends no automatic email.
