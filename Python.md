* Check Python version

```python --version```

* `python` command uses python2 by dafault

* Use ```python3``` command to use python3

* Make `python` command use python3 by adding below line in .bash_profile file

`alias python=python3`

* `python` command launches interactive prompt

* enter `exit()` or `ctrl+D` to exit interactive prompt

* Use CTRL+L to clean the python prompt screen

* Start a line with `#` to make it a single line comment

* No `;` to end lines, just white spaces

* variable names in small cases, if need multiple words use `_`

## Strings

message = 'Hello World'
message = ' Bobby\'s World' - \ is escape character
message = "Booby's World"
message = ' He said "Hello" '

Multiline strings
my_multiline_string = """ Hello,

How are you"""

* Length of string
message = "Hello World"
`print len(message)` - Prints 11

* Access individual character of string
`print message[0]` - Prints H

* `print message[11]` - Throws error `IndexError:string index out of range`

* `print message[0:5]` or `print message[:5]` - prints "Hello"

[inclusive: not inclusive]

* Method is a function that belongs to an object

* `message.lower()` - returns lower case

* `message.upper()` - returns upper case

* `message.count('H')` - returns 1, if you pass a string that doesnt exist in message it returns 0

* `message.find('World')` - returns 6 - index where World starts

Profiling : Technique to determine which part of code takes how much execution time.

Check cProfile and gprof2dot works

http://www.greenteapress.com/thinkpython/html/thinkpython013.html

## Tuples

### Tuples are immutable

* A tuple is a sequence of values. The values can be any type, and they are indexed by integers, so in that respect tuples are a lot like lists. **The important difference is that tuples are immutable.**

* Syntactically, a tuple is a comma-separated list of values:

```t = 'a', 'b', 'c', 'd', 'e'```

* Although it is not necessary, it is common to enclose tuples in parentheses:

```t = ('a', 'b', 'c', 'd', 'e')```

* To create a tuple with a single element, you have to include a final comma:

```
>>> t1 = 'a',
>>> type(t1)
<type 'tuple'>
```

* A value in parentheses is not a tuple:
```
>>> t2 = ('a')
>>> type(t2)
<type 'str'>
```

* Another way to create a tuple is the built-in function tuple. With no argument, it creates an empty tuple:
```
>>> t = tuple()
>>> print t
()
```

* If the argument is a sequence (string, list or tuple), the result is a tuple with the elements of the sequence:
```
>>> t = tuple('lupins')
>>> print t
('l', 'u', 'p', 'i', 'n', 's')
```

* Because tuple is the name of a built-in function, you should avoid using it as a variable name.

* Most list operators also work on tuples. The bracket operator indexes an element:
```
>>> t = ('a', 'b', 'c', 'd', 'e')
>>> print t[0]
'a'
```

* And the slice operator selects a range of elements.
```
>>> print t[1:3]
('b', 'c')
```

* But if you try to modify one of the elements of the tuple, you get an error:
```
>>> t[0] = 'A'
TypeError: object doesn't support item assignment
```

* You can’t modify the elements of a tuple, but you can replace one tuple with another:
```
>>> t = ('A',) + t[1:]
>>> print t
('A', 'b', 'c', 'd', 'e')
```

### Tuple assignment

* It is often useful to swap the values of two variables. With conventional assignments, you have to use a temporary variable. For example, to swap a and b:
```
>>> temp = a
>>> a = b
>>> b = temp
This solution is cumbersome; tuple assignment is more elegant:
```

* ```>>> a, b = b, a```
The left side is a tuple of variables; the right side is a tuple of expressions. Each value is assigned to its respective variable. All the expressions on the right side are evaluated before any of the assignments.

* The number of variables on the left and the number of values on the right have to be the same:
```
>>> a, b = 1, 2, 3
ValueError: too many values to unpack
```

* More generally, the right side can **be any kind of sequence (string, list or tuple).** For example, to split an email address into a user name and a domain, you could write:
```
>>> addr = 'monty@python.org'
>>> uname, domain = addr.split('@')
```

The return value from split is a list with two elements; the first element is assigned to uname, the second to domain.
```
>>> print uname
monty
>>> print domain
python.org
```

## Tuples as return values

* Strictly speaking, a function can only return one value, but if the value is a tuple, the effect is the same as returning multiple values. For example, if you want to divide two integers and compute the quotient and remainder, it is inefficient to compute x/y and then x%y. It is better to compute them both at the same time.

