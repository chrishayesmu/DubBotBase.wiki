It is recommended that you look at or fork the example project at [DubBotBaseExample](https://github.com/chrishayesmu/DubBotBaseExample) while following this wiki.

## Step 1: NPM setup ##

In your `package.json` file, add dubbotbase to your dependencies section:

```json
{
    ...
    "dependencies": {
        ...
        "dubbotbase": "*"
    }
}
```

..and then run `npm install`. (But please, pick a real version and don't use <code>*</code>.)

## Step 2: Create your entry point file ##

The next step is to create a file that starts up the bot. This is extremely simple with DubBotBase. You can add the following code in a file located at <code>src/main.js</code>:

```javascript
var DubBotBase = require("dubbotbase");

DubBotBase.start(__dirname + "/..");
```

The above code will start the bot and tell it which directory should be considered the root directory for your bot. This impacts where it will look for other modules to automatically load for functionality, as well as where the bot will look for configuration files.

Running this code will fail right now; we need to add some configuration first.

## Step 3: Set up your configuration ##

The base functionality in DubBotBase is configuration-driven. Configuration is automatically read from the `config/` directory, which should be located in the root directory specified by your `main.js`. There are only three required configuration keys:

* `botEmail`: This is the email address your bot uses to log in to dubtrack.fm. Only email login is supported.
* `botPassword`: This is the password your bot uses to log in to dubtrack.fm.
* `roomName`: This is the name of the room you want your bot to connect to, though "room" is not entirely accurate. When you join a dubtrack.fm room, the URL looks like `https://dubtrack.fm/some-room-name`. It is the `some-room-name` which you should supply here. Room names can change, but this part of the URL never will.

Everything should be defined in your JSON configuration file, under the `DubBotBase` namespace:

```json
{
    "DubBotBase":
    {
        "botEmail" : "mybotemail@gmail.com",
        "botPassword" : "mypassword",
        "roomName" : "some-room-name"
    }
}
```

Note that these are not the only allowed configuration keys, they're just the only ones required by the framework. You can add any additional keys you want, and they'll be made available to your bot as part of the config object passed around. However, any config key starting with "pbb_" is reserved, and if you add keys which conflict with this, you may find your bot not working or behaving strangely in future versions. You can find an up-to-date [[list of configuration keys here|Config options]].

## Step 3: Optional: Add some functionality ##

(While this step is optional to just getting the bot running, you aren't going to see a whole lot going on without writing some code here. But you can skip this just to test your first-time setup.)

Functionality in PlugBotBase is automatically picked up based on files in the following directories:

* [[commands|Commands]]: Modules in here expose commands which plug.dj users in your room can take advantage of.
* [[event_listeners|Event listeners]]: Modules in here listen to events emitted by the plug.dj framework. In response they tend to update global state, or store info in a database, etc.

## Step 4: Write a simple starter file ##

The last thing to do is write a basic file to execute your bot from. Given the following sample directory structure:

    MyNodeProject/
        commands/
            Command1.js
        config/
            config.json
        event_listeners/
            EventListener1.js
            EventListener2.js
        src/
            main.js

You can write the following in `main.js`:

```JavaScript
var path = require("path");
var PlugBotBase = require("PlugBotBase");

PlugBotBase.start(path.resolve(__dirname, ".."));
```

Very simply, this tells PlugBotBase where the base directory for your bot is located. It is relative to this directory that PlugBotBase will begin looking for commands and event listeners.