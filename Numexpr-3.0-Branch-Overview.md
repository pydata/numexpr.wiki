Numexpr is extremely valuable in scientific computing for memory-bound applications because it allows consecutive operations to be executed in cache-sized blocks, using full multi-threading. However, Numexpr uses 1-byte `signed chars` as the word for the virtual machine. This imposes severe limits on the number of operations that can be enumerated within the 127 available numbers. As such, the only data types previously available were: `bool`, `int32`, `int64`, `float32`, `float64`, `complex128`, and `string8`. Changing to `unsigned chars` permits 255 operations, but this only allows for about 1-2 more data types.

Branch is currently at:

https://github.com/robbmcleod/numexpr/tree/numexpr-3.0

Therefore the virtual machine was re-written to operate on 4-byte words (i.e. `int32`s), which is now the prototype for the `numexpr-3.0` branch. The instructions are now passed in as Python `bytearray` and signatures as a `tuple`/`list`, rather than Python strings, which allows for null characters in the instructions. The words are then constructed in C by byte shifting. This implies there are over 4 billion possible op-codes, which "should be enough for anybody." I also considered using `UTF-32` words but this looked to cause problems between Python 2.7 and 3+. 

Now types are encoded by up to four-characters, which allows separation of the type's kind (`bool, integer, float, complex, string`) from its byte-order.  That is, 

+ `b` -> `b1` (8-bit boolean)
integers were not being properly cast on 64-bit operating systems
+ `f` -> `f4` (64-bit double-precision float)
+ `d` -> `f8` (64-bit double-precision float)
+ `c` -> `c16` (128-bit double-precision complex)
+ `x` -> `c8` (64-bit single-precision complex, newly implemented)
+ `s` - > `s1` (1-byte string)
+ `n` - > `n0` (None)

Support for Python built-in types will be phased out, and they will be cast to machine-appropriate numpy equivalents with explicit byte-order.  

The status of the `numexpr-3.0` branch at present (14-Feb-2016) is as follows: the machine builds successfully, and works on basic cases. There are many problems with the testing module, most of which look like casting problems. I was not able to attach a debugger to the C code so a large amount of debugging output is generated. These need to be `#define`'d away before any benchmarking can be done.  

The TODO list is as follows:

1. Convert from distutils to setuptools, to enable more easy distribution options.
2. Test the use of templates, probably starting with the complex function set (essentially merging `complex_functions.hpp` and `complexf_functions.hpp`), in combination with the heavy use of macros in Numexpr, to reduce the amount of hand-written code needed to introduce new data types. My goal is to have 3-4 function sets: one for ints, one for floats, and one for complex, and potentially one for strings, that are templated so they can operate on any byte-order.
3. Casting rules should, going forward, match those as numpy, as much as is reasonably possible. This must be done concurrently with adding the missing data types.
4. The list of operation codes in opcode.hpp should be procedurally generated using Python by distutils before compilation. This will, in conjunction with templates, reduce the large amount of hand-editing done to add functions or types.
Another question then is whether the separate list of funccode.hpp is necessary since 4 billion op-codes are now available. The `func_xxx` opcodes add a large amount of complexity to the virtual machine (changes propagate to about 4-5 different places in the code base), and more overhead to those operations.  
5. Optimize:
    + Build benchmarking functionality, and allow the block-size to be altered at compile time.  Then distutils can optionally build several copies and benchmark them, so that each architecture can have its block-size optimized
    + Better optimize the code for the Intel compiler. 
    + Figure out how to detect hyperthreading, and limit the default number of threads to the number of physical cores.  
    + Look again at vectorized instructions if the Intel compiler cannot vectorize loops automatically.
6. Write a documentation on how the virtual machine works so that other contributors will have an easier time learning the code. This should be done when the code-base is ready for expansion to include more of numpy.  
7. Major release of Numexpr-3.0.
