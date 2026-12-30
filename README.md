# Portfolio API
[![Release](https://github.com/mfigueroa23/portfolio-api/actions/workflows/release.yaml/badge.svg)](https://github.com/mfigueroa23/portfolio-api/actions/workflows/release.yaml)
[![Security](https://github.com/mfigueroa23/portfolio-api/actions/workflows/security.yaml/badge.svg)](https://github.com/mfigueroa23/portfolio-api/actions/workflows/security.yaml)
[![Version](https://img.shields.io/github/v/release/mfigueroa23/portfolio-api)](https://github.com/mfigueroa23/portfolio-api/releases/latest)
[![License: MIT](https://img.shields.io/github/license/mfigueroa23/portfolio-api)](LICENSE)

REST API behind [marco.figueroa-sanchez.com](https://marco.figueroa-sanchez.com), my personal portfolio. It serves the site's content in English and Spanish, and gives its admin panel everything needed to edit that content without a new release.

**[Live site](https://marco.figueroa-sanchez.com)** · **[Web repository](https://github.com/mfigueroa23/portfolio-web)** · **[Panel repository](https://github.com/mfigueroa23/portfolio-panel)** · **[API reference](docs/api.md)**

## Features
- **Bilingual content**: projects, experience, blog posts, certifications and more, with English as the fallback for untranslated items.
- **Drafts and publishing** for projects and posts, plus a feed of the latest posts.
- **Markdown rendering** with syntax highlighting, table of contents, reading time and Mermaid blocks.
- **File library** for images and PDFs, which reports where each file is used.
- **Contact form and testimonials**, with email notifications and owner review before a testimonial is published.
- **Google sign-in** limited to a single owner account.

## Tech stack
| Area | Technology |
|---|---|
| Runtime | Node.js 26, TypeScript |
| Framework | NestJS 12 |
| Database | PostgreSQL, Prisma 7 |
| Testing | Vitest, Supertest |
| Code quality | oxlint, Prettier, SonarQube Cloud |
| Delivery | Docker, GitHub Actions, Kubernetes |

## Architecture
```mermaid
flowchart LR
    visitor([Visitor]) --> web[Web<br/>Angular SSR]
    owner([Owner]) --> panel[Panel<br/>Next.js]
    web --> api[API<br/>NestJS]
    panel --> api
    web --> agent[AI assistant]
    panel -. sign-in .-> google[Google Identity]
    api --> db[(PostgreSQL)]
    api --> brevo[Brevo<br/>email]
    style api stroke:#20b2a6,stroke-width:3px
```

Each feature is a NestJS module in `src/app/`, with its controller, service, DTOs and unit tests together. The end-to-end tests are in `test/` and the database schema in `prisma/`.

### Technical decisions
- **One Markdown renderer.** The API renders the HTML for both the site and the panel preview, so what the owner previews is what visitors see. Raw HTML is never rendered, so a post cannot inject scripts.
- **Configuration in the database.** Application secrets and allowed CORS origins are read from PostgreSQL each time they are needed, without a cache, so changing them needs no redeploy.
- **Rate limits that survive restarts.** Sign-in, contact and testimonial requests are counted per IP in PostgreSQL, before their body is parsed, so malformed requests count too.
- **End-to-end tests without a database.** They run the full application over an in-memory Prisma fake, so they are fast and need no setup.

## Getting started
You need Node.js 26, pnpm 12 and PostgreSQL.

1. Clone the repository and install the dependencies:
   ```bash
   git clone https://github.com/mfigueroa23/portfolio-api.git
   cd portfolio-api
   pnpm install
   ```
2. Create a role and a database. The role needs `CREATEDB` only for `prisma migrate dev`:
   ```sql
   CREATE ROLE portfolio_api LOGIN CREATEDB PASSWORD '<password>';
   CREATE DATABASE portfolio_api OWNER portfolio_api;
   ```
3. Copy the environment file and set your values:
   ```bash
   cp .env.example .env
   ```
   | Variable | Description |
   |---|---|
   | `DATABASE_URL` | PostgreSQL connection string |
   | `SHADOW_DATABASE_URL` | Shadow database, only for `prisma migrate dev` |
   | `PORT` | Optional, `3000` by default |
4. Apply the migrations and start the server:
   ```bash
   pnpm prisma migrate deploy
   pnpm start:dev
   ```
5. Check that it answers:
   ```bash
   curl http://localhost:3000
   # {"status":"ok"}
   ```

### Application settings
To sign in, send emails or call the API from a browser, add these rows to the database:
```sql
INSERT INTO property (key, value) VALUES ('jwt_secret', '<random secret>');
INSERT INTO cors_origin (origin, enabled) VALUES ('http://localhost:4200', true);
```
| `property` key | Used for |
|---|---|
| `jwt_secret` | Signing the access tokens |
| `google_client_id` | Google sign-in |
| `admin_google_email` | The only Google account allowed to sign in |
| `brevo_api_key` | Sending the contact and testimonial emails |

## Commands
| Command | Description |
|---|---|
| `pnpm start:dev` | Run in watch mode |
| `pnpm build` | Generate the Prisma client and compile to `dist/` |
| `pnpm start:prod` | Run the compiled build |
| `pnpm test` | Unit tests |
| `pnpm test:e2e` | End-to-end tests |
| `pnpm test:cov` | Unit tests with coverage |
| `pnpm lint` | Lint with oxlint |
| `pnpm format` | Format with Prettier |
| `pnpm prisma migrate dev --name <name>` | Create and apply a migration |

To run it with Docker, build the application first, because the image copies `dist/`:
```bash
pnpm build
docker build -t portfolio-api .
docker run --env-file .env -p 3000:3000 portfolio-api
```
Inside the container `localhost` is the container itself, so `DATABASE_URL` must point to a host it can reach.

## Testing and CI/CD
- **Testing**, on every pull request: lint, format, unit and end-to-end tests, and build.
- **Security**, on pull requests and daily: CodeQL, SonarQube Cloud, OSV-Scanner, Dependency Review and Docker Scout. Critical and high findings fail the build.
- **Release**, on every push to `main`: builds the `amd64` and `arm64` image, scans it, tags it with the `package.json` version and deploys it to Kubernetes by digest.

## Security
Please report vulnerabilities privately, as described in [SECURITY.md](SECURITY.md).

## Author
**Marco Figueroa**, software engineer and system administrator in Santiago, Chile.

[Website](https://marco.figueroa-sanchez.com) · [LinkedIn](https://www.linkedin.com/in/mfigueroa23) · [marco@figueroa-sanchez.com](mailto:marco@figueroa-sanchez.com)

## License
[MIT](LICENSE) © 2026 Marco Antonio Figueroa Sanchez
