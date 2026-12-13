# Project Architecture Overview

Architecture notes for my public projects. Each project repo has its own `ARCHITECTURE.md` with details.

| Project | What it is | Stack | Shows |
| --- | --- | --- | --- |
| [Catalog](https://github.com/Tylerchristensen100/Catalog) | University program/course catalog with admin dashboard | Go, templ, GORM, MySQL, React, Zitadel SSO, nginx, Docker | Full-stack product, SSO, SSR, tests |
| [ObjectStorageBrowser](https://github.com/Tylerchristensen100/ObjectStorageBrowser) | Web UI for S3-compatible storage | Go, Vue 3, Helm, GitHub Actions | Cloud/S3, CI/CD, Kubernetes packaging |
| [k3s-cluster](https://github.com/Tylerchristensen100/k3s-cluster) | GitOps config for a home Kubernetes cluster | k3s, Fleet, Traefik, cert-manager, Sealed Secrets, Cloudflare Tunnel | DevOps, security, infrastructure as code |
| [Request_Listener](https://github.com/Tylerchristensen100/Request_Listener) | Live request inspector over WebSockets | Go, Vue | Concurrency, real-time systems |
| [iCal](https://github.com/Tylerchristensen100/iCal) | Go library for iCalendar (.ics) generation | Go | Library design, RFC 5545, testing |
| [iCal_VTIMEZONE](https://github.com/Tylerchristensen100/iCal_VTIMEZONE) | Generates VTIMEZONE data for every IANA zone | Python, with examples in 5 languages | Data generation, cross-language tooling |
| [CSV_API](https://github.com/Tylerchristensen100/CSV_API) | CSV to JSON API with sort and filter | Go (stdlib only), OpenAPI | Clean API design |
| [HeartRate](https://github.com/Tylerchristensen100/HeartRate) | Fitbit heart-rate export processor and grapher | Go, Python | CLI tooling, data pipelines |
| [Somali_Localizations](https://github.com/Sababi-Institute/Somali_Localizations) | Flutter localization delegates for Somali | Dart/Flutter | Open-source i18n contribution |
| [ChangeNotifier](https://github.com/Tylerchristensen100/ChangeNotifier) | Email-on-change setup UI for Google Sheets | Google Apps Script | Workflow automation |
| [Portfolio site](https://github.com/Tylerchristensen100/Tylerchristensen100.github.io) | Personal portfolio | React 19, Vite, Tailwind 4, GitHub Actions | Frontend, deployment |
| [wellness-wheel](https://github.com/Tylerchristensen100/wellness-wheel) | Interactive wellness wheel widget | Vanilla JS, SCSS | Accessible UI component |

Common patterns across the Go services: thin `main.go`, `internal/` packages split by responsibility, a shared `App` struct for dependency injection, a `net/http` mux with a middleware stack, `/healthz` endpoints, OpenAPI/Swagger docs, and multi-stage Docker builds.
