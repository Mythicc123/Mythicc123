# Meeko Estores

Software Engineering (Honours) student at UTS in Sydney, working towards DevOps and SRE. I co-run a coffee cart, aria’spresso, and I built the site that takes its orders and payments. I also keep it running.

I'm looking for a paid internship or entry-level role in DevOps, cloud or software in Sydney, and I'd happily join a startup. I have full Australian work rights and graduate in mid-2028. [Portfolio](https://meeko.ariaspresso.com.au) · [LinkedIn](https://www.linkedin.com/in/meeko-estores/)

## In production: aria’spresso

[ariaspresso.com.au](https://ariaspresso.com.au) takes real orders for Sunday pickup. It runs on Astro and Cloudflare Workers, with Square handling payments.

![Customers order through an Astro site and Worker on Cloudflare, which gets prices and checkout from Square and sends enquiries to Workers KV and email. An hourly job compares menu drink prices with Square and emails me on a repeated mismatch. GitHub Actions checks the site after each deploy.](ariaspresso-architecture.svg)

- Menu drinks are charged at Square's catalog price, and specials at the price set on the site. An idempotency key per basket stops a retried checkout from creating a second order.
- Unit tests and a build check run on every pull request, and I run a Playwright suite of the basket flow locally. After each deploy, a check on the live site opens a GitHub issue if something fails and closes it on recovery.
- Claude Code and Codex write much of the code. I make the design decisions and run it.

The repo is private. I'm happy to walk you through it.

## Kubernetes, SLOs and GitOps: brewq

A small Go coffee-order API with its cluster, monitoring and releases in separate repos. It runs on a local cluster, so you can [start it yourself](https://github.com/Mythicc123/brewq-gitops#quick-start).

| Repo | What's in it | CI |
| --- | --- | --- |
| [brewq-service](https://github.com/Mythicc123/brewq-service) | The Go API, its Prometheus metrics and a load generator | [![CI](https://github.com/Mythicc123/brewq-service/actions/workflows/ci.yml/badge.svg)](https://github.com/Mythicc123/brewq-service/actions/workflows/ci.yml) |
| [brewq-k8s](https://github.com/Mythicc123/brewq-k8s) | A three-node kind cluster, Traefik gateway and Helm chart | [![CI](https://github.com/Mythicc123/brewq-k8s/actions/workflows/ci.yml/badge.svg)](https://github.com/Mythicc123/brewq-k8s/actions/workflows/ci.yml) |
| [brewq-observability](https://github.com/Mythicc123/brewq-observability) | SLOs for 99.5% availability and 99% of requests within 300 ms, with burn-rate alerts and error-budget dashboards | [![CI](https://github.com/Mythicc123/brewq-observability/actions/workflows/ci.yml/badge.svg)](https://github.com/Mythicc123/brewq-observability/actions/workflows/ci.yml) |
| [brewq-gitops](https://github.com/Mythicc123/brewq-gitops) | Argo CD deployment of the whole stack, plus six failure drills | [![CI](https://github.com/Mythicc123/brewq-gitops/actions/workflows/ci.yml/badge.svg)](https://github.com/Mythicc123/brewq-gitops/actions/workflows/ci.yml) |

## AWS and automation

- **[lightrag-aws-deployment](https://github.com/Mythicc123/lightrag-aws-deployment)** puts a RAG pipeline on EC2 with Terraform. GitHub Actions signs in through OIDC, so no AWS access keys are stored. It's switched off between demos to save money.
- **[blue-green-deployment](https://github.com/Mythicc123/blue-green-deployment)** switches Nginx to the new version only after a health check passes, and switches back if the smoke tests fail. In a Docker load test, no requests failed across 20 switches.
- **[mcp-servers](https://github.com/Mythicc123/mcp-servers)** has four TypeScript servers that let an AI assistant read AWS, GitHub Actions, Planning Center and ETF prices. Two can also make changes: assign Planning Center volunteers and start GitHub workflows.

## Tools I use

Go, TypeScript, Bash, Terraform, Docker, Kubernetes, Helm, Argo CD, Prometheus, Grafana, GitHub Actions, AWS, Cloudflare
