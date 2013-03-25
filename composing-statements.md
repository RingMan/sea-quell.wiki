# Composing Statements

For clauses like WHERE whose value is a boolean expression, the following functions would be nice

```clojure
(defn and-where [expr] ...)
(defn or-where [expr] ...)
(defn xor-where [expr] ...)
(defn not-where [] ...)
(defn edit-where [edit-fn] ...)
```

For clauses like GROUP BY and ORDER BY that contain collections of items, the following actions would be nice:
- prepend new items (cons conscat)
- append new items (conj conjcat)
- insert before an item (cons ix new-item)
- insert after an item (conj ix new-item)
- remove an item or a slice of items
- replace an item
- edit an item

```clojure
(def q (select :* (from :widget) (where [> :price 20]) (order-by :price))
(select q (and-where {:color "green"}) (also-order-by (desc qty)))
;; "SELECT * FROM widget WHERE price > 20 AND color = 'green' ORDER BY price, qty DESC;"
```