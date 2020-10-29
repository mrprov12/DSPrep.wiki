# break, continue, pass

  break and continue are commonly used within loops to either bypass some code or exit the loop itself. There are a number of reasons you may want to do this, either to optimize your code, or to prevent further or unnecessary calculation. In general pass can be seen as a placeholder for code in order to allow your function or loop to run.

### break out of for loop:
```python
# this for loop will exit after 50
for num in range(100):
    print(num)

    if num == 50:
        break

def is_prime(n):
    prime = True

    if n == 1:
        return False
    elif n == 2:
        return True
    else:
        for i in range(2, n):
            if n % i == 0:
                prime = False
                break

    return prime

#break out of while loop
while True: # note, infinite loop
    input = input('Do you want to continue looking at this message? Spell the word "commitment" correctly in order to exit, otherwise we\'re doing this forever... ')

    if input == 'commitment':
        break
```

### continue for skipping loops:
```python
not_squares = []

def is_square(num):
    for i in range(2, num):
        if i**2 == num:
            return True
        if i**2 > num:
            break

    return False


for num in range(2, 101):
    if is_square(num) == True:
        continue
    not_squares.append(num)

print(not_squares)
```

### pass:
used as a place holder in an unfinished function