# Rahul Soni · Developer portfolio

A space-themed portfolio built with React and Vite. Visitors can browse projects, explore a timeline and use an interactive terminal. A canvas starfield and custom audio effects tie the sections together.

## Run locally

Use Node.js 22.12 or newer and npm. From the project root, install the locked dependencies and start Vite.

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. For the contact API, run `npm run server` in a second terminal. The [Vite proxy](vite.config.js) forwards API requests to the Express server on port 5000.

## Customize the site

| Change | Source |
| --- | --- |
| Featured work | [ProjectsSection.jsx](src/components/ProjectsSection.jsx) |
| Terminal commands | [TerminalSection.jsx](src/components/TerminalSection.jsx) |
| Starfield | [StarfieldCanvas.jsx](src/components/StarfieldCanvas.jsx) |
| Contact handling | [Express server](server/index.js) |

For email delivery, configure the server environment with `NOTIFICATION_EMAIL` and the SMTP settings read by the server. Keep mail credentials on the server.

## Build and deployment

Run `npm run build` to generate the static site in `dist/`. The [Pages workflow](.github/workflows/deploy.yml) publishes the frontend. The Express API needs a separate Node.js host and routing for API requests in production.
