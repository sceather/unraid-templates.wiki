## [Dockhand](https://github.com/sceather/unraid-templates/blob/main/Dockhand.xml)

<img align="left" src="https://raw.githubusercontent.com/Finsys/dockhand/refs/heads/main/static/logo-light.webp" width="75" />

Dockhand is a powerful, intuitive Docker platform. Free for homelabs, ready for enterprise. SQLite by default, runs on a Raspberry Pi, zero telemetry, free forever. Self-host everything without the complexity.<br/><br/>  


### Features
* Container Management: Start, stop, restart, and monitor containers in real-time
* Compose Stacks: Visual editor for Docker Compose deployments
* Git Integration: Deploy stacks from Git repositories with webhooks and auto-sync
* Multi-Environment: Manage local and remote Docker hosts
* Terminal & Logs: Interactive shell access and real-time log streaming
* File Browser: Browse, upload, and download files from containers
* Authentication: SSO via OIDC, local users, and optional RBAC (Enterprise)

### Tech Stack
- Base: own OS layer built from scratch using Wolfi packages via apko. Every package is explicitly declared in the Dockerfile.
- Frontend: SvelteKit 2, Svelte 5, shadcn-svelte, TailwindCSS
- Backend: Bun runtime with SvelteKit API routes
- Database: SQLite or PostgreSQL via Drizzle ORM
- Docker: direct docker API calls.


### Links  
- Website: https://dockhand.pro  
- Documentation: https://dockhand.pro/manual  
- Project: https://github.com/Finsys/dockhand


## [selfh.st Icons](https://github.com/sceather/unraid-templates/blob/main/Dockhand.xml)

<img align="left" src="https://github.com/selfhst/icons/blob/main/svg/selfh-st.svg" width="75" />

selfh.st/icons is a collection of logos and icons for self-hosted (and non-self-hosted) software. The collection is available for browsing via the directory at [selfh.st/icons](https://selfh.st/icons) and served to users directly from this repo using the jsDelivr content delivery network. To self-host the collection, users should refer to the [repository's wiki](https://github.com/selfhst/icons/wiki).<br/><br/>

## Formats

When available, SVG icons are used as the starting point for all icon formats. Otherwise, PNG is used.

| Format | Availability |
| --- | :---: |
| SVG  | Most |
| PNG | All |
| WebP | All |
| AVIF | All |
| ICO<sup>1</sup> | All |

<sup>1</sup>Includes the following sizes: 16x16, 32x32, 48x48, 64x64, 128x128

## Custom Colors

By default, the directory provides SVG icons (when available) in standard, dark, and light colors. Users looking to display the icons using colors of their choice can become a [paid member of selfh.st](https://selfh.st/perks) or [deploy the collection themselves](https://github.com/selfhst/icons/wiki).