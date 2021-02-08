# Code Formatting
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