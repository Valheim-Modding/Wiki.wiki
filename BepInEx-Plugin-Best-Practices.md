# General Best Practices

### Logging

When logging with BepInEx plugins, especially with Valheim, you have many options for how you want to log. BepInEx offers a very robust Logging API. When using something like `Debug.Log()` or `ZLog.Log()`, your print statements are indistinguishable from actual game logs. Using the BepInEx Logging API will prefix your statements with the source (your mod's name) and prefixes the log level so you can specify which logs to show up through your BepInEx configuration.

The easiest way to create a logger is to set a `ManualLogSource` field on your main class that you can access from elsewhere in your mod.

```cs
using BepInEx;
using BepInEx.Logging;

namespace MyBepInExPlugin
{
    [BepInPlugin(pluginGUID, pluginName, pluginVersion)]
    public class Main : BaseUnityPlugin
    {
        const string pluginGUID = "com.example.GUID";
        const string pluginName = "MyPlugin";
        const string pluginVersion = "1.0.0";
        public static ManualLogSource logger;

        public void Awake()
        {
            logger = Logger;
        }
    }
}
```

This allows you to access `Main.logger` anywhere else in your code, and it will allow you to access methods like `LogInfo, LogDebug, LogWarning, LogError, etc.` For more information on the ManualLogSource API refer to the official BepInEx documentation [here](https://bepinex.github.io/bepinex_docs/v5.0/api/BepInEx.Logging.ManualLogSource.html).

For the official BepInEx logging API writeup, refer [here](https://bepinex.github.io/bepinex_docs/v5.0/articles/dev_guide/plugin_tutorial/4_logging).

For the official BepInEx logging API documentation, refer [here](https://bepinex.github.io/bepinex_docs/v5.0/articles/dev_guide/plugin_tutorial/4_logging).