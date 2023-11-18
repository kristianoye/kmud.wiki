KMUD is [[Transpiled]] to ECMA script and adds some syntactic sugar to make it more like other OOP languages:

* Object properties and methods may be prefixed with access declarations:
   * private - Private data is only accessible by the type that defines said method/property
   * protected - Protected data is accessible by the defining type and related types that inherit it.
   * public - Public data is accessible by any other type in the game.
   * package - Package methods and properties may be accessed by types defined in the same module.

* Well-defined properties -  Objects defined in the game must expose their data through well-defined properties at compile time.  Javascript/EMCA script treat objects like dictionaries where ad-hoc properties may be added on at any time.  KMUD will throw an error if you try this as the objects are sealed when they are constructed.  This is to enforce interface integrity (even though new properties may be added or removed and the module re-loaded into memory while the game is still running).

* set/get pseudo operators - The object properties themselves will use the set/get operators to actually store and fetch their data from the underlying storage object.  KMUD objects store their instance data in a hidden object so that the instance itself may be swapped out with new versions without any ill effects.  The in-game object is merely an interface with validation logic and other useful methods.

* wrappers (vs objects) - Objects in the game may be represented by direct reference or by using wrappers.  A wrapper is a function that returns a direct reference to an object.  If a piece of code is going to store a reference to a particular object then it should store a wrapper since the wrapper will update automatically if the underlying object is re-compiled whereas a direct reference will go stale (and prevent proper garbage cleanup).  You can think of a wrapper as a proxy or a pointer (although it is not really either of those things).

```
let player = thisPlayer(),
      playerWrapper = wrapper(player); 

   /* some update changes name from Bob to Frank */

  writeLine(player.name); <-- Prints Bob and causes memory leak
  writeLine(playerWrapper().name); <-- Prints Frank
```
* Disallowed ECMA patterns - ECMA script is very flexible, but in order to safeguard against malicious code, certain aspects are considered errors if used in "MUDScript".  Use of these patterns would potentially allow code to circumvent the driver's custom call stack maintenance (and thus the security measures).   These patterns include:
   * func.apply(thisArg, [])
   * func.call(thisArg, ...)
   * func.bind(thisArg), and also includes attempts to circumnavigate this policy, e.g.:
   * func\['call'\](master(), 'shutdown')
   * func\['ca' + 'll'\](master(), 'shutdown')
   * var totallySafe = 'call'; func\[totallySafe\](master(), 'shutdown')