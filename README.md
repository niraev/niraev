### Hi, I'm Mert 👋

I'm a computer engineer from Ankara, Türkiye. I build trading and fintech software, and I'm working towards consumer payments at scale.

- 🔭 **Qube Solutions Lab** is the name I use for my products:
  - **AutoQube**: a non-custodial crypto trading automation platform, now in closed beta (FastAPI, PostgreSQL, Redis, React Native)
  - **VisionQube**: an AI app that reads trading screenshots, feeding a liquidation-risk planner (Node.js, PostgreSQL, OpenAI API, MCP)
  - **DCAQube**: a liquidation-aware DCA planner for crypto futures on the web, mobile and Telegram
- 🌱 I'm learning **Go** by building the pieces of a pay-later company: [installments](https://github.com/niraev/go-installments-api), [a ledger](https://github.com/niraev/go-ledger), [checkout decisions](https://github.com/niraev/go-checkout-risk) and [reconciliation](https://github.com/niraev/go-reconcile).
- 📈 I've run my own Python trading engine on Binance Futures since 2023, triggered by TradingView alerts.
- 🧪 Those services run on [Kubernetes](https://github.com/niraev/payments-platform), have a [web dashboard](https://niraev.github.io/merchant-dashboard/) and a [support agent](https://github.com/niraev/support-agent).
- 🤖 I work AI-first with Claude Code.
- 🎓 I studied Computer Engineering at Atılım University. All courses were taught in English.

#### Featured

| Project | What it shows |
|---|---|
| [go-installments-api](https://github.com/niraev/go-installments-api) | Go + PostgreSQL payments API: idempotency, row locking, transactional outbox, HMAC-signed webhooks, CI with the race detector |
| [payments-platform](https://github.com/niraev/payments-platform) | The Go services on Kubernetes, with alerts that CI tests by breaking things on purpose. Terraform for AWS (tested, not deployed) |
| [merchant-dashboard](https://github.com/niraev/merchant-dashboard) | React + TypeScript dashboard for the payments API: orders, payment schedules, webhook retries. [Live demo](https://niraev.github.io/merchant-dashboard/) |
| [support-agent](https://github.com/niraev/support-agent) | AI support agent in Python: checked citations, MCP tools, and search chosen by measuring it |
| [dcaqube-e2e](https://github.com/niraev/dcaqube-e2e) | End-to-end tests for my own product: Playwright for the web, Maestro for iOS |
| [go-ledger](https://github.com/niraev/go-ledger) | Double-entry ledger in Go + PostgreSQL: database-enforced balancing, append-only history, deadlock-free locking |
| [go-checkout-risk](https://github.com/niraev/go-checkout-risk) | Checkout approval engine in Go: parallel checks under one deadline, atomic credit limits, reason codes |
| [go-reconcile](https://github.com/niraev/go-reconcile) | Go CLI that finds every difference between payment records and a processor's settlement file |
| [autoqube-showcase](https://github.com/niraev/autoqube-showcase) | Architecture of my closed-beta trading automation platform: FastAPI, Postgres, Redis, React Native, Stripe + RevenueCat |
| [dcaqube-showcase](https://github.com/niraev/dcaqube-showcase) | One calculation core shared by web, iOS/Android and a Telegram Mini App |
| [visionqube-showcase](https://github.com/niraev/visionqube-showcase) | An AI vision pipeline that requires evidence for every value it reads |
| [TrustMe](https://github.com/niraev/TrustMe) | Graduation project: Android exam attendance with face recognition |

**Languages:** Python · TypeScript · Go · SQL · Java · C# · C/C++<br>
**Backend & data:** FastAPI · Node.js · PostgreSQL · Redis · webhooks · MCP<br>
**Frontend & testing:** React · Playwright · Maestro<br>
**Infrastructure:** Docker · Kubernetes · Prometheus · Grafana · Terraform · GitHub Actions<br>
**Mobile:** React Native · Android (Java)

📫 [LinkedIn](https://www.linkedin.com/in/merttellioglu) · mertelioglu@gmail.com
