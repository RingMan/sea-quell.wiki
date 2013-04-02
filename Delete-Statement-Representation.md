Design thoughts for structure of *delete* statement

```clojure
{:sql-stmt :delete
 :from ...source...
 :where ...expr...
 :order-by ...order-item-list...
 :limit ...expr...
 :offset ...expr...}
```
## FROM Clause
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

## Other Clauses
The remaining clauses have the same meaning as in [[select statements | Select-Statement-Representation]].

[SQLite](http://www.sqlite.org/draft/lang_delete.html) optionally allows ORDER BY, LIMIT and OFFSET clauses, but they may not be standard SQL.
