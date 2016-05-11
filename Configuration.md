Configuration exists in one or more JSON files, which should be stored in the `config/` directory (or any subdirectory) relative to your bot's directory root. You can define configuration both for `DubBotBase`, which will modify the framework's behavior, and for your own specific bot functionality.

You can spread out the config over as many files as you want, but if you write the same fully-qualified config key from multiple places, the value may be non-deterministic. Partially-qualified keys (i.e. namespaces) can be spread across multiple files without concern.

For example, the following files are acceptable:

```json
{
    "DubBotBase": {
        "roomName": "myRoom"
    },
    "MyBotNamespace": {
        "MyCommand": {
            "key": "value"
        }
    }
}
```

```json
{
    "DubBotBase": {
        "botEmail": "address@example.com",
        "botPassword": "password"
    },
    "MyBotNamespace": {
        "MyCommand": {
            "key2": "value"
        }
    }
}
```