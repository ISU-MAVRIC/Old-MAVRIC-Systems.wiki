Our [power budget spreadsheet](https://github.com/m2i/MAVRIC-Electrical/raw/master/Electrical/PowerBudget.xlsx) is made of 3 tables:
 * [Component Data](#component-data)
 * [Items](#items)
 * [Analysis](#analysis)
 * [Results](#results)

And don't forget the handy [Procedures](#procedures) section at the bottom.

We define a Component to be a type of thing (like a Raspberry Pi) and an Item to be a thing (like the Master Control Board). The idea is that components may be used more than once, in the form of different items without having to re-define the common parameters.

# Component Data
The component data table defines several purchasing and electrical characteristics:
 * ID: The unique name of the component
 * Name: The official/long name of the component, intended for use in searching for sources for the component.
 * Manufacturer: I don't know if this column is needed, but it's there in case we want it.
 * Source: Usually a web link, this should be the place where it was/can be purchased.
 * Price: The cost of the component
 * Peak Consumption (W): The maximum power dissipation of *this* component.
 * Constant Consumption (W): The average power dissipation of *this* component.
 * Output (V): The output voltage of the component when used to supply other components (battery, regulator, ESC).
 * Output (A): The limit on how much output current can be supplied by this current. For a switch, this is the current rating.
 * Battery (mAh): How much energy the battery stores, for non-battery components leave blank.
 * Efficiency: How much power is lost in throughput. 1 means that the child consumption has no effect on the parent's consumption, 0.95 means that 5% of the children's consumption is added to the parent's.

To add a new component for use in the Rover, simply fill in it's data here, and it will be usable as a component. If a component is configurable/tunable, feel free to leave some fields blank and fill them in at the [Items](#items) table.

# Items
The Items table is the configuration table for all instances of components in the system. All items are listed, component types set, and supplies assigned. Any Component Data field can be overridden here. To un-override, copy from the first row of the table.

# Analysis
The analysis table is where you define the items. Each item has an ID, a Component, and a Supply. For batteries, do not specify a supply. The Component ID is which 'model' to pull data from in the Component Data table. For components with multiple, distinct outputs, make a component for each output, and optionally, a parent component to tie it all together; then set the children to supply from the parent, or from the actual supply component.
Once you enter the ItemID, ComponentID, and Supply Item, the table should populate with the analysis. This will give you the Input and Output Current, which is used in the results table.

While there is no direct way to define a voltage rail, if you define a source for that voltage and then use it as the source for everything on that power bus, the output of the supply has the bus information (Voltage, Current).

# Results
In the results table, the calculated output current is checked against the Component's rating to get the % Capacity. If the % capacity of any component is > 100, then the status changes to `HOLD`.
Because everything is structured references to tables, you can move the tables around freely, and even move the columns in them to different orders without breaking anything. A status of `MAYBE` means that the constant-current consumption is within range, but the peak is out of range. In some cases it is okay for a peak to exceed the constant limits, but these often have timing constraints, so that analysis is left out.

# Procedures
## Adding a component for later use
Just add the data to the Component Data table, make sure to fill out all the power/electrical fields, if it does not apply, leave blank.

## Adding an item to the design
 * Does the Component already exist? If not, add the component to the Component Data table.
 * Add the item to the Item table, identifying its component and supply. Any of the following fields can be changed, and the change will stick until the formula for the cell is pasted over it. An overridden value will not update when a new component is changed, so be sure to reset them after a component change.
 * Check the results table to see if any items are over their current limit and if the battery life is acceptable.