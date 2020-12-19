### Cannot use scipy weave.blitz to compile? (on windows it gives all kinds of errors) ###
* Install WinPython 2.7 32bit (works there)
* also installed all these just in case minGW [x]base, [x]fortran, [x]gcc-g++

### Error: python class AttributeError: '...' object has no attribute '...'
* Attribute doesn't exists (for example self.__myvar, cannot use it unless it has been set first)
* http://blog.thedigitalcatonline.com/blog/2015/01/12/accessing-attributes-in-python/

### NameError: global name '' is not defined
* class A and class B
* Cannot access global myvar (defined inside class A, where myvar is instance of class B)
* instead, inside class B replace asd = myvar with asd = self

### ModuleNotFoundError: No module named 'requests'
* pip install requests

### in loads raise TypeError(f'the JSON object must be str, bytes or bytearray, 'TypeError: the JSON object must be str, bytes or bytearray, not Response
* result is array? access it with [0] or so

### python TypeError: a bytes-like object is required, not 'str'
* you opened file with 'wb' (binary mode), remove 'b')

### TypeError: can only concatenate str (not "numpy.int32") to str
* not +, use comma: print("sum=", np.sum(r))

### f.write(np.sum(r)+"\n") numpy.core._exceptions.UFuncTypeError: ufunc 'add' did not contain a loop with signature matching types (dtype('<U11'), dtype('<U11')) -> dtype('<U11')
* convert to int separately,
* rsum = int(np.sum(r))
* f.write(str(rsum)+"\n")

### csv writer add extra end of line
* https://stackoverflow.com/a/3191811/5452781