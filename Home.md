## Installing Seaquell
If you haven't already done so, follow the instructions in the main [README](https://github.com/RingMan/sea-quell) file and come back here.

## Creating Statements
The **Statement** is the primary abstraction.  It represents a single SQL statement.  Individual statements
can be grouped in two ways: they may be lumped in a **Statement Sequence** or wrapped in a **Transaction**.

At its heart, `seaquell` gives you a syntax for creating instances of SQL statements as simple values.
Here's the "Hello, world" of *seaquell*:
```clojure
(select :* (from :user))
```
Calling `select` doesn't actually execute a SELECT query, it creates an internal representation of one.  Once the statement exists you can do something useful with it like convert it to a string or execute it.

Since every library has to start somewhere, we'll start with the `select` statement and add more over time.
* [[Select]]

## Executing Statements
To execute a statement just call `do-sql` passing it as an argument.
```clojure
(do-sql (select :* (from :user)))
```
You can also `def` your statement and call `do-sql` later like this:
```clojure
(def q (select :* (from :user)))
(do-sql q)
```
## Converting Statements
Sometimes it's useful to see what SQL string your statement expands to. Use `to-sql` to convert a
statement to a string:
```clojure
(to-sql (select :* (from :user)))
```
The `do-sql` function calls `to-sql` on your statement internally before executing it.

## Representing Statements
Every statement is just a map with a `:sql-stmt` key.  Each kind of statement will have its own set of keys used to define it and rules for what values are permissible.

Most `seaquell` functions simply return a value representing
* a fragment of a statement
* a complete statement
* a sequence of statements
* a transaction

To understand the internal specification of any given kind of statement, follow the links below.
* [[Documentation Conventions | rep/conventions]]
* [[Select | rep/select]]
