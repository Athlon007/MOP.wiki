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

`mop open-custom`

If you ever want to remove custom rule files, use:

`mop delete-custom`

**WARNING:** Using custom rule files may cause bugs and issues. If you experience any bugs, please remove it first. **USE ONLY AT YOUR OWN RISK!**

# Mod Developers

If you are a modder and want to create rule file, you may do that by creating a text file in MSC Mods folder -> Config -> Mod Settings -> MOP. Here create a text file called:

`YourModID.mopconfig`

**Note:** mods may NOT include rule files in it's download source. You can upload rule file [here](https://docs.google.com/forms/d/e/1FAIpQLSfnLAHwvjESqOYhcMCst5iRRy6SK-JFdtO128Kuxeb-KXHpQA/viewform?usp=sf_link), where the file will be verified and uploaded to server.

# Flags

## Ignoring

### ignore: <object_name>

Makes MOP ignore provided item by it's gameObject name, but allows to still toggle it's physics

Example:

`ignore: SATSUMA(557kg,%20248)` 

or 

`ignore: mop(Clone)`

### ignore_full: <object_name>

Will make MOP ignore object completely - including it's physics

### ignore_at_place: <place_name> <object_name>

Ignores object at given place (as gameObject name (YARD/STORE/REPAIRSHOP/INSPECTION/Farm)).

### prevent_toggle_on_object: <vehicle_name> <object_name>

**VEHICLES ONLY!** Prevents child of a vehicle object from being toggled.

## Toggling

### toggle: <object_name>

Makes MOP toggle entire gameObject by name.

### toggle_renderer: <object_name>

Makes MOP toggle only object's renderer.

### toggle_item: <object_name>

Makes MOP toggle object as an item.

### toggle_vehicle: <object_name>

Makes MOP toggle object as a vehicle.

### toggle_vehicle_physics_only: <object_name>

Makes MOP toggle object as a vehicle, but only toggles the car physics.

### sector: < position > < scale > < rotation > < whitelist >

`sector: 100.55,1,20 10,10,10 0,0,0 First Second Third Fourth`

_Added in MOP 2.8.3._

Letss you setup a custom sector - it acts like any other MOP sector. 

Each value in coordinate have to be separated with a comma (,). Separating them with space will make MOP jump into the next value! Coordinates also support floating point numbers using a dot (.).

<whitelist> can be infinitely long, and each object in it has to be separated by spacebar.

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

_Added in MOP 2.8.3._

Makes Satsuma despawn, if the it is being left in garage and the garage doors are closed.

## MOP Related

### min_ver: < version number >

_Added in MOP 2.8.3_

`min_ver:2.8.3`

Tells MOP that this specific ruel file requires MOP in the specific version, or newer.

## Notes
* If the object has a space in its name, for instance "Some Object", you have to write the sapce in it's name using %20 (so using ASCII encoding). Example:

`ignore: Some%20Object`

## Banned phrases

Some phrases are banned, in order to keep the MOP from not breaking, or MSCLoader itself. These words are:

`MOP, MSCLoader, MSCUnloader, Steam, PLAYER, cObject, FPSCamera`
