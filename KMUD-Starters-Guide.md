Thank you for your interest in KMUD.

## Setup

For general setup on most systems:
1. Run: git clone https://github.com/kristianoye/kmud
2. Run: npm install
3. Run: startmud --setup
4. Run: startmud

## Advanced Options

The setup wizard will guide you through configuring the basic MUD options (like MUD name, available ports, etc) but the configuration file allows you to alter the behavior of the MUD and driver in very substantial ways.  WARNING: Changing these settings can have unintended results and should be only modified if you know what you are doing! 

For a detailed explanation of the mudconfig.json file, see the [[Config Explained]] page.

`  "driver": {`
    `"core": "single-core",`
    `"useObjectProxies": false,`
    `"useRevocableProxies": false,`
    `"objectCreationMethod": "fullWrapper",`

### Object Proxies

To more closely mimic MudOS/FluffOS, you may set driver.useObjectProxies to true (default is false).  Using object proxies will wrap every game object in a JavaScript proxy object so that every method and property call is intercepted and the calling object is placed on an object stack.  This data is then used by the previous_object() efun and various driver applies (valid_read, valid_write, etc).

If useObjectProxies is turned off then previous_object() behavior may still be achieved by using other driver functionality (see objectCreationMethod).  If useObjectProxies is false and no wrappers are used then previous_object() will return master copies of all objects (e.g. you will not get the exact instance from the call stack as expected).

### Object Creation Method

There are currently three supported object creation methods.  This dictates how the driver should invoke constructors when creating in-game objects.  The options are:

* inline - Object constructors are called directly without any other fancy logic.
* thinWrapper - A thin wrapper class is created for every object instance (not terribly useful).
* fullWrapper - A wrapper class is created for every object instance.  The wrapper class contains method overrides for all methods defined in the parent class.  This allows objects to appear in the Node stack with their in-game filename (e.g. /world/domain/obj/sword#3.
