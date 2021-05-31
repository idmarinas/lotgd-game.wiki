# Migrate Module to Bundle System


Here are some tips to migrate your old modules to the new Bundle system.

>   At the moment not all modules can be migrated to a Bundle.

### Modules that **_CAN'T_** be migrated to a Bundle

-   Modules that do not make use of `module_addeventhook` i.e. the special events system of the game.
    - For example, special events in the forest, the village...
-   Modules that make use of the `prefs` or `prefs-*` (like `prefs-drinks`, `prefs-mounts`...) configuration for now there is no option to transfer this data.
-   Modules that use `runmodule.php?module=*` for now LoTGD Core not use Symfony Router and not have alternative.

### Modules which **_CAN_** be migrated to a Bundle

- Modules that do not fall under the previous section, there should be no problem to migrate them to a Bundle.

## Migration tips

- If the module uses `settings` for its configuration. You should use the configuration of a Symfony Bundle.


> Soon we will migrate a Module to a Bundle to have an example. 
