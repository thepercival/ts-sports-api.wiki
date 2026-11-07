# Storage

## Strategy

| Environment | Database server | Notes |
|---|---|---|
| **local** | `db.cdkdev.nl` | own dedicated database for ts-sports-api |
| **dev** | `db.cdkdev.nl` | own dedicated database for ts-sports-api |
| **prod** | Cosmos DB (MongoDB API) | same Cosmos type as the other fctoernooi-cloud applications |

- `db.cdkdev.nl` is an existing MongoDB instance on a private VPS **outside Azure** (see azure-cdk-infra). Admin access is available, so databases can be created freely.
- The MongoDB wire protocol is the common denominator: the persistence layer must work against both plain MongoDB (local/dev) and Cosmos DB for MongoDB (prod).
- Connection strings via Key Vault (RBAC-only), following the azure-cdk-infra pattern.

## Open points

- Network access from Azure (App Service/Container App) to `db.cdkdev.nl` for the dev environment (IP allow-list / firewall on the VPS).
- Aggregate boundaries: which domain entities form one document, split per subdomain.
- Database-per-subdomain or single database with collections per subdomain.
