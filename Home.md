Welcome to the path-expression-languange-for-php wiki!
Here is a complete overview and a side by side comparison of the JSONPath syntax elements with its JMES counterparts.

| Php Path Expression Languange | JMESPath| JSONPath| Symfony Expression | Description |
|---|---|---|---|---|
| $ | N/A | $	|N/A| the root object/element |
|@|@|@	|N/A|the current object/element|
|.child|.child|.child|.child|child operator|
|n/a|n/a|..|n/a|recursive descent. JSONPath borrows this syntax from E4X.|
|N/A|N/A|.*|N/A|wildcard. All objects/elements regardless their names.|
|[*]|[*]|N/A|N/A|Projections|
|* / : % + -|N/A|N/A|* / : % + -|arithmetic opertors|
|[index]|[index]|[index]|[index]|the array access operator.
|[,]|[,]|[,]|N/A|alternate names or array indices as a set.|
\[start\:end\:step\]|[start\:end\:step]|[start\:end\:step]|N/A	|array slice operator borrowed from ES4.|
[?key=val]|[?key=val]|?()|N/A|	applies a filter (script) expression.|
|fnc()|fnc()|fnc()|fnc()	|function expression