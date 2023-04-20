# Config
The dashboard is configured through config files. The config is written in [JSONC](https://www.npmjs.com/package/jsonc), a superset of JSON with additional features such as comments, extended with a custom syntax for importing other files. Other than the main config, which should import other configs, configs should be in the `config` folder to maintain modularity. Any changes to the config require the dashboard to be restarted since the React rerenderer will not detect them.



# Style
For style consistency, use tabs for indentation.



# Syntax
JSONC syntax is documented [elsewhere](https://www.npmjs.com/package/jsonc), and will not be covered here. However, the config files have some custom syntax features:


## Imports
Any value can be replaced by a string of the format `"$filename.jsonc"`, and that string will be replaced by the contents of the config file `config/filename.jsonc` when read by the dashboard. For example, if you have the following files:

```jsonc
// config.jsonc (root config, though you can import in any config file)
{
	"other": "$otherfile.jsonc"
}
```

```jsonc
// config/otherfile.jsonc (note that it must be in the config folder)
{
	"value": 1
}
```

Using `config.jsonc` as the root config file will result in the following compiled config:

```jsonc
{
	"other": {
		"value": 1
	}
}
```