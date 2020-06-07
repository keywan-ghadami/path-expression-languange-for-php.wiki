Welcome to the path-expression-languange-for-php wiki!

The language is designed to extract data from nested data structures. And by this also to transformations or calculation on that data.

It can be used as secure low code configuration language, as embedded expression langue in your code or within another language e.g. within the yaml template language.

The Input data can be a nativ php arrays or objects or any mix usually you use it on json or yaml or data.

# example input data

the example data will be used as source data for all following example expressions. 

All example can be converted to json, php format but I prefere to use yaml because it is easier to write.

[convert example to json](https://lmgtfy.com/?q=yaml+to+json+online)

```yaml
person:
  name: Bob
  age: 20
friends:
  - name: Anna
    age: 19
  - name: Fred
    age: 18
  - name: Joe
    age: 19
partner:
  name: Luise
  age: 20
```

# Compare to similar languages

Here is a complete overview and a side by side comparison of the syntax elements with languages that influenced this language.

|Feature| Php Path Expression Languange | JMESPath| JSONPath| Symfony Expression |
|---|---|---|---|---|
|child operator|✓|✓|✓|✓|
|array access operator|✓|✓|✓|✓|
|arithmetic opertors|✓|-|-|✓|
|filter expression|✓|✓|✓|-|
|function expression|✓|✓|✓|✓|
|method call|-|-|-|✓|
|array indices as a set|-|-|✓|-|
|new array from set|✓|✓|-|-|
|array slice operator|✓|✓|✓|-|
|projection/wildcard|✓|✓|✓|-|
|flatten|✓|✓|-|-|
|pipe|✓|✓|-|-|
|recursive descent|-|-|✓|-|
|root element|✓|-|✓|-|
|symbolic child element|✓|✓|✓|✓|
|numeric child element|-|-|✓|-|

# basic identifier

```person``` will resolved to
```yaml
name: Bob
age: 20
```

# child operator / sub expressison
|expression|result|
|---|---|
|```person.age```|20|

# array access operator
|expression|result|
|---|---|
|```friends[0].name```|Anna|


# arithmetic operators
|expression|result|
|---|---|
|```person.age + person.age```|40|
|```person.age * person.age - person.age * (18 + 1)```|20|

# over complex expressions

warning: With great power comes great responsibility. You should not complex expression only because you can. Try to simplify things (see KISS) it helps to keep you application maintainable.

|expression|result|
|---|---|
|```friends[count(friends)-1].name```|Joe|
