## Contents
- [Comments](#comments)
- [Variables](#variables)
- [Functions](#functions)

## Comments
Tulun comments are *pythonic*, in that the **#** (hashtag) character denotes the start of a comment. Unlike Python, however, Tulun allows for **multiline** comments.
```
# Hi there! I'm an inline comment! #

#:
 Hello!
 I'm a multiline comment!
:#
```
*Note: it is not recommended to not 'close' your inline comments as it can break some syntax highlighters. Although, it will not be misinterpreted by Tulun itself.*
```
# this
will
break #
```
*Note: multiline comments that sit on one line only act in exactly the same way as inline comments.*
```
# this #
#: is the same as this :#
```

## Variables
In Tulun, there are *three* ways of using variables:

* **accessing** (`variable-name`)
* **assigning** (`variable-name => value`)
* **changing** (`variable-name -> value`)

**Accessing** works the same way as it does in any other programming language - it gets the value of a variable. If you assigned `x` to `42`, accessing `x` gets you `42`.

**Assigning** also works the same as most other programming languages. It's JavaScript's equivalent of `let`; a variable created via assignment is local to the scope it was created in. You should always create a variable with assignment.

(By the way, the typical format for variable names in Tulun is *dash-case*, which is not supported by most other languages; so keep that in mind!)

Assigning a variable and then accessing it:
```js
x => 5;
print(x); # 5
```
Assigning a variable inside a scope, then attempting to access it:
```js
foo => {
  x => 3;
  print(x); # 3
};

foo();
print(x); # Variable not defined, so error
```

**Changing** is different in that it modifies the value of an already created variable. This makes it so that when you access the variable later, it takes the value assigned by the change.

Assigning a variable outside a scope, changing it inside a scope, and then accessing it:
```js
x => 42;

foo => {
  x -> 15;
};

foo();

print(x); # 15
```
Now, the question is, how is this useful? You don't want a function changing some variable it shouldn't have access to!

Because _everything_ you can do in Tulun is a function. Let's look at this example...
```js
some-condition => lt(3, 5);
some-variable => 'default';

if(some-condition, {
  # do something with some-variable #
  some-variable => 'new value';
});

print(some-variable); # default #
```

Yikes! We did something to `some-variable` inside our `if` handler, but it wasn't changed outside! The solution is change:

```js
some-condition => lt(3, 5);
some-variable => 'default';
	
if(some-condition, {
  # do something with some_variable #
  some-variable -> 'new value';
});

print(some-variable) # new value #
```

As you can tell it did as would be expected. Assigning creates a new variable from a scope, while changing changes the value of a variable in any scope it has access to.

## Functions
In Tulun, **functions are king**. Pretty much everything (including [things like if!](Builtins#ifexpression-true-callback-false-callback)) are functions. Because of this, you have *many* options when defining them.
```python
x => {
  # this is the function 'body' #
  print('function x() was called!');
};

# functions are called with parentheses/brackets #
x(); # prints "function x() was called"
```
The above example showcases a **non-argumented function**, where the function simply executes it's body and then continues on. However, if, for example, you wanted to make your own function that **takes arguments**, then you have to use parentheses/brackets when defining:
```python
x => (y, z) {
  # the variables `y` and `z` are now defined #
  print('y is:', y);
  print('z is:', z);
};

# arguments are separated by commas #
x('hello', 'world'); # prints "y is: hello" and "z is: world"
```

*Note: shorthand functions are being implemented.*