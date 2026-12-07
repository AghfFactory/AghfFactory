# New Harmony — one Next.js app serving every client storefront at runtime

**Built by Aryan Aghelifar at Turpal.** New Harmony is the storefront platform behind Turpal's client sites. Instead of building and deploying a separate site per client, one Next.js application renders every client's site at runtime.

Public proof: https://www.turpal.com/

## The problem

The previous storefront needed a build per client. Every new client, content change, or template fix meant another build-and-deploy cycle, and each client's site could drift from the others. The platform needed one codebase that could serve many sites, publish content changes without a rebuild, and still show drafts safely before they go live.

## What I built

- **Runtime site resolution by hostname.** A single Next.js 16 App Router application in TypeScript picks the site from the hostname and renders its published release — or its draft on a preview host. There is no database in the storefront and no build per client.
- **Routing for host, site, locale, and preview.** A proxy layer resolves host to site, locale, and preview state, with routes under a site/locale segment and a reusable template system underneath.
- **Content through an API.** Site content lives in a separate sites module and reaches the storefront through its API, so new sites go live from configuration and content rather than a new deployment. The editing panel is a separate project that writes through the same API.
- **Shared cache across containers.** A Redis-backed shared Next.js cache handler means a publish refreshes every container at once, instead of each instance serving its own stale copy.
- **Production delivery.** The app ships as a Docker Swarm stack behind a Caddy gateway. GitLab CI runs checks and builds, deploys, publishes a manifest, and purges the Cloudflare cache.
- **A local stand-in for development.** A dev-only mock implements the sites API locally, so the storefront can be developed and tested without the production content service. It is never deployed.

## Result

One application replaced the build-per-client storefront: client sites are served from a single runtime, drafts preview on their own hosts, and publishing is a content operation with a shared-cache refresh rather than a per-client rebuild.

## Stack

Next.js 16 (App Router), React, TypeScript, Node.js, Redis, Docker Swarm, Caddy, GitLab CI, Cloudflare.

## Limits of this write-up

New Harmony is a production system at Turpal; this case study describes its architecture without proprietary code. Content editing happens in a separate panel project, and the local sites mock is a development stand-in only.
