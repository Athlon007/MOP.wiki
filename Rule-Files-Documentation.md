# What are rule files?

Rule files allow MOP to know, what exceptions are needed for it to
work with other mods. Thanks to them, MOP doesn't have to be updated,
in order for it to support new mods.

A typical rule file consists of one or more flags that tell MOP what to do with objects. Below you can find all flags supported by MOP.

Rule files support has been introduced with MOP 2.5, and all of the provided flags are recognized by it.

If you want to learn more about what mods are compatible right now, visit [mod compatibility wiki](https://github.com/Athlon007/MOP/wiki/Mod-Compatibility).

## Ignoring

### ignore: <object_name>

Makes MOP ignore provided item by it's gameObject name, but allows to still toggle it's physics

Example:

`ignore: SATSUMA` 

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

## Special Flags

### satsuma_ignore_engine_renderer

Makes MOP ignore Satsuma's engine renderer.

### dont_destroy_empty_beer_bottles

Prevents MOP from destroying empty beer bottles.

## Notes
* If the object has a space in its name, for instance "Some Object", you have to write the sapce in it's name using %20 (so using ASCII encoding). Example:

`ignore: Some%20Object`
