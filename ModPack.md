### How to create a custom soap
#### > Step 1

Create a texture pack in which it must contain all this content to give texture to your soap.
`(custom texture pack)/assets/bodyhygiene/blockstates/(soap.json)`.

In `your_soap.json` replace name (soap) with your soap.
```
{
  "variants": {
    "facing=north,change=0": {"model": "bodyhygiene:block/soap"},
    "facing=east,change=0": {"model": "bodyhygiene:block/soap", "y": 90},
    "facing=south,change=0": {"model": "bodyhygiene:block/soap", "y": 180},
    "facing=west,change=0": {"model": "bodyhygiene:block/soap", "y": 270},

    "facing=north,change=1": {"model": "bodyhygiene:block/soap_1"},
    "facing=east,change=1": {"model": "bodyhygiene:block/soap_1", "y": 90},
    "facing=south,change=1": {"model": "bodyhygiene:block/soap_1", "y": 180},
    "facing=west,change=1": {"model": "bodyhygiene:block/soap_1", "y": 270},

    "facing=north,change=2": {"model": "bodyhygiene:block/soap_2"},
    "facing=east,change=2": {"model": "bodyhygiene:block/soap_2", "y": 90},
    "facing=south,change=2": {"model": "bodyhygiene:block/soap_2", "y": 180},
    "facing=west,change=2": {"model": "bodyhygiene:block/soap_2", "y": 270}
  }
}
```
Create in `(custom texture pack)/assets/bodyhygiene/models/block` 3 models of your soap according to the name of the blockstates soap.json, soap_1.json, soap_2.json.

`soap.json, soap_1.json, soap_2.json`.
```
{
  "parent": "bodyhygiene:block/soap/model/(soap, soap_1, soap_2)",
  "textures": {
    "0": "bodyhygiene:block/soap",
    "particle": "bodyhygiene:block/soap"
  }
}
```
Create in `(custom texture pack)/assets/bodyhygiene/models/item` 1 model template with the name of your custom soap also replacing the name (soap).

`soap.json`
```
{
  "overrides": [
    {
      "predicate": {
        "bodyhygiene:soap": 0
      },
      "model": "bodyhygiene:block/soap_1"
    },
    {
      "predicate": {
        "bodyhygiene:soap": 1
      },
      "model": "bodyhygiene:block/soap_1"
    },
    {
      "predicate": {
        "bodyhygiene:soap": 2
      },
      "model": "bodyhygiene:block/soap_2"
    }
  ]
}
```
***

#### > Step 2
In `.minecraft/config/bodyhygiene/common.toml` you can disable the reset of the default soaps if it interferes with your soaps.

Create in `.minecraft/config/bodyhygiene/soap/soap.json` your soap, the name you give to your JSON defines the ID of the item.

`soap.json`
```
{
  "color": "466AEB", // Here you can define the color you want for the soap.
  "resistance": "0.1" // Here you can set the block's hardness value.
}
```
***

#### > Tip
It is possible to create a custom model if you wish.


