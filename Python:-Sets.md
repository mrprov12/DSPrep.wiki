# creating sets
Using the set() builtin.

Using the curly brackets with at least one element in the set upon initialization. If you simply do x = {}, Python will default to calling x a dict. You'll notice that curly braces {} are used to create both dicts and sets. When initializing objects this way, Python is able to differentiate which one you want by the presence (or absence) of the colon : followed by a value.

can cast lists, tuples, and strs using set()
    cast in any order

#functions and methods

.add(elem)
   add to set

.remove(elem)
   remove element from set

.union(other_set)
see stats:sets page

.intersection(other_set)
see stats:sets page

.difference(other_set)
see stats:sets page

# sets as accumulators
see accumulator page