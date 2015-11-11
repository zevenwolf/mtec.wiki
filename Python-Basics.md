#Python

`print()`
When you want to print an int you have to type cast it message + str(number)

`type() – returns type of variable`

`dir() – all methods part of a variable`

`To set comments use the #`

Open python by typing python in terminal. Make sure of this class you are using python 3. Though most of these examples will work for python 2

`##Arithmetic `
`>>> 9 + 5`

`14`

`>>> 42 + (3 * 6)`

`60`

`>>> 9 / 4.0`

`2.25`

`>>> foo = 9`

`>>> bar = 5`

`>>> baz = 1.1`

`>>> foo + bar - baz`

`12.9`

##Strings

`>>> message = "python"`

`>>> message`

`'python'`

`>>> message + " is for lovers"`

`'python is for lovers'`

`>>> message = "bungalow"`

`>>> message[3]`

`'g'`
`>>> message[1:6]`

`'ungal'`

`>>> message[:3]`

`'bun'`

`>>> message[2:]`

`'ngalow'`

`>>> message[-2]`

`'o'`

`>>> message[:]`

`'bungalow'`

`len(message)` - can be used to find a length of a string or list

`>>> 'a' in message`

`True`

`>>> 'x' in message `

`False`

`>>> 'foo' in 'food'`

`True`

`>>> 'foo' in 'horatio'`

`False`

##Using Lists

`>>> a = [66.25, 333, 333, 1, 1234.5]`

`>>> print a.count(333), a.count(66.25), a.count('x')`

`2 1 0`

`>>> a.insert(2, -1)`

`>>> a.append(333)`

`>>> a`

`[66.25, 333, -1, 333, 1, 1234.5, 333]`

`>>> a.index(333)`

`1`

`>>> a.remove(333)`

`>>> a`

`[66.25, -1, 333, 1, 1234.5, 333]`

`>>> a.reverse()`

`>>> a`

`[333, 1234.5, 1, 333, -1, 66.25]`

`>>> a.sort()`

`>>> a`

`[-1, 1, 66.25, 333, 333, 1234.5]`

`>>> a.pop()`

`1234.5`

`>>> a`

`[-1, 1, 66.25, 333, 333]`

##Loops

`for i in list:`

       `print(i)`

`for i in range(10):`

	`print(i)`

##Randomizing

`import random`

`To randomize a list: Random.choice(a)`

`To randomize a range of numbers: Random.randrange(a,b)`


