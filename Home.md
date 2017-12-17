Welcome to the MyReferences wiki!

# JDK 1.8 Notes

### VARG - Variable Length Arguments
Syntax: int ... args
> * A method can have “normal” parameters along with a variable-length parameter. However, the variable-length parameter must be the last parameter declared by the method. Can accept no value and values can be queried as regular array
> * There is one more restriction to be aware of: there must be only one varargs parameter.

Example: int doIt(int a, int b, double c, int ... vals) 

### Final Keyword
syntax: final (variable, class or method)
> Use for declare named constant and inheritance (Class and Methods). Inheritance enforces class can can't be extended and methods can't be overridden. 

Example: final void meth() 
