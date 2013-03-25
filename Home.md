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
* [[Compound Select]]

## Composing Statements
TODO: give examples of building statements.  Show how the same functions
that create statements ared used to modify them to derive a new statement.

Link to a separate dedicated page that discusses some ideas for
straight-forward editing.

## Executing Statements
To execute a statement just call `do-sql` passing it as an argument.
```clojure
(do-sql (select :* (from :user)))
```
`do-sql` will also accept one or more parameters after the SQL statement or
SQL string.

You can also `def` your statement and call `do-sql` later like this:
```clojure
(def q (select :* (from :user)))
(do-sql q)
```
If you don't need to specify any parameters or save your query definition, the easiest way to create and then execute a select statment is this:
```clojure
(select! :* (from :user))
```
## Converting Statements
Sometimes it's useful to see what SQL string your statement expands to. Use `to-sql` to convert a
statement to a string:
```clojure
(to-sql (select :* (from :user)))
```
The `do-sql` function calls `to-sql` on your statement internally before executing it.

Another way to define a select statement and convert it to a string in one step is this:
```clojure
(select$ :* (from :user))
```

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

## What's next?
There's still a lot of work to do.  Select statements are coming along nicely. You
can express some very complicated queries with a fairly intuitive syntax.

Below are some of the things that are still missing:
- Automatic parameter extraction
- Automatic quoting for table and field identifiers
- Comprehensive support for modifying existing queries. It's easy to completely
replace clauses, but not so easy to modify existing ones (although you do have
the full power of Clojure functions like `update-in` and so on)
- Entity definitions and automatic joins based on them
- Other statement types (particularly DELETE, UPDATE, INSERT)
- A mechanism for extending the default SQL generator for specific dialects