* The built-in function divmod takes two arguments and returns a tuple of two values, the quotient and remainder. You can store the result as a tuple:
```
>>> t = divmod(7, 3)
>>> print t
(2, 1)
```

* Or use tuple assignment to store the elements separately:
```
>>> quot, rem = divmod(7, 3)
>>> print quot
2
>>> print rem
1
```

* Here is an example of a function that returns a tuple:
```
def min_max(t):
    return min(t), max(t)
```
max and min are built-in functions that find the largest and smallest elements of a sequence. min_max computes both and returns a tuple of two values.

## Variable-length argument tuples

* Functions can take a variable number of arguments. A parameter name that begins with * gathers arguments into a tuple. For example, printall takes any number of arguments and prints them:
```
def printall(*args):
    print args
```

* The gather parameter can have any name you like, but args is conventional. Here’s how the function works:
```
>>> printall(1, 2.0, '3')
(1, 2.0, '3')
```

* The complement of gather is scatter. If you have a sequence of values and you want to pass it to a function as multiple arguments, you can use the * operator. For example, divmod takes exactly two arguments; it doesn’t work with a tuple:
```
>>> t = (7, 3)
>>> divmod(t)
TypeError: divmod expected 2 arguments, got 1
```

* But if you scatter the tuple, it works:
```
>>> divmod(*t)
(2, 1)
```
## Lists and tuples
* zip is a built-in function that takes two or more sequences and “zips” them into a list of tuples where each tuple contains one element from each sequence. In Python 3, zip returns an iterator of tuples, but for most purposes, an iterator behaves like a list.

* This example zips a string and a list:
```
>>> s = 'abc'
>>> t = [0, 1, 2]
>>> zip(s, t)
[('a', 0), ('b', 1), ('c', 2)]
```
The result is a list of tuples where each tuple contains a character from the string and the corresponding element from the list.

* If the sequences are not the same length, the result has the length of the shorter one.
```
>>> zip('Anne', 'Elk')
[('A', 'E'), ('n', 'l'), ('n', 'k')]
```

* You can use tuple assignment in a for loop to traverse a list of tuples:

t = [('a', 0), ('b', 1), ('c', 2)]
for letter, number in t:
    print number, letter
Each time through the loop, Python selects the next tuple in the list and assigns the elements to letter and number. The output of this loop is:
```
0 a
1 b
2 c
```

* If you combine zip, for and tuple assignment, you get a useful idiom for traversing two (or more) sequences at the same time. For example, has_match takes two sequences, t1 and t2, and returns True if there is an index i such that t1[i] == t2[i]:
```
def has_match(t1, t2):
    for x, y in zip(t1, t2):
        if x == y:
            return True
    return False
```

* If you need to traverse the elements of a sequence and their indices, you can use the built-in function enumerate:
```
for index, element in enumerate('abc'):
    print index, element
The output of this loop is:

0 a
1 b
2 c
```

## 12.6  Dictionaries and tuples

Dictionaries have a method called items that returns a list of tuples, where each tuple is a key-value pair(In Python 3, items returns an iterator, but for many purposes, iterators behave like lists.).
```
>>> d = {'a':0, 'b':1, 'c':2}
>>> t = d.items()
>>> print t
[('a', 0), ('c', 2), ('b', 1)]
```

As you should expect from a dictionary, the items are in no particular order.

Combining dict with zip yields a concise way to create a dictionary:
```
>>> d = dict(zip('abc', range(3)))
>>> print d
{'a': 0, 'c': 2, 'b': 1}
```

Combining dict with zip yields a concise way to create a dictionary:
```
>>> d = dict(zip('abc', range(3)))
>>> print d
{'a': 0, 'c': 2, 'b': 1}
```

Combining items, tuple assignment and for, you get the idiom for traversing the keys and values of a dictionary:
```
for key, val in d.items():
    print val, key
The output of this loop is:

0 a
2 c
1 b
```
Again.


It is common to use tuples as keys in dictionaries (primarily because you can’t use lists). For example, a telephone directory might map from last-name, first-name pairs to telephone numbers. Assuming that we have defined last, first and number, we could write:

```directory[last,first] = number```
The expression in brackets is a tuple. We could use tuple assignment to traverse this dictionary.
```
for last, first in directory:
    print first, last, directory[last,first]
```
This loop traverses the keys in directory, which are tuples. It assigns the elements of each tuple to last and first, then prints the name and corresponding telephone number.




















