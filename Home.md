Just some random thoughts

# Cypher Queries

## Return all games that are flagged as incomplete

```
MATCH (n:Game)<-[r:owns]-(:Player) WHERE n.incomplete=true RETURN n
```

## Delete all games that are flagged as incomplete and their relation to the players

```
MATCH (n:Game)<-[r:owns]-(:Player) WHERE n.incomplete=true RETURN n
```