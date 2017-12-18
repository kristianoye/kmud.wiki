The MUD config is split into three primary sections:

* The [[MUD Section]] - The MUD section controls the high level attributes of the MUD such as name, the primary admin name, port bindings, and game features (e.g. intermud, autowiz, in-game mail, global PVP, etc).

* The [[MUDlib Section]] - The MUDlib section contains definitions specifying how the driver should interact with the MUD.  This contains master object apply definitions, important directory paths, master object constructor args, etc.

* The [[Driver Section]] - The driver section controls how the MUD compiler should handle object creation and how the game should conduct object-to-object interactions.

```{
   "mudlib": {
      "base": "./lib",
      "heartbeatInterval": 1000,
      "includePath": [
         "/base/include",
         "/sys/include"
      ],
      "applyNames": {
         "getPreloads": "epilog",
         "validExec": "validExec",
         "validRead": "validRead",
         "validWrite": "validWrite"
      },
      "inGameMaster": {
         "path": "/sys/daemon/GameMaster",
         "parameters": {
            "permissionsFile": "/sys/etc/permissions.json",
            "preloadsFile": "/sys/etc/preloads.json",
            "groupsFile": "/sys/etc/groups.json",
            "accessFile": "/sys/etc/access.json"
         }
      },
      "logDirectory": "/log",
      "loginObject": "/sys/lib/Login",
      "simulEfuns": "/sys/lib/SimulEfuns"
   },
   "driver": {
      "core": "single-core",
      "useObjectProxies": false,
      "useRevocableProxies": false,
      "objectCreationMethod": "fullWrapper",
      "compiler": {
         "virtualMachine": "vm",
         "components": [
            {
               "id": "JSXTranspiler",
               "name": "JSX Transpiler",
               "file": "./compiler/JSXTranspiler"
            },
            {
               "id": "LPCPreprocessor",
               "name": "MudOS Preprocessor",
               "file": "./compiler/LPCPreprocessor",
               "reusable": false
            }
         ],
         "languages": {
            ".js": {
               "id": "JavaScript",
               "loader": "MUDOSLoader",
               "name": "JavaScript Pipeline",
               "pipeline": []
            },
            ".jsx": {
               "id": "JSX",
               "enabled": true,
               "loader": "MUDOSLoader",
               "name": "MUD JSX",
               "pipeline": [
                  "JSXTranspiler"
               ]
            },
            ".c": {
               "id": "LPC",
               "enabled": false,
               "loader": "MUDOSLoader",
               "name": "LPC Pipeline",
               "pipeline": [
                  "LPCPreprocessor"
               ]
            }
         },
         "loaders": {
            "MUDLoader": {
               "name": "KMUD Standard Loader",
               "file": "./MUDLoader"
            },
            "MUDOSLoader": {
               "name": "MudOS Compatibility Loader",
               "file": "./MUDOSLoader"
            }
         }
      },
      "networking": {
         "endpoints": {
            "http": {
               "enabled": true,
               "handlers": [
                  {
                     "id": "default-http",
                     "file": "./network/HTTPClientEndpoint",
                     "name": "Standard Web Server (HTTP)",
                     "default": true
                  }
               ]
            },
            "https": {
               "enabled": false,
               "handlers": []
            },
            "telnet": {
               "enabled": true,
               "handlers": [
                  {
                     "id": "ranvier-telnet",
                     "file": "./network/RanvierTelnetEndpoint",
                     "name": "Ranvier Telnet Server",
                     "default": true
                  },
                  {
                     "id": "legacy-telnet",
                     "file": "./network/TelnetClientEndpoint",
                     "name": "Legacy Telnet Server"
                  }
               ]
            }
         }
      }
   },
   "mud": {
      "name": "Emerald MUD",
      "adminName": "Kristian Oye",
      "adminEmail": "kristianoye@gmail.com",
      "adminCharacter": "kriton",
      "features": {
         "autoWiz": false,
         "intermud3": true,
         "webEditor": true
      },
      "passwordPolicy": {
         "minLength": 3,
         "maxLength": 100,
         "requireUpper": true,
         "requireLower": true,
         "requireSymbol": true
      },
      "portBindings": [
         {
            "name": "Player telnet port 8000",
            "address": "0.0.0.0",
            "port": 8000,
            "type": "telnet",
            "wizardsOnly": false,
            "maxConnections": 100
         },
         {
            "name": "Player web port 8080",
            "address": "127.0.0.1",
            "port": 8080,
            "type": "http",
            "wizardsOnly": false,
            "maxConnections": 5
         },
         {
            "address": "0.0.0.0",
            "port": 8888,
            "type": "http",
            "wizardsOnly": "arch",
            "maxConnections": 10
         }
      ]
   }
}```