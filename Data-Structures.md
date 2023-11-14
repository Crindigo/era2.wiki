# Citizen

Citizens are still kind of up for debate in my mind, clashes with the whole Factorio/Gregtech inspiration. Maybe we still have them but just as a number. The number of citizens affects research/knowledge, productivity, maybe have minimum citizen requirements for things. Could experiment with morale/health so building entertainment venues and hospitals add a multiplier.

```json
{
  "name": "John Doe",
  "livingQuarters": "house-uuid",
  "experience": {
    "woodcutting": 0.0,
    "mining": 0.0,
    "science": 0.0,
  },
}
```

# Universe

Large 3D coordinate system. Contains clusters of planets that just float around and do not follow laws of physics because that will take forever to implement. Standard rockets can travel between planets a short distance apart, FTL required for other clusters.

```json
{
  "planets": [
    Planet
  ],
}
```

# Planet

A planet has its own 2D coordinate system. Possibly implement some noise functions for determining water levels, biomes, mineral deposits. Planets can be gas giants, in which case you can only have space stations. Planet size and gravity are out of scope.

```json
{
  "id": "abcd1234",
  "name": "Earth",
  "seed": 123456,
  "type": "terrestrial or gaseous",
  "atmosphereFluid": "earth_air", // what air collectors generate
  "mineralDeposits": {
    "sedimentary": 50,
    "magmatic": 35,
    "hydrothermal": 40,
  },
}```

# City

# Building

# Vehicle (Train)