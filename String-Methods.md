# String Methods
### Strings are sequences
    Recall from earlier that strings are a sequence type in Python, but they are also immutable. This means they can be iterated through and sliced, for example, but do not support indexed reassignment or the del statement.

### declaring a string
  string = ''
  string = ""
  casting  -- > str(element_to_be_cast)

### repetition
  string*num repeats string num number of times

### containment
  "p" in "python"
    returns True

### [instance of dataype].[method]()

#### str.upper() <br>

#### str.lower() <br>

#### str.title() <br>
 
#### str.endswith()  <br>
  returns a boolean <br>

#### str.replace(x, y)<br>
  ie. "Homer" ->> replace('o', 'O')<br>
      returns "HOmer"<br>
      
#### help(str)<br>
   returns directory of str commands (exit w/ q)<br>

#### str.capitalize()<br>

#### string slicing:<br>
  [2:4] = [incl, ecl]<br>
  ie. in carrot, would return 'rr'<br>
  [4] would return 4th char<br>
 
#### concatenation:<br>
  'xyz' + '123'<br>
  returns 'xyz123'<br>
  
#### fstring: print(f"... {} ...")

#### .split([separator [, maxsplit]])<br>
  braks up str at specified separator<br>
  returns list of stirngs<br>
  seperator (optional): if not specified, any whitespace<br>
  maxsplit (optional): defines max number of splits; default is -1 meaning no limit<br>
  
#### .count(substring, start=..., end=...)<br>
  searches substring and returns # of instances

#### .format<br>
  "single_and_escaped = 'I won\'t use anything other than single quotes!"

#### .isspace()
  checks if character is a whitespace char liek ' ', '\t', '\n', '\r' etc

#### .index(substring[, start[, end]])<br>
  substring: to be search in str<br>
  start/end: (optional) within str [st:end]<br>
  returns lowed index in str where found<br>

#### .isalnum()<br>
  returns True is all char alphaneumeric<br>
  
#### .isalpha()<br>
  returns True if all char in alphabets<br>

#### .is digit()

#### .isnumeric()

#### .join(iterable)<br>
  "".join(lst)

  returns str by joining all elelments of an iterable, separated by a str separator<br> (concatenates)<br>
  data types: list, tuple, string, dict, set<br>
  file obj + obj defined with __iter__() or __getitem()__ method<br>

#### .replace(old, new[, count])<br>
  returns copy of str where all occuranes of a subsring are replaced by another substring<br>
  old: substring to replace<br>
  new: new substring to replace old<br>
  count: (optional) number of times to replace old with new (if not specified, will replace all)<br>