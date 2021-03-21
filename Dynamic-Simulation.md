Dynamic Simulation is a automatized toggling of entity simulation based on distance between the entity and closest wake-enabled entity

[https://community.bistudio.com/wiki/Arma_3:_Dynamic_Simulation](https://community.bistudio.com/wiki/Arma_3:_Dynamic_Simulation)

**CAUTION:** Entities with enabled dynamic simulation won't move or interact in any way unless there is a wake-enabled entity in their activation zone.

Players are wake-enabled entities by default.

## Module

Module has two types of use. It can be dropped on the ground or placed on an entity.

### When placed on ground

![](https://user-images.githubusercontent.com/3717860/111891023-6afbad80-89ef-11eb-8d9b-de877b9c32cd.png)

A dialog window will be opened. 

*   Player can choose the range of the module's effect
*   Toggle the effects of dynamic simulation
*   Filter entities based on their kind
    *   Units are entities inheriting from the "Man" config class
    *   Vehicles are entities inheriting from the "LandVehicles", "Ship" or "Air" config classes
    *   Objects are entities inheriting from the "Thing" config class
    *   All are all entities ingeriting from the config classes of previous choices
*   Toggle iterating through vehicles' crews and including them in the dynamic simulation.

### When placed on entity

_Module can be placed on any object_

*   Module will determine the type of supplied object
    *   _if vehicle or object:_
        *   Toggle dynamic simulation only for the vehicle/object (not it's crew)
    *   _if unit:_
        *   Toggle dynamic simulation for the entire group

## Context menu

![](https://user-images.githubusercontent.com/3717860/111891203-6637f900-89f1-11eb-8a34-2064c729821e.png)

### Toggle in range

Displayed always, uses the same logic as module when placed on ground.

### Toggle for selected

Displayed when any units/vehicles/objects or groups are selected or when hovering over an object.

![](https://user-images.githubusercontent.com/3717860/111891218-91bae380-89f1-11eb-8692-686516ae5365.png)

A dialog will be opened. A dialog will auto-check the "Toggle dynamic simulation?" option based on the current state of the selected entity

*   Toggle the effects of dynamic simulation
*   Toggle iterating through vehicles' crews and including them in the dynamic simulation.