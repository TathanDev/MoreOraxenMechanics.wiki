# Plugins Mechanics

Theses Mechanics are Mechanics that need plugin to work.

## Open Menu Mechanic

This mechanic open a menu from the DeluxeMenu or zMenu plugin to the player.

### Fields

- menu : the name of the menu
- plugin : the plugin you want to use

#### Plugins

For the moment, to menu plugins are supported
- DeluxeMenus (DELUXEMENUS)
- zMenu (ZMENU)

### Example
```yml
  Mechanics:
    menu_provider:
      menu: basic_inventory
      plugin: ZMENU
```
