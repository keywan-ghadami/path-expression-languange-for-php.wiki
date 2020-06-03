Welcome to the path-expression-languange-for-php wiki!
Here is a complete overview and a side by side comparison of the JSONPath syntax elements with its JMES counterparts.

| Path Expression Languange | JMESPath| JSONPath	| Description |
|---|---|---|---|
| $ | N/A | $	| the root object/element |
|@|@|@	|the current object/element|
|. or []|. or [] |. or []|	child operator|
|n/a|n/a|..|recursive descent. JSONPath borrows this syntax from E4X.|
|N/A|N/A|.*|wildcard. All objects/elements regardless their names.|
|[*]|[*]|N/A|Projections|
|* / : % + -|N/A|N/A|arithmetic opertors|
|[]|[]|[]|the array operator.
|[,]|[,]|[,]|alternate names or array indices as a set.|
\[start\:end\:step\]|[start\:end\:step]|[start\:end\:step]	|array slice operator borrowed from ES4.|
[?key=val]|[?key=val]|?()|	applies a filter (script) expression.|
|fnc()|fnc()|fnc()	|function expression