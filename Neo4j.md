## Connect to Neo4j

### Docker Compose

If you are running CluedIn from the [Home](https://cluedin-io.github.io/Home/) repo, open http://localhost:7474/browser/ assuming that you didn't change the `CLUEDIN_NEO4J_HTTP_LOCALPORT` environment variable in the `.env` file.

Connect to bolt://localhost:7687 (or `bolt://localhost:` + `CLUEDIN_NEO4J_BOLT_LOCALPORT` from `.env`) with "No authentication". 

### Kubernetes

Port-forward Browser:
```
kubectl port-forward cluedin-neo4j-core-0 7474:7474 -n cluedin
```

From another terminal session, port-forward Bolt:
```
kubectl port-forward cluedin-neo4j-core-0 7687:7687 -n cluedin
```

Get the password:
```
kubectl get secret cluedin-neo4j-secrets -n cluedin -o jsonpath='.data.neo4j-password' | base64
```

Open http://localhost:7474/browser/

Connect to bolt://localhost:7687 as `neo4j` with the password that you have got from the secret.

## Queries

Find, how many nodes are without any edges:
```cypher
MATCH (n) WHERE NOT (n)--() RETURN COUNT(n)
```

Or get all nodes without edges:
```cypher
MATCH (n) WHERE NOT (n)--() RETURN n
```