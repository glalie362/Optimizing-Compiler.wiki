### Design Goals
- Clear and readable syntax 
- Simple, unambiguous grammar for straightforward parsing
- Imperative core with expressive constructs where useful
- Pragmatic, designed to work with you - not against you

### Language Constructs

#### Function Definition
```
function my_function (const x : int) : int {
  return x + 5
}
```

#### Variable Declaration
- Mutable Form `var x : int = 0`
- Constant Form `const x : int = 0`

#### Branching
- Statement Form `if x do y`
- Expression Form `const a : int = if x then b else c`
- Block Form `if x { }`
- Block Expression Form `const a : int = if x do {...} then b else c`
- If-Else Form `if x { } else {}`

#### While Loop
- Statement Form `while x do y`
- Expression Form `const a : int = while x do y then z`
- Block Form `while x { ... }`
- Block Expression Form `const a : int = while x do { ... } then z`


