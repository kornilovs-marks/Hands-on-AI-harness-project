# Coffee Roulette

A framework-free HTML, CSS, and TypeScript visual prototype for a hands-on workshop. Vite is used only for development and building; no UI framework or runtime library is used.

## Run locally

Run `npm install`, then `npm run dev` and open the local URL shown in the terminal.

Run `npm run build` to type-check and build into `dist`. Run `npm run preview` to view that build.

## Prototype scope

- `public/members.csv` contains 20 fictional sample first names, with a `firstName` header. The frontend loads this file and displays every member.
- Edit the CSV to change the list; use one first name per line, up to 50 letters, apostrophes, or hyphens. Reload to see changes.
- Initially, a centered Shuffle button appears above the wide member list on a dark background.
- Shuffle reveals six fixed sample table cards and moves the member list into a narrow left column. At mobile widths, the list and cards stack to preserve readability.
- The sample table names match the reference design and are independent of CSV edits. Subsequent clicks keep the same preview; reload to return to the initial layout.
- There is no navbar, logo, download link, or decorative content. Screen-reader headings and status announcements remain available without adding visible clutter.
- No random shuffling, repeat-pair prevention, seating calculations, or pairing history is implemented.

Before implementing the algorithm, clarify the remainder rule: 20 people cannot fit into triples plus exactly one four-person table. Possible arrangements include four triples and two tables of four. Evenness alone does not determine seating.

## Deployment

Serve `dist` with a static HTTPS host. Vite's local development and preview servers bind to loopback by default and set restrictive CSP and other security headers. Configure equivalent headers on the production host, including HSTS (`max-age=31536000; includeSubDomains`) after ensuring HTTPS for all relevant subdomains. Use versioned asset caching in production and an appropriate cache policy for the member CSV. No cookies, analytics, remote fonts, or third-party browser requests are used.
