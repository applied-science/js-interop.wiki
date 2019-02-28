## More notes

### Extending the global `object`

It's possible to implement `ILookup` for "all" JavaScript objects, as explained by Mike Fikes [here](https://stackoverflow.com/questions/49726019/can-you-destructure-a-javascript-object-in-clojurescript/49848352#4984835). This will only have an effect on plain objects whose prototype is `js/Object`, _not_ for any other kind of object (eg. it won't work for browser events or React components). It also mutates the global `js/Object`.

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
