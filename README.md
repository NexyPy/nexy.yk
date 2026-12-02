# Nexy for Yidika

Nexy for Yidika runs a Nexy project in the Yidika language, with the same file routes, layouts and islands, compiled by `yidi` into one native binary.

Status: this repository holds the contract and the examples. Nothing runs yet, and this port depends on what Yidika can do today.

## The contract

1. A route is a file under `src/routes`. The path of the file is the URL, as in the Python port.
2. A `.nexy` file holds a Yidika frontmatter and a JSX-like template, the markup Yidika parses natively. `{ expression }` in the template is a Yidika expression.
3. A `layout.nexy` in a folder wraps the pages below it. It receives the page through `<slot />` and its metadata through `{metadata}`.
4. An island is a Yidika view compiled with the application, or a React, Preact, Vue, Svelte or Solid component served by the islands runtime. Both carry `client:load`, `client:idle`, `client:visible` or `client:only`.
5. `yidi` compiles the whole application to one native binary. Development mode keeps the interpreter for a reload under the time it takes to recompile.

Yidika parses the markup itself, so the frontmatter and the template are one language. The Nexy compiler adds the route, the metadata and the islands, and does not introduce a second template syntax.

## More than `.nexy`

A route file is only the visible part. The Python port also carries:

- **Routing rules**: dynamic segments, catch-all routes, layouts, and the reserved files `notfound.nexy`, `errors.nexy`, `loading.nexy`, `forbidden.nexy` and `unauthorized.nexy`. Redirects, rewrites, response headers, base path and CORS come from the config.
- **One tree, several view formats**: `.nexy` pages next to `.md`, `.mdx`, `.tsx`, `.jsx`, `.vue`, `.svelte` and Solid in the same `src/routes`, with typed props, slots and layouts.
- **Rendering modes**: server rendering, client rendering, islands with `client:*` hydration, ISR with `revalidate`, metadata per page, table of contents.
- **Actions**: a form posts to a handler that validates, executes and serializes, and the same form works without JavaScript. Origin protection is part of it.
- **Platform services**: sessions, authentication hooks, ORM and migrations, middleware, rate limits, trusted hosts, GZip and health checks.
- **Components**: `Image`, `Link`, `Audio`, `Video`, `Form`, `Import`, `Template` and `Vite`.
- **Operations**: the CLI (`dev`, `build`, `start`, `check`, `routes`, `format`, `test`, `new`, `init`, `add`, `migrate`, `skills`, `publish`, `telemetry`), the config settings, the sitemap and `robots.txt`, i18n, the dev toolbar, the browser error overlay and telemetry.
- **Modules**: `nexy-auth`, `nexy-jobs`, `nexy-storage` and `nexy-mail` are separate Python packages over the project database, published on the registry.

A port that compiles a page is a good start, not a port. The conformance suite has to cover each line above.

The modules are the furthest away: they are Python packages, and Yidika has its own registry (`@yidi/`) with almost no packages yet. A Yidika port would write them again, or call the Python ones across a process boundary.

## A page

`src/routes/posts/[slug].nexy`

```nexy
---
use { get_post } from "../../posts";
use { Metadata, not_found, set_metadata } from "nexy";

post = get_post(slug)?;
if (post == null) {
    return not_found();
}
set_metadata(Metadata { title: post.title, description: post.excerpt });
---
<article>
    <h1>{post.title}</h1>
    <p>{post.excerpt}</p>
    <Comments post_id={post.id} client:visible />
</article>
```

The compiler wraps the frontmatter in a function whose parameter is the route parameter: `[slug].nexy` gives `slug: str`.

## A layout

`src/routes/posts/layout.nexy`

```nexy
---
use { Vite } from "nexy";
---
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    {metadata.html()}
    <Vite />
</head>
<body>
    <SiteNav client:load />
    <main><slot /></main>
</body>
</html>
```

## What Yidika needs first

The language is young, and this port cannot be more capable than it. Three gaps decide the order of the work:

1. **Nullable narrowing.** The page above checks `post == null` before reading `post.title`. Yidika documents `?:` and `?.` but not a narrowing that follows a check, so the compiler would have to insert the unwrap itself until the language has it.
2. **Native route handlers.** Today a native handler is one `return` built from literals, `+`, `if` and `req.method`, `req.path`, `req.body`; parameters and bodies run in the interpreter only ([yidika#108](https://github.com/yidika-lab/yidika/issues/108)). A page that queries a database needs all of it in native code.
3. **Collections.** `map`, `filter` and `contains` are not in the language yet ([yidika#55](https://github.com/yidika-lab/yidika/issues/55)). A template that lists rows needs at least `for (row: rows)` and indexing.

The HTTP server itself exists: `net.Server` with `app.get`, `app.post` and typed `Response` values. JSON exists through `json.parse` and `json.stringify`, and packages exist through `@yidi/`.

## What the port reuses

- The route rules of the reference port: file path, layouts, metadata, `revalidate`, islands.
- The islands runtime for the JavaScript frameworks.
- The client pipeline, through `nexy-compiler` once it builds the assets of a project.

Everything that runs in the application is Yidika. The client stays JavaScript, because browsers do not run Yidika.

## Roadmap

1. Wait for the three language gaps above, or generate the workarounds in the compiler.
2. The route compiler: from `.nexy` to the module `yidi` builds, with the markup already in Yidika's own syntax.
3. The router and the layouts on `net.Server`, with the reserved files, redirects, rewrites and headers.
4. Server rendering, islands, metadata, ISR and actions.
5. CLI, config, i18n, sitemap, the dev toolbar, the error overlay and telemetry.
6. The four modules, or the boundary to the Python ones.
7. A conformance suite shared with the other ports, comparing the HTML each one renders.

## The other ports

- `nexy`: Python, the reference.
- `nexy.ts`: TypeScript and JavaScript, with a JSX template.
- `nexy.rs`: Rust, with the `view!` macro.

## License

MIT
