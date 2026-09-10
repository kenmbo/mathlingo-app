# Cloud Deployment Plan

## Architecture
```plaintext
                       DNS
                        │
          ┌─────────────┴─────────────┐
          │                           │
  www.website.com              api.website.com
          │                           │
          ▼                           ▼
 ┌──────────────────┐       ┌───────────────────┐
 │ Static frontend  │       │ Docker container  │
 │                  │ HTTPS │                   │
 │ React + Vite     ├──────►│ Django/Flask      │
 │                  │       │ Gunicorn          │
 │ Global CDN       │       │                   │
 └──────────────────┘       └────────┬──────────┘
                                     │
                              Private network
                                     │
                              ┌──────▼──────┐
                              │ PostgreSQL  │
                              │             │
                              │ Managed DB  │
                              └─────────────┘
```

## Choices

| Provider         | Chicago proximity           | Ease          | Free trial possibility          | Small paid setup  | Scale later           |
| ---------------- | --------------------------- | ------------- | ------------------------------- | ----------------- | --------------------- |
| **DigitalOcean** | **Kansas City**             | Excellent     | Frontend free                   | **~$20–25**       | Excellent             |
| **Render**       | **Ohio**                    | **Easiest**   | **Full stack temporarily free** | ~low-$20s         | Excellent             |
| **Railway**      | Virginia                    | **Very easy** | Limited/free credits            | Usage based       | Excellent             |
| **Fly.io**       | Strong regional network     | Moderate      | Limited                         | DB makes it ~$40+ | Excellent             |
| AWS/GCP/Azure    | Excellent                   | Complex       | Credits/free tiers              | Variable          | Essentially unlimited 

### Digital Ocean
DigitalOcean, Kansas City (`mkc1`)
[https://www.digitalocean.com/pricing/app-platform](https://www.digitalocean.com/pricing/app-platform)

```plaintext
MathLingo Frontend
└── App Platform Static Site
    └── $0/month

MathLingo API
└── App Platform
    └── Docker/Django
    └── $5–10/month

PostgreSQL
└── Managed PostgreSQL
    └── from $15/month
```

Django 512 MiB:
| Component                       | Approx. monthly |
| ------------------------------- | --------------: |
| React/Vite frontend             |              $0 |
| Django/Flask container, 512 MiB |              $5 |
| Managed PostgreSQL              |             $15 |
| **Total hosting**               |  **~$20/month** |

Django 1 GiB:
| Component  | Approx. monthly |
| ---------- | --------------: |
| Frontend   |              $0 |
| Backend    |             $10 |
| PostgreSQL |             $15 |
| **Total**  |  **~$25/month** |

### Render
Render, Ohio
[https://render.com/pricing](https://render.com/pricing)

```plaintext
Static Site
├── React/Vite
└── free

Web Service
├── Docker
├── Flask/Django
└── Starter

Render Postgres
└── Managed PostgreSQL
```

The smallest paid Postgres compute tier, `Basic-256mb`, is currently $6/month, with database storage billed separately at $0.30/GB/month.

### Railway
US West  → California
US East  → Virginia

[https://docs.railway.com/pricing/plans#plans](https://docs.railway.com/pricing/plans#plans)

```plaintext
Project: MathLingo
├── frontend
├── backend
└── postgres
```

Its Hobby tier has a $5 monthly minimum that includes $5 of usage, after which compute, RAM, storage, and egress are metered.

### Fly.io

[https://fly.io/docs/mpg/](https://fly.io/docs/mpg/)

Backend    ~$5–10+
Postgres   ~$38+
Storage    ~?
-----------------
           ~$45–55+

### AWS/Azure/GCP
Consider first, but this project might be too early in development for feasibility.
