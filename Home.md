## More notes


### Extending the global `object`

Another way to get `lookups` to work with javascript objects is to extend the global `object` type to support the `ILookup` protocol, as explained by [@mfikes](https://twitter.com/mfikes?lang=en)  https://stackoverflow.com/questions/49726019/can-you-destructure-a-javascript-object-in-clojurescript/49848352#49848352

> Associative destructuring is based on get, which can be mapped onto goog.object/get for JavaScript objects by extending them to ILookup:
> ```
> (extend-type object
>  ILookup
>  (-lookup 
>   ([o k] 
>     (goog.object/get o (name k)))
>   ([o k not-found] 
>     (goog.object/get o (name k) not-found))))

Things to know about this approach:
- it mutates the global js/Object
- it won't work with renamable keys
- it will only apply to "plain" javascript objects, and so won't help if you are trying to read keys from any other kind of object, like a React `Component` or a browser `Event`. Of course, you could also mutate these types in a similar fashion, `(extend-type react/Component ILookup ...)`