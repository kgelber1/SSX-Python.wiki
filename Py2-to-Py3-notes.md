--------------------------------
Python 2 to 3 Notes:

I would reccomend adding: 
"from __future__ import division, print_function, absolute_import"

To the top of py2 files, making changes, then importing them over


a bytes-like object is required, not 'str:
- tmp = tmp.strip().split('\n') --python 2
- tmp = tmp.strip().decode().split('\n')  --python 3

'dict' object has no attribute 'has_key'
- if self.info.has_key('channel-names.txt' ):
- if 'channel-names.txt' in self.info.keys():

SyntaxError: invalid syntax
 - Print “thing”
 - print(“thing”)

SyntaxError: invalid syntax
 - Return x, y 
 - Return (x,y)

NameError: name 'xrange' is not defined
 - xrange 
 - range 

TypeError: 'float' object cannot be interpreted as an integer
- x / y
- x // y (to round to an integer)

SyntaxError: invalid syntax
 - raise ValueError, "p0 not given as a sequence and inspection"\
 -  raise (ValueError, "p0 not given as a sequence and inspection"\)

SyntaxError: invalid syntax
- except Usage, err
- except (Usage, err)


ModuleNotFoundError: No module named '__builtin__'
- import __builtin__ as builtin
- import builtins as builtin
