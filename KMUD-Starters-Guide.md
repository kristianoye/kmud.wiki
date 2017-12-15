Thank you for your interest in KMUD.

## Setup

For general setup on most systems:
1. Run: git clone https://github.com/kristianoye/kmud
2. Run: npm install
3. Run: startmud --setup
4. Run: startmud

## Advanced Options

The setup wizard will guide you through configuring the basic MUD options (like MUD name, available ports, etc) but the configuration file allows you to alter the behavior of the MUD and driver in very substantial ways.  WARNING: Changing these settings can have unintended results and should be only modified if you know what you are doing! 

### Object Proxies

To more closely mimic MudOS/FluffOS, you may set driver.useObjectProxies to true (default is false).  Using object proxies will wrap every game object in a JavaScript proxy object so that every method and property call is intercepted and the calling object is placed on an object stack.  This data is then used by the previous_object() efun and various driver applies (valid_read, valid_write, etc).

If useObjectProxies is turned off then previous_object() behavior may still be achieved by using other driver functionality (see objectCreationMethod).  If useObjectProxies is false and no wrappers are used then previous_object() will return master copies of all objects (e.g. you will not get the exact instance from the call stack as expected).


