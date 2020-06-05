Welcome to the path-expression-languange-for-php wiki!
Here is a complete overview and a side by side comparison of the JSONPath syntax elements with its JMES counterparts.

```json
{
  "first":{"bar":1},
  "second":{
    "bar":2,
    "foo":["a","b","c","d"]
  },
  "third":[
    {
     "bar":"a","foo":9,
     "bar":"b","foo":1
    }
  ]
}
```

|Feature| Php Path Expression Languange | JMESPath| JSONPath| Symfony Expression | Example | Example Value |
|---|---|---|---|---|---|---|
|child operator|✓|✓|✓|✓|```first.bar``` |1|
|array access operator|✓|✓|✓|✓|```first[bar]```|1|
|arithmetic opertors|✓|-|-|✓|```first[bar]+second[bar]*first[bar]```|3|
filter expression|✓|✓|✓ syntax ```?()```|-|```third[?bar="a".foo]```|9|
|function expression|✓|✓|✓|✓||
|method call|-|-|-|✓||
|array indices as a set|✓|✓|✓|-|```[first,second].bar```|```[1,2]```|
|array slice operator|✓|✓|✓|-	|```second.foo[2:3:1]```|```["c","d"]```|
|projection/wildcard|✓|✓|✓|-| ```*.bar``` All objects/elements regardless their names.|```[1,2]```|
|flatten|✓|✓|-|-|||
|pipe|✓|✓|-|-|||
|recursive descent|-|-|✓|-|```..```||
|root element|✓|-|✓|-|```$```||
|child element|✓|✓|✓|-|```@```||