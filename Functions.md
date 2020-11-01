## A program is written for two audiences. Naturally, we write code for computers to execute. However, we spend long hours reading and modifying the code. Thus, programmers are another audience for programs. So, writing code is also a form of human-to-human communication. In fact, it makes sense to consider the human readers of our code our primary audience.

# KISS - Keep It Simple, Stupid!
Functions should be kept as simple as possible! The power of functions comes in combining them, not from making an individual function overly complex.

If your function is doing more than one thing, it should probably be split into multiple functions

The power of functions comes not from having one highly complex function, but rather from many small and simple functions that, when working together, create something complex.

* See the example of helper function implementation below for an illustration of this

# parameters vs arguments
when defining a function, in parens are the parameters:
``` python
def some_function(para1, para2, para3)
```
arguments are what you put into the function when you call it:
``` python
some_function(arg1, arg2, arg3)
```

# multiple parameters and arguments
If you find that your function has more than 4 parameters, then the function might be doing too much. In these cases, you should likely split it into multiple functions.

# Args and Kwargs
*args and **kwargs

generally speaking you want to keep the number of parameters in a function definition relatively low. However, there are some cases where you will want the users of your function to have the ability to pass in an arbitrary number of arguments. Enter *args and **kwargs.

Unnamed and keyword arguments: Both *args and **kwargs are used to pass in an arbitrary number of unnamed and keyword arguments to a function, respectively.

It is important to understand that the words args and kwargs are not necessary, merely Python convention (one that shouldn't be altered without good reason, mind you). The syntax that matters is the * and the ** operators.

## *args:
as a parameter allows you the user to pass in an arbitrary number of unnamed arguments to the function.

When you use this in a function definition, it must come after all other parameters and when you use it, all of the arguments passed in will be wrapped up in a tuple.

Example:
``` python
def human(name, *args):
    print(f"Name: {name}")
    for item in args:
        print(args)

human("Johanne", 45, "auburn", "elephant", "buick")
```

## **kwargs:
**kwargs is a dictionary that allows you to pass in named arguments. They can be unpacked like a dictionary within the function. Example:
``` python
def human(**kwargs):
    for k, v in kwargs.items():
        print(f"{k}: {v}")

human(name="Johanne", age="45", hair="auburn", animal="elephant", car="buick")

```

# default arguments
When defining a function, if the argument that will be passed into a certain parameter will rarely change, you can specify a default value. If a default value is set, then the user is not required to pass an argument into that function for that parameter. Example:
``` python
def solve_a_problem(a, b, c, parameter_that_rarely_changes=1):
    '''
    Dummy Function.

    Parameters
    ----------
    a : (type of a)
        A short description of how parameter a is used.

    b : (type of b)
        A short description of how parameter b is used.

    c : (type of c)
        A short description of how parameter b is used.

    parameter_that_rarely_changes : (type of parameter_that_rarely_changes)
        A short description of how parameter parameter_that_rarely_changes is used.

    Returns
    ----------
    Something cool
    '''
    pass


#call the function
solve_a_problem(1, 2, 3, 2)

#or
solve_a_problem(a=1, b=2, c=3, parameter_that_rarely_changes=2)
```
#return
return is used to return an object from a function<br>
if a return is not specified, the function will return a None object

print is not the same as return<br>
``` python
print() prints to the console for the user to see
return returns a value from the function to be used
```



# Example of implementation of helper functions:

``` python
''' Complete the functions called find_divisors(), is_prime(), and find_next_prime().

The function find_divisors() should find all the integers that evenly divide the parameter and return them in a list.

The function is_prime() should find all the integers that are divisors of the given number, and should return True or False depending on if it is prime or not.

The function find_next_prime() should determine the next prime number as you increment. '''
def find_divisors(n):
    """
    Finds all integers which evenly divide n.

    Parameters:
    ----------
    n : int
        A positive integer.

    Returns:
    ----------
    list :
        A list of the divisors of n.
    """
    divisors = []
    
    for num in range(1, n+1):
        if n%num ==0:
            divisors.append(num)
            
    return divisors


def is_prime(n):
    """
    Determines if a number is prime.

    Parameters:
    ----------
    n : int
        A positive integer.

    Returns:
    ----------
    boolean :
        Whether n is prime.
    """
    flad = False
    if n == 1:
        return False
    elif n == 2:
        return True
    else:
        for num in range(2, n):
            if n%num != 0:
                flag = True
            else:
                return False
    return flag


def find_next_prime(n):
    """
    Finds the next prime number after n.

    Parameters:
    ----------
    n : int
        A positive integer.

    Returns:
    ----------
    int :
        The next prime number.
    """
    
    while True:
        n+= 1
        if is_prime(n):
            return n
            
```

# doctrings are important
Description - A short description (2 - 3 sentences) describing what the function does.

Parameters - A list of the parameters, what type they should be, and a small (1 - 2 sentence) description of that parameter and how it is used.

Return - The type(s) and a short description of the object(s) the function returns