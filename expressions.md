# Expressions
Expressions are used in several parts of a SQL statement. In `seaquell`, an expression may be a simple value like a number, string, or keyword.
More complicated expressions are just Clojure values for which `sequential?` is true, most commonly vectors or quoted lists.

All the examples below show the output of `seaquell.to-sql/expr-to-sql`, which converts an expression to its equivalent SQL string.

## Simple Expressions
Keywords are used to refer to columns or tables or parameters.
```clojure
=> (expr-to-sql :db.table.column)
"db.table.column"
```
Strings are simply enclosed in single quotes. **NOTE:** use two consecutive single quotes to escape quotes within strings.
```clojure
=> (expr-to-sql "Hello, y''all")
"'Hello, y''all'"
```
## Subqueries
## Unary Operators
Unary operators are not implemented yet.
## Binary Operators
### Arithmetic Operators
### Relational Operators
### BETWEEN operator
### IN operator
## Equality Maps
## Functions
## CASE Expressions
### Using `case` Form
### Using `cond` Form
