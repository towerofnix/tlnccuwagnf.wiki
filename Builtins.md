####**if**(expression, true-callback, *false-callback*)
Evaluate `expression`, and call `true-callback` if it returns `true` and `false-callback` if it returns `false`.
```python
foo => true;

if(foo, {
  print('foo is true!');
}, {
  print('foo is false!');
});

# false-callback is optional #
if(foo, {
  print('foo is true!');
});
```

---

####**print**(...arguments)
Print all the `arguments` to the console.
```python
print('Meow', "I'm a cat!"); # Meow I'm a cat! #
```

---

####**concat**(...strings)
Join all the `strings` together.
```python
concat('foo', 'bar', 'baz'); # 'foobarbaz' #
```
**Note: the recommended way to call this operator is by using [surround functions](Syntax#surround-functions).**

---

####**obj**()
Create an empty object.
```python
foo => obj();
foo.bar > 'baz';
```

---

####**+**(x, y); **-**(x, y); **/**(x, y); __*__(x, y)
####add(x, y); minus(x, y); divide(x, y); multiply(x, y)
Math.
```python
+(5, 6);  # 11 #
-(11, 1); # 10 #
/(15, 3); #  5 #
*(2, 3);  #  6 #
```
**Note: the recommended way to call these operators is by using [surround functions](Syntax#surround-functions).**

---

####&(foo, bar); !(baz); |(blap)
####**and**(foo, bar); **not**(baz); **or**(blap)`
Logic.
```python
and(true, true); # true  #
not(true);       # false #
or(true, false); # true  #
```
**Note: the recommended way to call these operators is by using [surround functions](Syntax#surround-functions).**
---

#### =(x, y); <(x, y); >(x, y)
####**eq**(x, y); **lt**(x, y); **gt**(x, y)
Are `x` `y` equal (numbers only!), is `x` less than `y`, is `x` greater than `y`, respectively. _Returns a boolean_.
```python
eq(3, 3); # true  #
lt(1, 2); # true  #
gt(1, 2); # false #
```
**Note: the recommended way to call these operators is by using [surround functions](Syntax#surround-functions).**

---

####**is**(a, b)
Is `a` the same as `b`. _Returns a boolean_.
```python
is(foo, bar);     # false #
is(baz, baz);     # true  #
is('Foo', 'Foo'); # true  #
```
**Note: the recommended way to call this operator is by using [surround functions](Syntax#surround-functions).**

---

####**loop**(fn)
Repeat until the given `fn` returns something other than `true`. You can create some pretty fancy stuff with this:
```python
# while loop #
while => (test, f) {
  if(test(), {
    loop({
      f();
      return(test());
    });
  });
};

# reverse while loop #
until => (test, f) {
  while({
    return(not(test()));
  }, f);
};
```

---

#### sleep(seconds)
Pause the entire interpreter for `seconds` seconds.

```python
print('Sleeping for five seconds...');
sleep(5);
print('Finished!');
```

---

####**use**(filename)
Load the `filename` module. _Returns module_.

---

####**exists**(var)
Is `var` defined. _Returns a boolean_.

---

####**return**(something)
Returns `something` to the function caller. **May only be used within a function.**
```python
foo => {
  return('Hello!')
};
foo(); # Hello! #
```
**Note: return() will not behave like other languages when used within an if() - return() will return to the if(), not the (likely desired) top-level function caller.**