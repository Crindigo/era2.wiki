Potentially allow for several locations, each with a 50x50 or some other number grid for building. Constructions can take up varying amounts of space. Each location has its own infinite inventory, with methods of transferring items between them.

Starting out, each location has a limited number of grids unlocked for building. Unlocking each square requires different resources depending on the location type. On Earth, this could be manpower/stamina/food. In space this could be titanium/glass/oxygen. Unlocking a square requires at least one unlocked square as a border.

Thinking about removing the map and going to a flat number instead. Less hassle, less chance of frame lag, easier to port to mobile at some point.

## Exploration

(rough idea) Send citizens on expeditions, returns locations with random properties set like distance, resource bonuses, ocean access, usable land size. Track this on a large grid that is not shown to the user, so distances can be calculated among all cities.
 
## Structure Examples

**Town Center:** Size = 4x4. Basic crafting done here. Supports population of 4.

**Hut:** Size = 1x1. Supports population of 1.

**Small Farm:** Size = 1x1. Holds 4 crops.

**Medium Farm:** Size = 2x2. Holds 20 crops.

**Large Farm:** Size = 3x3. Holds 50 crops. More upgrade opportunities like irrigation system, auto fertilizing, auto harvesting.

## Resource Transfer

Solid items can transfer with vehicles like wagons, trains, trucks, aircraft, and ships (if city has ocean access).

Fluids can transfer with vehicles like the above, but also with pipelines.

Vehicles require a depot constructed in both the sending and receiving city, along with constructing the vehicle itself. Depots can support a certain number of vehicles, and each vehicle requires a citizen to operate. Trading Post = Wagons, Train Station, Distribution Center = Trucks, Airport, Port.

Sending out a vehicles requires a citizen, and some amount of fuel depending on distance. This could be horse feed, gasoline, jet fuel, coal, etc. Vehicles have different capacity and travel speed.

## Power Transfer

Certain types of energy such as heat and kinetic cannot be transferred across cities. It will need to be converted into electrical power and shared via substations (which are upgradeable). Electrical power generation could use a coal-fired boiler to turn water into steam, a turbine to turn steam into kinetic power, a generator to turn kinetic into electrical power, and a condenser to turn steam back into water.