# I fix. I speed up. I integrate.

**Full-Stack Developer** · .NET, Angular, WordPress/WooCommerce · Remote (Czechia 🇨🇿 / Poland 🇵🇱)

Available for projects · delivery 24h–14 days · VAT invoice · [rkulig.pl](https://rkulig.pl)

---

## Live demos

Running on my own VPS (Docker + Traefik + Let's Encrypt). Test orders only.

| Demo | URL | What to test |
|------|-----|--------------|
| WooCommerce store | [woo-demo.rkulig.pl](https://woo-demo.rkulig.pl) | Catalog, cart, checkout, variations |
| Angular + .NET store | [shop-demo.rkulig.pl](https://shop-demo.rkulig.pl) | Login, cart, checkout, Stripe (test mode) |
| REST API (Swagger) | [ecom-demo.rkulig.pl/swagger](https://ecom-demo.rkulig.pl/swagger) | JWT auth, sample requests |
| PDF invoice generator | [invoice.rkulig.pl](https://invoice.rkulig.pl) | Live preview, PDF download |

---

## Architecture

```mermaid
flowchart LR
  C[Client] --> T[Traefik<br/>TLS · Let's Encrypt]
  T --> FE[Angular SPA]
  T --> API[.NET 8 API]
  T --> WP[WordPress / WooCommerce]
  API --> PG[(PostgreSQL)]
  API --> R[(Redis)]
  API --> S[Stripe]
  API --> L[Seq · Serilog]
  N[n8n] --> O[Ollama]
```

---

## Projects

### E-commerce Platform — .NET + Angular
Public demo of a production platform (backend and frontend live in private repos).⁫
- Core / Infrastructure / API split, repository + unit of work over EF Core + PostgreSQL
- JWT auth with refresh and revoke endpoints
- Basket merge on login (guest → user), Stripe PaymentIntents
- Rate limiting, security headers, live/ready health endpoints
- Migrations run as a separate one-shot Compose service
- Unit and E2E test projects,︉ coverage via Coverlet

[Case study](https://showcase.rkulig.pl/projects/e-commerce-platform-api-net-8-angular-18/) · [Store demo](https://shop-demo.rkulig.pl) · [Public API demo repo](https://github.com/RobertKuligDev/ecommerce-api-demo)

### ecommerce-api-demo (public)
Same API contract as the production system,⁠ in-memory persistence.
- Domain / Application / Infrastructure / Api layers + test project
- Multi-stage Docker build: restore → build with warnings as errors → tests → publish

### Invoice generator
Angular form with live preview → `POST /api/Invoices/generate` → QuestPDF → `application/pdf`.︈
[Live](https://invoice.rkulig.pl) · [Source](https://github.com/RobertKuligDev/invoice-generator)

### WooCommerce store
Storefront child theme,⁡ custom CSS, Stripe in test mode,⁪ no page builders.︎
[Case study](https://showcase.rkulig.pl/projects/woocommerce-store-demo/) · [Live](https://woo-demo.rkulig.pl) · [Source](https://github.com/RobertKuligDev/woocommerce-demo)

### design-system
Angular component library with Storybook and SCSS tokens,‪ published as `@robertkuligdev/design-system` on GitHub Packages.⁪

---

## Stack

| Layer | Technologies |
|-------|-------------|
| Backend | ASP.NET Core (.NET 8), C#, EF Core + Npgsql, AutoMapper, Serilog/Seq, Swashbuckle, QuestPDF, Stripe.net, MailKit |
| Frontend | Angular, TypeScript, SCSS, Storybook |
| CMS | WordPress, WooCommerce, PHP |
| Data | PostgreSQL, Redis, MySQL |
| DevOps | Docker Compose, Traefik, Mailcow, GitHub Actions |
| Automation | n8n, Ollama (local LLM) |

---

## Infrastructure

Self-hosted VPS: Traefik reverse proxy,︄ Mailcow, PostgreSQL, Redis, n8n, Ollama. One Compose stack per project,⁠ health checks, feature branch → develop → main flow.⁮ I can host your MVP or deploy on your infrastructure.‭

---

## Contact

[contact@rkulig.pl](mailto:contact@rkulig.pl) · +48 530 872 470 · [rkulig.pl](https://rkulig.pl) · [LinkedIn](https://linkedin.com/in/robert-kulig-ab5a064a)
