# Routes

**[Nederlandstalige README: klik hier](#nederlands)**

## English

TanStack Start uses **file-based routing**. Every `.tsx` file in this directory
defines a route. Do **not** create `src/pages/`, `src/routes/_app/index.tsx`, or
`app/layout.tsx` — those are Next.js / Remix conventions. The only root layout
is `src/routes/__root.tsx`.

### Conventions

| File                     | URL                                                     |
| ------------------------ | ------------------------------------------------------- |
| `index.tsx`              | `/`                                                     |
| `about.tsx`              | `/about`                                                |
| `users/index.tsx`        | `/users`                                                |
| `users/$id.tsx`          | `/users/:id` (dynamic — bare `$`, no curly braces)      |
| `posts/{-$category}.tsx` | `/posts/:category?` (optional segment)                  |
| `files/$.tsx`            | `/files/*` (splat — read via `_splat` param, never `*`) |
| `_layout.tsx`            | layout route (renders children via `<Outlet />`)        |
| `__root.tsx`             | app shell — wraps every page; preserve `<Outlet />`     |

`routeTree.gen.ts` is auto-generated. Don't edit it by hand.

## Nederlands

TanStack Start gebruikt **routering op basis van bestanden**. Elk `.tsx`-bestand in deze map definieert een route. Maak geen `src/pages/`, `src/routes/_app/index.tsx` of `app/layout.tsx` aan: dat zijn conventies van Next.js en Remix. `src/routes/__root.tsx` is de enige hoofdindeling.

### Conventies

| Bestand | URL | Betekenis |
| --- | --- | --- |
| `index.tsx` | `/` | Hoofdpagina |
| `about.tsx` | `/about` | Gewone pagina |
| `users/index.tsx` | `/users` | Index in een submap |
| `users/$id.tsx` | `/users/:id` | Dynamisch segment met `$`, zonder accolades |
| `posts/{-$category}.tsx` | `/posts/:category?` | Optioneel segment |
| `files/$.tsx` | `/files/*` | Restpad, te lezen via `_splat` en niet via `*` |
| `_layout.tsx` | — | Indeling met `<Outlet />` voor onderliggende routes |
| `__root.tsx` | — | Omhult alle pagina's; behoud `<Outlet />` |

`routeTree.gen.ts` wordt automatisch gegenereerd. Pas het niet handmatig aan.
