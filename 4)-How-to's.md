## Use a feature flag

Sometimes, we want to implement / merge a feature without having it visible on production yet. Here's how to do it

- Declare a flag in https://github.com/Qwant/erdapfel/blob/master/config/default_config.yml

```
flagName:
  enabled: false
```

- In the code source, surround the feature with flag tests:

```
const config = useConfig();
if (config.flagName.enabled) { ... }
```

- To enable the flag locally, set it to true in youe .env file:

```
TILEVIEW_flagName_enabled=true
```

- To enable the flag on dev / plive / prod environments, set the env var to true in the yml files of the [Erdapfel CI project](https://git.qwant.ninja/product/maps/erdapfel)

- When the features becomes permanent, the flag can be cleaned up by removing the corresponding tests, the default config, and the env vars.



## Change the data displayed by the suggest

The suggest's data is fetched and ordered in suggest.js and suggest_sources.js
