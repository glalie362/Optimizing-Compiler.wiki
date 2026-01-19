# Language Examples

### N'th Fibonacci
```
function fib() : int {
  var it : int = 0
  var a : int = 0
  var b : int = 0
 
  while it < 5 {
    const c : int = a + b
    b = a
    a = c
    it = it + 1
  }

  return a
}
```


### Tuples (In development)
```
function fib() : int {
  var it : int = 0
  var a : int = 0
  var b : int = 0

  while it < 5 do (a, b, it) = (b, a + b, it + 1)
  
  return a
}
```
