* Check Python version

```python --version```

* `python` command uses python2 be dafault

* Use ```python3``` command to use python3

* Make `python` command use python3 by adding below line in .bash_profile file

`alias python=python3`

* `python` command launches interactive prompt

* enter `exit()` or `ctrl+D` to exit interactive prompt

* Start a line with `#` to make it a single line comment

* No `;` to end lines, just white spaces

* variavble names in small cases, if need multiple works use `_`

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

