# Select Statements
So far, `seaquell` supports precisely one kind of SQL statement: `select`

Most of the example statements here are written against the `pet` or `event` table of the `menagerie` example MySQL database.
Here are the rows in the `pet` table:
```
mysql> select * from pet;
+----------+--------+---------+------+------------+------------+
| name     | owner  | species | sex  | birth      | death      |
+----------+--------+---------+------+------------+------------+
| Puffball | Diane  | hamster | f    | 1999-03-30 | NULL       |
| Fluffy   | Harold | cat     | f    | 1993-02-04 | NULL       |
| Claws    | Gwen   | cat     | m    | 1994-03-17 | NULL       |
| Buffy    | Harold | dog     | f    | 1989-05-13 | NULL       |
| Fang     | Benny  | dog     | m    | 1990-08-27 | NULL       |
| Bowser   | Diane  | dog     | m    | 1979-08-31 | 1995-07-29 |
| Chirpy   | Gwen   | bird    | f    | 1998-09-11 | NULL       |
| Whistler | Gwen   | bird    | NULL | 1997-12-09 | NULL       |
| Slim     | Benny  | snake   | m    | 1996-04-29 | NULL       |
+----------+--------+---------+------+------------+------------+
9 rows in set (0.00 sec)
```

## Selecting Fields
The first argument to `select` is a single value specifying what field or fields to show in the result.
```clojure
;; To select all fields
(select :* (from :pet))
(select :pet.* (from :pet))

;; To select a single field
(select :name (from :pet))
(select :pet.name (from :pet))
(select (field :name) (from :pet))
(select (field :name :as :handle) (from :pet))

;; To select multiple fields, put them in a vector or list
(select [:name :owner] (from :pet))
(select [:name :owner] (from :pet))
```
## Selecting Distinct Rows

## Where Clause
The `where` function accepts an [[expression|expressions]] as its argument.
```clojure
(where ...expr...)
```
## Clauses
* FROM
* WHERE
* GROUP BY
* HAVING
* ORDER BY
* LIMIT
* OFFSET