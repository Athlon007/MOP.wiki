**This documentation has been written for the MOP version 2.11.4.**

**Current API Version:** 2

# What are rule files?

Rule files allow MOP to know, what exceptions are needed for it to
work with other mods. Thanks to them, MOP doesn't have to be updated,
in order for it to support new mods.

A typical rule file consists of one or more flags that tell MOP what to do with objects. Below you can find all flags supported by MOP.

Rule files support has been introduced with MOP 2.5, and all of the provided flags are recognized by it.

If you want to learn more about what mods are compatible right now, visit [mod compatibility wiki](https://github.com/Athlon007/MOP/wiki/Mod-Compatibility).

# Custom Rule File

Custom rule files provide some extra customizability for the **advanced** users. In order to create one, open MSC Mod Loader console, and type:

`mop new`

This will create new Custom.txt file, and open it. Use flags below to add the rules. When you're done use:

`mop reload`

...to apply changes.

If you want to edit the custom rule file, use:

`mop open custom`

If you ever want to remove custom rule files, use:

`mop delete custom`

**WARNING:** Using custom rule files may cause bugs and issues. If you experience any bugs, please remove it first. **USE ONLY AT YOUR OWN RISK!**

# Mod Developers

If you are a modder and want to create rule file, you may do that by creating a rule file using this command:

`mop new YourModID`

**Note:** mods may NOT include rule files in it's download source. You can upload rule file [here](https://docs.google.com/forms/d/e/1FAIpQLSfnLAHwvjESqOYhcMCst5iRRy6SK-JFdtO128Kuxeb-KXHpQA/viewform?usp=sf_link), where the file will be verified and uploaded to server.

# Flags

## Ignoring

### ignore: [object_name]

Makes MOP ignore provided item by it's gameObject name, but allows to still toggle it's physics.

It can also be used to make MOP ignore the renderer objects that have renderers and are parented to Satsuma, or Satsuma's childs.

Example:

`ignore: SATSUMA(557kg,%20248)` 

or 

`ignore: mop(Clone)`

### ignore: [place] [object_name]

If two arguments are provided, MOP will look for a Place (Yard, Store, RepairShop, Inspection, Farm), or in the Vehicle (Satsuma, Hayosiko, etc.), find the object with provided name in it, and make it NOT toggle it.

Example:

`ignore: SATSUMA(557kg,%20248) Chassis`

`ignore: YARD bedroom`

### ignore_full: [object_name]

Will make MOP ignore object completely - including it's physics


## Toggling

### toggle: [object_name] [method (Optional)]

Makes MOP look for a object with provided name.

By default, if no method is provided, makes it toggle as a world object (it will make it toggle 200 units away from player).

#### Methods

- renderer - toggle only the object's renderer

- item - toggle it as an item

- vehicle - toggle it as a vehicle

- vehicle_physics - toggle it as a vehicle, but only toggle the physics

Examples:

`toggle: Shed`

`toggle: mop(Clone) item`

### sector: [position] [scale] [rotation] [whitelist (Optional)]

`sector: 100.55,1,20 10,10,10 0,0,0 First Second Third Fourth`

Lets you setup a custom sector - it acts like any other MOP sector. 

Each value in coordinate has to be separated with a comma (,). Separating them with space will make MOP jump into the next value! Coordinates also support floating point numbers using a dot (.).

**Whitelist** can be infinitely long, and each object in it has to be separated by a space. If the item you want MOP to whitelist has a space in it's name, put `%20` in it's name (ex. for item called `Some Item` use `Some%20Item`)

You can make your life easier, by enabling command `mop sector_debug true`, which will render the colliders of sector (works only only while in main menu).

## Special Flags

### satsuma_ignore_engine_renderer

Makes MOP ignore Satsuma's engine renderer.

### dont_destroy_empty_beer_bottles

Prevents MOP from destroying empty beer bottles.

## Custom.txt exclusive

Some flags are only custom rule file exclusive. These are:

### ignore_mod_vehicles

Forces MOP to ignore mod vehicles (this used to be an option found in Advanced section of the settings).

### toggle_all_vehicles_physics_only

Forces MOP to toggle only it's physics, instead of the game object itself (this used to be an option found in Advanced section of the settings).

### experimental_driveway_sector

Enables experimental sector at the driveway.

### experimental_satsuma_trunk

Enables experimental Satsuma trunk system, that disables items that are left in the car's trunk.

### experimental_optimization

Makes Satsuma despawn, if the it is being left in garage and the garage doors are closed.

### experimental_save_optimization

A very experimental feature, that's purpose is to optimize save and load of the game save. It tries to reduce the file size by removing useless entries (such as entries of items that have been destroyed).

**This feature may break your save! Use only at your own risk!**

## MOP Related

### min_ver: [version number]

`min_ver:2.8.3`

Tells MOP that this specific rule file requires MOP in the specific version, or newer.

**Always place it at the beginning of rule file!**

## Notes
* If the object has a space in its name, for instance "Some Object", you have to write the sapce in it's name using %20 (so using ASCII encoding). Example: `ignore: Some%20Object`

* Unity pathfinding (ex. "YARD/Building") **DOES NOT WORK!**. If you want to find something at yard for instance, use "YARD Building" - MOP will find the object automatically.

## Banned phrases

Some phrases are banned, in order to keep the MOP integrity safe, or MSCLoader itself. Banned phrases are:

`MOP, MSCLoader, MSCUnloader, Steam, PLAYER, cObject, FPSCamera`
