## ScriptManager
The ScriptManager allows the importation and deletion of scripts without having to manually place the files in LiquidBounce's script folder. Both seperate JavaScript files and zipped script packages are supported.

![scriptmanager](https://img.liquidbounce.net/uxc/2018-10-19_01-05-29_java.jpg)

## Getting started with developing

### General information about the script
The main file of your project has to contain the following basic information. It will be visible in the ScriptManager.
```
var scriptName = "Demo Script"; // The name of your script
var scriptVersion = 1.0; // The version of your script 
var scriptAuthor = "CCBlueX"; // The author of your script (eg. your username)
```

### Creating a new module
Every module is scoped in a function which has the same name as the module you are going to create. It will be acting like a class and the name should therefore start with a capital letter. 
```
function ExampleModule() {

}
```

Information about the module should be defined at the beginning of the function. Each module has a name, a category and a description. The category specifies to which ClickGUI/TabGUI category the module should be added. The following categories are available: `Combat, Player, Movement, Render, World, Misc, Exploit, Fun`.

This is what your module structure should look like:
```
function ExampleModule() {

    this.getName = function() {
        return "TestModule";
    };

    this.getDescription = function() {
        return "This module has been created using LiquidBounce's scripting API.";
    };

    this.getCategory = function() {
        return "Misc";
    };
}
```

LiquidBounce supports several events. Code inside an event will be executed if its condition is met. The following events are available:
* onEnable: Is only called once directly after the module has been enabled.
* onDisable: Is called when the user disables the module.
* onUpdate: Is called once every tick (~20 times per second) if the module is enabled. Code inside the onUpdate event is being executecd practically constantly.
* onMotion: Is called everytime the user receives motion (eg. when he is jumping).
* onRender2D: Is called when 2D content is being drawn on the screen.
* onRender3D: Is called when 3D content is being drawn on the screen.

An event looks like this:
```
this.eventName = function() {
    // Your code here
};
```

The code below will let the player swing the currently held item constantly when enabled:
```
function ExampleModule() {

    this.getName = function() {
        return "TestModule";
    };

    this.getDescription = function() {
        return "This module has been created using LiquidBounce's scripting API.";
    };

    this.getCategory = function() {
        return "Misc";
    };

    this.onUpdate = function() {
        mc.thePlayer.swingItem();
    }
}
```

After the module has been created it has to be instantiated. The following code creates a new instance of ExampleModule and stores it in a variable:
```
var exampleModule = new ExampleModule();
```

Additionally every module needs a ClientInstance before it can be registered. The ClientInstance is used internally by LiquidBounce to refer to a module. It has to be declared just below the module instance. This is done to make it globally scoped and thereby accessible from every function inside the script. 
```
var exampleModuleClient;
```

Just like modules, the entire script has events as well. The following events are available:
```
* onLoad: Is called once the script has been loaded by the client.
* onEnable: Is called once the script has been enabled by the client.
* onDisabled: Is called once the script is being disabled by the client (eg. when the user reloads the client)
```

To register a new module the following lines of code have to be added to the bottom of the script.

onLoad() is only used to register new Creative Inventory Tabs. 
```
function onLoad() {
    // Currently this event has to be in every script even if it is not directly needed.
};
```

Modules have to be registered inside the onEnable event and the response of the ModuleManager from the client has to be saved in the module's ClientInstance variable.
```
function onEnable() {
    exampleModuleClient = moduleManager.registerModule(exampleModule);
};
```

It is important that each module which has been registered can also be unregistered by the client. Make sure to pass the module's ClientInstance as the parameter instead of its ScriptInstance.
```
function onDisable() {
    moduleManager.unregisterModule(exampleModuleClient);
};
```

That is it! The entire code of the script created on this page looks like this:
```
var scriptName = "Demo Script"; // The name of your script
var scriptVersion = 1.0; // The version of your script 
var scriptAuthor = "CCBlueX"; // The author of your script (eg. your username)

var exampleModule = new ExampleModule();
var exampleModuleClient;

function ExampleModule() {
    this.getName = function() {
        return "TestModule";
    };

    this.getDescription = function() {
        return "This module has been created using LiquidBounce's scripting API.";
    };

    this.getCategory = function() {
        return "Exploit";
    };

    this.onEnable = function() {
        chat.print("§c§lHey! I am now enabled.");
    };

    this.onDisable = function() {
        chat.print("§c§lBye! I am now disabled.");
    };

    this.onUpdate = function() {
        mc.thePlayer.swingItem();
    }
}

function onLoad() {
    // Currently this event has to be in every script even if it is not directly needed.
};

function onEnable() {
    exampleModuleClient = moduleManager.registerModule(exampleModule);
};

function onDisable() {
    moduleManager.unregisterModule(exampleModuleClient);
};
```

A more detailed example script can be found [here](https://github.com/CCBlueX/LiquidBounce-ScriptAPI/tree/master/examples/demo).