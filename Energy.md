# Kinetics

Multiple kinetic sources like water wheels, steam turbines. Sources have speed and torque.

Sources can be combined or split with gearboxes to reduce or increase sources. Combining requires selecting 2 or more sources with the same speed, and it consumes them to create one source with the sum of the component torques. Splitting turns one source into 2 or more, with speed and torque depending on the ratio, but total energy adding up to the same.

Gearbox material dictates maximum speed and torque.

# Generators

Generators consume torque to create AC power (or just use DC idk). The amount of torque consumed increases dependent on the load. If torque load on the system becomes too great, speed goes down. Generators are strict about speed so if it drops below 1770 rpm the power disconnects and needs to be manually reconnected.