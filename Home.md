## More notes

### Extending the global `object`

It's possible to implement `ILookup` for "all" JavaScript objects, as explained by Mike Fikes (https://twitter.com/mfikes?lang=en) [here](https://stackoverflow.com/questions/49726019/can-you-destructure-a-javascript-object-in-clojurescript/49848352#4984835). 

Notes:

- This will only have an effect on plain objects whose prototype is `js/Object`, _not_ for any other kind of object. It won't work for browser events or React components.
- it mutates the global js/Object
- it won't work with renamable keys

How it's done:
> Associative destructuring is based on get, which can be mapped onto goog.object/get for JavaScript objects by extending them to ILookup:
> ```
> (extend-type object
>  ILookup
>  (-lookup 
>   ([o k] 
>     (goog.object/get o (name k)))
>   ([o k not-found] 
>     (goog.object/get o (name k) not-found))))
