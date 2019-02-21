### About Closure Compiler renaming


A three part series from 2011 on Google Closure Compiler property renaming:

- [Part 1](http://closuretools.blogspot.com/2011/01/property-by-any-other-name-part-1.html), about property renaming with advanced optimizations
- [Part 2](http://closuretools.blogspot.com/2011/01/property-by-any-other-name-part-2.html), property renaming policies that didn't work
- [Part 3](http://closuretools.blogspot.com/2011/01/property-by-any-other-name-part-3.html), 2011's state-of-the-art property renaming tools

About [Type Based Property Renaming](https://github.com/google/closure-compiler/wiki/Type-Based-Property-Renaming), which were enabled by default in 2015

### Function inlining

GCC does not seem to track call sites that use `reflect/objectProperty` to look up keys in objects. So, methods accessed using renamable keys may return incorrect values. 

- use of `goog.reflect.objectProperty` does not prevent function inlining. see: https://github.com/google/closure-compiler/issues/2437, https://github.com/google/closure-compiler/issues/2751
