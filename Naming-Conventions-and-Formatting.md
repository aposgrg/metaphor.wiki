# Go 
The golang website provides a good resource on how formatting/naming conventions within the language.

https://golang.org/doc/effective_go.html

## gofmt
_Reference from the [website](https://golang.org/doc/effective_go.html):_ The `gofmt` program (also available as `go fmt`, which operates at the package level rather than source file level) reads a Go program and emits the source in a standard style of indentation and vertical alignment, retaining and if necessary reformatting comments.
```go
type T struct {
    name string // name of the object
    value int // its value
}
```

`gofmt` will line up the columns:
```go
type T struct {
    name    string // name of the object
    value   int    // its value
}
```
## Line Length
Line length set to: **88**

_Reference from the [website](https://golang.org/doc/effective_go.html):_ Line length Go has no line length limit. Don't worry about overflowing a punched card. If a line feels too long, wrap it and indent with an extra tab. 

To assist other contributors, metaphor sticks to a fixed max length of 88 chars. This might be increased if required.

# Postgres
## Naming convention
### Table names
* All table names to be singular
* No spaces in table names
* All table names to be lower case with underscores (e.g. `table` or `table_name`)

### Column names
* All column names to be singular
* No spaces in column names
* All column names to be lower case with underscores (e.g. `column` or `column_name`)
* Do not prepend the column name with the table name

### Keys
* `id` to be the preffered naming convention for the primary key of the table
* `<table>_id` to be the name of the foreign key column (e.g. `product_id` is the `id` corresponds to the id of table `product`)

### Constraints
* All contraints to be named
* Primary keys to be named: `pk_<table>`
* Foreign keys to be named: `fk_<this table>_<foreign key table>'`