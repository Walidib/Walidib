## Hi, I'm Walid 👋
 
I'm a senior back-end engineer in London with 9 years' experience building platforms people depend on: payments, CRM and data integrations, and queue-driven pipelines. For the last four years I've led development of WWF-UK's supporter platform, where supporters donate, adopt animals and join.
 
I'm now building in **Python**, with the same standards I hold at work: strict typing, real tests, CI and privacy by design.
 
### 🔨 What I'm building
 
**[career-hub](https://github.com/Walidib/career-hub)**: my personal site, built from scratch in Flask. Recruiters can view my CV and book a call without creating an account.
- PostgreSQL exclusion constraints and advisory locks stop double bookings, even when two people book at the same moment
- Typed throughout with `mypy --strict`; Hypothesis property tests across British Summer Time changes
- Security first: argon2id, CSRF tokens, a strict Content Security Policy, rate limiting, and personal data deleted after each call
- GitHub Actions running ruff, mypy, secret scanning and tests with a 90% coverage gate
**Live pub quiz** (in progress): a real-time quiz where players join on their phones with a code and answer timed questions.
- Django platform, FastAPI game API and a framework-free, typed game core behind ports and adapters
- Runs on local Kubernetes with Kafka and Redis, and on serverless AWS (Lambda, DynamoDB, Step Functions, EventBridge)
- Stripe billing in test mode, with webhooks and idempotency
### 🧰 Tools I work with
 
- **Python:** Flask · FastAPI · Django · SQLAlchemy · Pydantic · pytest · Hypothesis · mypy · ruff · uv
- **Also:** PHP 8 · Symfony · React · JavaScript · SQL
- **Data:** PostgreSQL · MySQL · Redis
- **Delivery:** Docker · GitHub Actions · AWS · Azure · Sentry
- **AI-assisted development:** Claude Code, every day, with tests and review as gates
### 📈 Highlights from work
 
- Built an in-page React checkout that **lifted WWF-UK's donation conversion by 5%** (A/B tested)
- Designed the back end of WWF-UK's checkout redesign so the server sets every payment amount and completing an order is safe to retry
- **Cut page load times by 20%** for London Marathon Events with a caching layer in front of a data warehouse
### 🌱 Currently learning
 
AWS, towards the **AWS Certified Developer – Associate** exam in January 2027.
 
### 🎓 Education
 
MSc Data Science and Analytics (Distinction) · BSc Computer Science · Microsoft Python Development Professional Certificate
 
### 📫 Get in touch
 
[LinkedIn](https://www.linkedin.com/in/walid-ibrahim-748a6b135/)
 
