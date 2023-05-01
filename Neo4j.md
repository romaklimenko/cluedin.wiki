## Connect to Neo4j:

When running CluedIn in Docker Compose, open http://localhost:7474/browser/ assuming that you didn't change the `CLUEDIN_NEO4J_HTTP_LOCALPORT` environment variable in the `.env` file.

Connect to bolt://localhost:7687 (or `bolt://localhost:` + `CLUEDIN_NEO4J_BOLT_LOCALPORT` from `.env`) with "No authentication". 

## Queries

Find, how many nodes are without any edges:
```cypher
MATCH (n) WHERE NOT (n)--() RETURN COUNT(n)
```

Or get all nodes without edges:
```cypher
MATCH (n) WHERE NOT (n)--() RETURN n
```