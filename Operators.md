EVIL has operators, like any other language. The operators' behavior, however, might be surprising to people using normal programming languages. This page will try to help you grasp the messed up logic behind them.

## Utility operators
### `@`
This is the "ToString" operator. It is a unary operator. Converts whatever is on its right-hand side to a string representation.
```
var number = 10
var number_as_string = @number // number_as_string == "10"

var table = { 1, 2 }
var table_as_string = @table // table_as_string == "Table(2)" because of 2 elements

var func = fn(a, b, c) { }
var func_as_string = @func // func_as_string == "Function(3)" because of 3 parameters

// assuming io.println is a built-in
var io_println_as_string = @io.println // io_println_as_string == "ClrFunction(1)" because of 1 parameter
```

### `#`
This is the "Length" operator. It is a unary operator. Attempts to retrieve a length of a valid data type as a number.
```
var str = "i am a string"
var str_len = #str // str_len == 13

var table = { 1, 2, 3 }
var table_len = #table // table_len == 3

var func = fn() { }
var func_len = #func // will throw an error because functions are not supported by this operator - same applies to a number.
```

### `?`
This is the "NameOf" operator. It is a unary operator. Attempts to retrieve a variable name in scope by its identifier and return it as a string.
```
var a_number = 10
var a_number_identifier = ?a_number // a_number_identifier == "a_number"
```

### `??`
This the "ExistsIn" operator. It is a binary operator. Attempts to check for existence of a key in a table or a character in a string.
```
var table = {}
table["test"] = 1234
var test_exists = "test" ?? table // test_exists == 1

var string = "the quick brown fox jumps oer a lazy dog"
var v_exists = "v" ?? string // v_exists == 0
```

### `->`
This is the member access operator. It is a binary operator which you can chain to get to a certain value using identifiers as keys. It is a table-specific operator.
```
var table = {}
table["test"] = {}
table["test"]["test2"] = 10

var value = table->test->test2 // value == 10
```

### `<-`
This is the key initializer operator. It is a binary operator which you can use to initialize tables using keys in associative array style. It is a table-specific operator.
```
var table = {
  "key1" <- "value1",
  "key2" <- 1234,
  "my_func" <- fn() { io.println("yay") },
  24 <- 48
}
```