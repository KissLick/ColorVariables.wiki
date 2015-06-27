1. Predefined variables (viz. [Predefined variables](#predefined_engine-variables))
2. `colorvariables/global.cfg`
  - Global config loaded by every plugin
  - Cannot contain redirects outside of `global.cfg` or predefined variables
3. `colorvariables/plugin.PLUGIN_NAME.cfg`
  - `CAddVariable` and `CSavePrefix` write to this config
  - Can be loaded by 3rd party plugins with `CLoadPluginConfig` or `CLoadPluginVariables`
4. Optional: `CAddVariable`, `CLoadPluginConfig` and `CLoadPluginVariables`

Newer variables declarations overwrites the older ones