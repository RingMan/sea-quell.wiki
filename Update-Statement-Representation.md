Design thoughts for structure of *update* statement

```clojure
{:sql-stmt :update
 :op ...sql-kw...
 :source ...source...
 :set ...col-map...
 :where ...expr...
 :order-by ...order-item-list...
 :limit ...expr...
 :offset ...expr...}
```
## Source
`...source...` can be a *name* or a *join map* with a `:source` key and an optional
`:indexed-by` key. Any other keys will be ignored.
```clojure
{:source ...name...
 :indexed-by ...name-or-nil...}
```
Here's how `:indexed-by` would be used...
```clojure
{:source :tbl}
;; FROM tbl
{:source :tbl :indexed-by nil}
;; FROM tbl NOT INDEXED
{:source :tbl :indexed-by :ix}
;; FROM tbl INDEXED BY ix
```
## Op
The `:op` key can be anything convertible by `to-sql-keywords`. Syntax will be provided
for at least these update operations.
```clojure
#{:update, :update-or-rollback, :update-or-abort, :update-or-replace
  :update-or-fail, :update-or-ignore}
```
Another option would be to use an `:or` key with a value of `nil` or one of
```clojure
#{:rollback :abort :replace :fail :ignore}
```
The first option allows more flexibility across dialects. The alternative would work fine for SQLite.

## Set
The `:set` value must be a map from column names to values. The keys can be anything convertible
to a column name (most commonly a keyword). The values are [[expressions | Expression Representation]]
## Other Clauses
The remaining clauses have the same meaning as in [[select statements | Select-Statement-Representation]].

[SQLite](http://www.sqlite.org/draft/lang_update.html) optionally allows ORDER BY, LIMIT and OFFSET clauses, but they may not be standard SQL.
