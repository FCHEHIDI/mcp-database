# mcp-database

> **Projet 03 — Suite ModelContextProtocol**  
> Niveau : Intermédiaire

Serveur MCP qui donne à Claude un accès direct à **PostgreSQL** via `sqlx`.  
Requêtes en lecture seule par défaut, validation SQL, timeout configurable.  
Réutilise la base de données du projet `api-rest-axum`.

## Tools exposés

| Tool | Description |
|------|-------------|
| `query` | Exécute une requête SELECT (lecture seule par défaut) |
| `execute` | INSERT / UPDATE / DELETE (nécessite `ALLOW_WRITE=true`) |
| `list_tables` | Liste toutes les tables du schéma public |
| `describe_table` | Colonnes, types, contraintes d'une table |
| `explain_query` | EXPLAIN ANALYZE — plan d'exécution |

## Resources MCP

Chaque table est exposée comme une Resource MCP — Claude peut lire son schéma directement.

## Stack

- **SDK** : `rmcp`
- **DB** : `sqlx` (PostgreSQL, pool async)
- **Transport** : `stdio`
- **Sécurité** : validation SQL, mode lecture seule, timeout par requête

## Structure

    mcp-database/
    ├── Cargo.toml
    ├── .env              ← DATABASE_URL, ALLOW_WRITE, QUERY_TIMEOUT_MS
    └── src/
        ├── main.rs
        ├── server.rs
        ├── db.rs         ← pool SQLx
        ├── validator.rs  ← détection requêtes dangereuses
        └── tools/

## Prérequis

- PostgreSQL avec la DB `api_rest_axum` (projet `api-rest-axum`)
- `DATABASE_URL=postgres://user:password@localhost/api_rest_axum`

---
*Suite ModelContextProtocol — [FCHEHIDI](https://github.com/FCHEHIDI)*
