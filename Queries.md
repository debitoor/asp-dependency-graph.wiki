# Include tree

## All files

```cypher
MATCH (file:File)-[i:INCLUDES*]->() 
RETURN file, i
```

## From a file (both directions)

```cypher
MATCH (file:File {path:'applet/df_doform.asp'})
OPTIONAL MATCH (parent:File)-[:INCLUDES*]->(file)
WITH [parent, file] as files UNWIND files as file
OPTIONAL MATCH (file)-[:INCLUDES*]->(child:File)
WITH [file, child] as files UNWIND files as file

// The file could be there more than once (since we go up and down the tree)
// We only want it once!
MATCH (file) WITH DISTINCT file

RETURN file
```


# Function calls

## Most called functions

```
MATCH (file )<-[c:CALLS]-(), (file)<-[:DEFINES]-(actualFile)

RETURN COUNT(c), file.name AS name, LABELS(file) AS type, actualFile.path AS definedIn
ORDER BY COUNT(c) DESC
```

## All calls from a file and down

```
MATCH (file:File { path: "topnav_lb.asp" })-[inc:INCLUDES*]->(included:File)
WITH collect(included) + [file] AS files
UNWIND files AS file
MATCH (file)-[:CALLS*]->(fn:ASPCallable) WITH files, collect(fn) AS aspFunctions
UNWIND files + aspFunctions AS caller
MATCH (caller)-[:CALLS]->(dotnet:ASPClientFunction)
RETURN LENGTH(files) AS `included files`, LENGTH(aspFunctions) AS `asp functions`, COUNT(dotnet) AS `ASPClient calls`
```

## All calls from a single file only

```
MATCH (file:File { path: "bilag/streambilag.asp" }) WITH [file] AS files, file
MATCH (file)-[:CALLS*]->(fn:ASPCallable) WITH files, collect(distinct fn) AS aspFunctions
UNWIND files + aspFunctions AS caller
MATCH (caller)-[:CALLS]->(dotnet:ASPClientFunction)
RETURN EXTRACT(f IN files|f.path) AS `included files`, EXTRACT(f IN aspFunctions|f.name) AS `asp functions`, EXTRACT(d IN collect(distinct dotnet)|d.name) AS `ASPClient calls`
```

## Functions which only calls `ASPClientFunction`s

```cypher
MATCH (file:File)-[:DEFINES]->(caller:ASPCallable)-[acCalls:CALLS]->(fn:ASPClientFunction)
WHERE NOT (caller)-[:CALLS]->(:ASPCallable)
MATCH (caller)<-[calls:CALLS]-()
RETURN DISTINCT caller.name as fn, file.path as file, COUNT(calls) as `refs to fn`, COUNT(DISTINCT acCalls) as `ASPClient calls`
ORDER BY `refs to fn` ASC
```