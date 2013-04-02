Design thoughts for structure of *insert* statement based on
[SQLite syntax](http://www.sqlite.org/draft/lang_insert.html).

```clojure
{:sql-stmt :insert
 :op ...sql-kw...
 :into ...name...
 :columns ...col-list...
 :values ...values...}
```
## Into
`...name...` is anything convertible to a table name, usually a keyword.

As an alternative, `...source...` could be a *name* or a *join map* with just the `:source` key.
Any other keys would be ignored.
```clojure
{:source ...name...}
```
## Op
The `:op` key can be anything convertible by `to-sql-keywords`. Syntax will be provided
for at least these insert operations.
```clojure
#{:insert, :insert-or-rollback, :insert-or-abort, :insert-or-replace
  :insert-or-fail, :insert-or-ignore, :replace}
```
Because `replace` is an option here, the use of an `:or` key as suggested for the
[[update statement | Update Statement Representation]] won't work. Thus, a second reason
for preferring the `:op` keyword is design symmetry between statements.
## Columns
`...col-list...` can be a single column name or a collection of them. Any given column must be
convertible to a column name (most commonly a keyword).
## Values
`...values...` is either the keyword `:default`,
a [[select statement | Select Statement Representation]], or a collection of rows where each row
is itself a collection of [[expressions | Expression Representation]].

`:columns` is ignored if `:values` is `:default`.

## Values Syntax
```clojure
(values :default) ; => DEFAULT VALUES
(values ...select...) ; use a select statement for the values
(values [r1c1 r1c2 r1c3] [r2c1 r2c2 r2c3] ...) ; each arg is a row value
;; VALUES (r1c1, r1c2, r1c3), (r2c1, r2c2, r2c3), ...
(value c1 c2 c3 ...) ; insert one value; each arg is a column value
;; VALUES (c1, c2, c3, ...)
```
The `default-values` or just `defaults` functions produce the following map:
```clojure
{:columns nil
 :values :default}
```
