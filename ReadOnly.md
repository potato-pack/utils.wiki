A class for Read-Only Attributes

```
>>> from pyutils import ReadOnly
>>> my_readonly_variable = ReadOnly("Hello World")
>>> my_readonly_variable
Hello World
>>> my_readonly_variable = "ABC"
AttributeError: property 'value' of 'ReadOnly' object has no setter
```

