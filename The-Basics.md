![Status](https://img.shields.io/badge/status-work%20in%20progress-yellow.svg)

_Hint: follow the links to see examples in the tests. Note that for now these tests are rather SPARQL-ish, in that they make extensive use of prefixes and IRIs. Your API doesn't have to use these much, if at all._

## Top-Level Object

All **json-rql** queries have an object/hash at top level. All the keys of this hash recognised by **json-rql** are keywords, which start with a `@`. However, any other keys can exist as required by the API design, such as a name or description for the query.

The recognised top-level keys are:
1. [`@context`](https://github.com/gsvarovsky/json-rql/search?l=JSON&q=context&type=Code): A [JSON-LD Context](https://json-ld.org/spec/latest/json-ld/#the-context) for the query. This will probably not be mandatory in your API, because it is implicit. For example, using **json-rql** as the body of a `POST` to `http://example.com/my-api/v1/person/query` might have the implicit context of a Person (possibly found at `http://example.com/my-api/v1/person`).
2. One of four options for the returned data. Again, in a typical API the choice will often be implicit, and the key omitted.
   * [`@construct`](https://github.com/gsvarovsky/json-rql/search?l=JSON&q=construct&type=Code) specifies a JSON-LD-like object for the requested data, using variables to place-hold data matched by the `@where` clause.
   * [`@describe`](https://github.com/gsvarovsky/json-rql/search?l=JSON&q=describe&type=Code) specifies a single variable or array of variables. Each matched datum for the identified variables will be output in some suitable expanded format, such as an entity with its top-level properties.
   * [`@select`](https://github.com/gsvarovsky/json-rql/search?l=JSON&q=select&type=Code) specifies a single expression or array of expressions. The output will be a table of atomic values.
   * [`@distinct`](https://github.com/gsvarovsky/json-rql/search?l=JSON&q=distinct&type=Code) is like `@select` but returns only unique rows.
3. [`@where`](https://github.com/gsvarovsky/json-rql/search?l=JSON&q=where&type=Code) specifies a pattern to match. This can be a JSON-LD-like object, or a Group.
4. [`@orderBy`](https://github.com/gsvarovsky/json-rql/search?l=JSON&q=orderBy&type=Code) specifies an expression or array of expressions to order the results by.
5. `@limit` and `@offset` specify integer paging for the results.

## JSON-LD-Like Object
This is a JSON-LD object with the following non-compliances:
1. Object keys and values can be [variables like "?variable"](https://www.w3.org/TR/sparql11-query/#QSynVariables).
2. Values can be in-line filters, of the form `{ <operator> : <expression> }`. The object may specify a variable to be matched against the filter by including an `@id` key as well as the operator, like this: `{ "@id" :
 "?variable", <operator> : <expression> }`.

## Group Object
A Group object 
1. [`@graph`](https://github.com/gsvarovsky/json-rql/search?l=JSON&q=graph&type=Code) specifies a JSON-LD-like object or an array of JSON-LD-like objects to match.
2. [`@filter`](https://github.com/gsvarovsky/json-rql/search?l=JSON&q=filter&type=Code) specifies a filter or an array of filters, each of the form `{ <operator> : [<expression>...] }`.
3. [`@union`](https://github.com/gsvarovsky/json-rql/search?l=JSON&q=union&type=Code) specifies an array of alternative Groups to match.
4. [`@optional`](https://github.com/gsvarovsky/json-rql/search?l=JSON&q=optional&type=Code) specifies a Group that may or may not match.

## Expression
An expression can be
1. a [variable like "?variable"](https://www.w3.org/TR/sparql11-query/#QSynVariables),
2. a literal in JSON's native data types, i.e., number, strings, and booleans,
3. a [JSON-LD value object](https://json-ld.org/spec/latest/json-ld/#dfn-value-object), or
4. of the form `{ <operator> : [<expression>...] }`.

The [available operators are here](https://github.com/gsvarovsky/json-rql/blob/master/lib/operators.json) (keyed against their SPARQL equivalents).
