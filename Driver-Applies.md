### What is an "apply" anyway?
A driver apply is an API.  It is an API that a mudlib implements and that the driver calls to either: (1) do something, or (2) return some information.

Contains the most up-to-date list of applies supported by the driver. What is an apply?

* applyCompileVirtual(filename, args[]): This method is called if a physical file cannot be found to load an object for a particular request.  This gives the mudlib the opportunity to dynamically create an object.  Players are generally created dynamically (e.g. loadObjectAsync('/players/f/foo') clones /lib/player.  The default name of this apply is 'compileVirtualObject'