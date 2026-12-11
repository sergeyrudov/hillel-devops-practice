# shop

The end-to-end application of the "DevOps Engineer with AI" course. For now shop is only
a description and a repository structure; it becomes code in lesson 8.

## What it is

shop is a small online store: a web page with a product list, an API behind it and a database.
In the course it is the one application we take through Git → Linux → Docker → Kubernetes →
AWS → CI/CD → observability.

## Components

| Component | What it is | Port | What it does |
|---|---|---|---|
| web | nginx | <port> | serves the page on / and proxies /api/ to api:8000 |
| api | <language> | 8000 | /api/health, /api/products, /version |
| Postgres | <which course block it comes from> | 5432 | api connects via DATABASE_URL |

## How a request flows

- A request to / goes to web: nginx returns the page itself.
- A request to /api/products goes to web, nginx proxies it to api on port 8000,
  api reads the products from Postgres and returns JSON.

## What comes next

- Lessons 3–7: a Linux VM, the environment where shop will run.
- Lessons 8–9: shop becomes code and gets packaged into containers.
- Lessons 10–14: shop is described with declarative Kubernetes manifests.
