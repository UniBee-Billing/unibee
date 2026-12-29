<div align="center">
  <img width="80px" src="/docs/logo.png" />
  <h3>UniBee</h3>
  <div>

An open-source universal billing software for SaaS businesses

  [![Conventional Commits Badge](https://img.shields.io/github/actions/workflow/status/UniBee-Billing/unibee/commit-message-linter.yml?style=flat&label=Conventional%20Commits)](https://www.conventionalcommits.org/en/v1.0.0/)
  [![Documentation](https://img.shields.io/badge/Documentation-%23F8CD0F?style=flat&logo=readthedocs&logoColor=black)](https://docs.unibee.dev/)
  
  [![Linkedin](https://img.shields.io/badge/%40unibee--billing-%230A66C2?style=flat&logo=linkedin)
](https://www.linkedin.com/company/unibee-billing/)
  [![X](https://img.shields.io/badge/%40UniBee__Billing-black?style=flat&logo=x)
](https://x.com/UniBee_Billing)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Funibee.dev%2Fwhy-unibee%2F&up_message=active&down_message=offline&style=flat&label=Official%20Website)](https://unibee.dev/)
[![Open source community](https://img.shields.io/badge/-community-%2326A5E4?style=flat&logo=telegram&logoColor=white&labelColor=%2326A5E4)
](https://t.me/+KC_L87uFTl82NDI0)
[![Official channel](https://img.shields.io/badge/-official%20channel-%2326A5E4?style=flat&logo=telegram&logoColor=white&labelColor=%2326A5E4)](https://t.me/+xncwy-uZFE1lMTI0)
  
  </div>
</div>

## 👋 Introduction
Welcome to UniBee! UniBee is your go-to solution for a seamless, affordable, and intuitive billing experience. Unlike other closed-source and costly platforms, UniBee is open-source and have community version and enterprise version. UniBee is designed specifically for SaaS businesses, with UniBee you can manage your subscriptions, invoices, and transactions with ease.

UniBee offers a user-friendly and cost-effective alternative to closed-source, expensive, and complex solutions like Recurly, Chargebee, and Paddle.







## ✨ Features
- **Subscription Management**: Manage your subscriptions with ease. Create, update, and cancel subscriptions with a few clicks.
- **Invoicing**: Automatically generate and send invoices to your customers.
- **Billable metrics**: Track your billable metrics and generate reports to analyze your business performance.
- **Product and plan management**: Create and manage your products and plans with ease.
- **Webhooks**: Receive real-time notifications about events that happen in your account.
- **User management**: Manage your users and their permissions with ease.
- **Reports**: Generate reports to analyze your business performance.
- **Transaction management**: Manage your transactions and refunds with ease.
- **Discounts**: Create and manage discounts for your customers.
- **Flexible business integration**: We already have a [User Portal](https://github.com/UniBee-Billing/unibee-user-portal) for you, or you can integrate UniBee with your existing systems using our [API](https://github.com/UniBee-Billing/unibee-api).

For more information, please refer to our [documentation](https://docs.unibee.dev/documentation/overview/introduction).

## 🚀 Explore UniBee Cloud (SaaS)

Looking for a fully managed experience?  
Check out [UniBee Cloud](https://unibee.dev) — our hosted SaaS version with automatic scaling, built-in analytics, and premium support.  
**Note:** UniBee Cloud is a paid service.

---

## ⌨️ Getting started with standalone deployment
Before you begin, make sure you have the following tools installed on your machine:

- [Docker](https://docs.docker.com/engine/install/)
- [Docker Compose](https://docs.docker.com/compose/install/)
- [Git](https://git-scm.com/downloads)

### 🖥️ System Requirements
- **Architecture**: `x86_64` (`linux/amd64`) is recommended for production (the sample Docker images target `linux/amd64`; ARM64 hosts such as Apple Silicon can run them via emulation for local testing).
- **Minimum (Evaluation / Testing)**: 2 vCPU, 4 GB RAM, 20 GB SSD.
- **Recommended (Production)**: 4 vCPU, 8 GB RAM, 50 GB+ SSD. For high-traffic workloads, consider running MySQL and Redis on dedicated or managed instances.

### ⚙️ Deployment
To deploy UniBee, follow these steps:

1. Clone the repository and navigate to the project directory:

```shell
git clone https://github.com/UniBee-Billing/unibee && cd unibee
```

2. Create the environment file (choose either option):

   - **Option A — Setup script (Linux / macOS, recommended):**

   ```shell
   ./init.sh
   ```

   Press Enter at each prompt to auto-generate strong random passwords, or type your own (letters, numbers, `-`, `_`). Use `./init.sh --auto` for non-interactive setup.

   - **Option B — Manual (Windows / CI / custom setup):**

   ```shell
   cp .env.example .env
   ```

   Edit `.env` and set a different strong, unique value for each of `DB_PASSWORD`, `DB_ROOT_PASSWORD`, and `REDIS_PASSWORD` (for example via `openssl rand -hex 32`). Docker Compose will not start if any of these passwords is missing or empty.

3. Start the project:

```shell
docker compose up -d
```

For older Docker Compose installations, use `docker-compose up -d` instead. Make sure that all containers, including the database, Redis, and UniBee API, are fully started and ready.

Open Link: http://localhost

#### Security Notes
- MySQL and Redis ports are bound to `127.0.0.1` by default, so they are only accessible from the host and are not exposed to external networks. Containers still communicate over the internal Docker Compose network.
- Keep `.env` private and do not commit it to version control.
- Existing deployments: MySQL only applies the environment passwords when its data volume is first initialized. Before starting this version of the Compose file, create `.env` with `DB_PASSWORD` and `DB_ROOT_PASSWORD` matching your existing database passwords, and set `REDIS_PASSWORD`.
- If an existing deployment previously used the old default MySQL password, rotate both accounts inside MySQL. Log in with `docker compose exec db mysql -u root -p`, check the accounts with `SELECT user, host FROM mysql.user;`, and update each matching account, replacing the placeholders with new passwords:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'NEW_ROOT_PASSWORD';
ALTER USER 'root'@'%' IDENTIFIED BY 'NEW_ROOT_PASSWORD';
ALTER USER 'unibee'@'%' IDENTIFIED BY 'NEW_DB_PASSWORD';
```

Then update `.env` with the new passwords and run `docker compose up -d` (or `docker-compose up -d`) to recreate the services with the updated configuration.

### Kubernetes Deployment
Create the `unibee-secret` Secret before applying the Kubernetes manifests. It must be in the same namespace as the workloads (the manifests use `default`).

```shell
cp kubernetes/unibee_secret.example.yaml kubernetes/unibee_secret.yaml
```

Edit `kubernetes/unibee_secret.yaml` and replace all three placeholders with different strong passwords, for example generated with `openssl rand -hex 32`. Use alphanumeric or hexadecimal passwords, especially for `MYSQL_PASSWORD`, to avoid issues in the database connection string. The API builds `DATABASE_LINK` automatically from `MYSQL_PASSWORD`. Keep `kubernetes/unibee_secret.yaml` private and do not commit it.

```shell
kubectl apply -n default -f kubernetes/unibee_secret.yaml
```

Alternatively, create the Secret directly:

```shell
kubectl create secret generic unibee-secret -n default \
  --from-literal=MYSQL_ROOT_PASSWORD="$(openssl rand -hex 32)" \
  --from-literal=MYSQL_PASSWORD="$(openssl rand -hex 32)" \
  --from-literal=UNIBEE_REDIS_PASSWORD="$(openssl rand -hex 32)"
```

Then deploy the applications. The following loop excludes the example template, which would otherwise apply placeholder passwords:

```shell
for f in kubernetes/unibee_config.yaml kubernetes/unibee_mysql.yaml kubernetes/unibee_redis.yaml \
  kubernetes/unibee_api.yaml kubernetes/unibee-license-api.yaml kubernetes/unibee_admin_portal.yaml \
  kubernetes/unibee_user_portal.yaml kubernetes/unibee_nginx.yaml; do
  kubectl apply -n default -f "$f" || break
done
```

Only `unibee-nginx-svc` is exposed through a `LoadBalancer`. MySQL, Redis, the APIs, and both portals use internal `ClusterIP` Services. Use `kubectl port-forward` or configure additional routing for access to internal services such as the user portal.

Existing Kubernetes deployments: MySQL only applies these passwords when its data is first initialized. Create `unibee-secret` with the current database passwords, or change the passwords inside MySQL as shown in the Security Notes above before updating the Secret. After changing an existing Secret, restart the affected workloads so they pick up the new environment variables.

### 💻 Development
If you want to start UniBee in development mode, you need to go to our respective open-source frontend and backend repositories. Follow the instructions in their respective README files to start their services.

- [unibee-admin-portal](https://github.com/UniBee-Billing/unibee-admin-portal)
- [unibee-user-portal](https://github.com/UniBee-Billing/unibee-user-portal)
- [unibee-api](https://github.com/UniBee-Billing/unibee-api)


## Contributing
We welcome contributions from the community. If you want to contribute to UniBee, please refer to our frontend and backend repositories for more information.

## Community driven
UniBee was born from real-world SaaS billing challenges. Our journey through WooCommerce, WHMCS, and KillBill taught us that existing solutions were either inflexible, expensive, or couldn’t scale with growing businesses.

After years of struggling with closed systems, escalating costs, and limited customization, we realized the SaaS world needed a better solution. We combined our hard-earned lessons with open-source principles to create UniBee – a billing system that’s fair, flexible, and puts control back in the hands of businesses.

## License
This project is licensed under the AGPLv3 License. For more information, please refer to the LICENSE file.

## Contact
If you have any questions, please contact us at [help@unibee.dev](mailto:help@unibee.dev), and we will get back to you as soon as possible.

