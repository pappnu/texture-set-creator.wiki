This example shows how to use the Texture Set Creator to make red, green and blue variants for the Iron Helmet in Skyrim SE. It is assumed that the Iron Helmet models are already available as loose files.

[Nifskope](https://github.com/niftools/nifskope) can be used to inspect the models' texture paths:
![](https://user-images.githubusercontent.com/48054147/111678920-77360e00-8829-11eb-8a3f-e2b0c389cb29.png)
![](https://user-images.githubusercontent.com/48054147/111679037-916fec00-8829-11eb-9fca-5edc3b4da701.png)

Using the information above a config, that reaplces the diffuse textures with red, green and blue variants is formulated. The config is as follows:
```
[
    {
        "name": "IronHelmetExample",
        "searchTerm": "Iron",
        "variants": [
            {
                "name": "Red",
                "textures": [
                    {
                        "original": "textures/armor/iron/m/HelmetPlate.dds",
                        "new": "HelmetPlate_red.dds"
                    },
                    {
                        "original": "Plate01.dds",
                        "new": "HelmetPlate01_red.dds"
                    }
                ]
            },
            {
                "name": "Green",
                "textures": [
                    {
                        "original": "HelmetPlate.dds",
                        "new": "armor/iron/m/HelmetPlate_green.dds"
                    },
                    {
                        "original": "/m/HelmetPlate01.dds",
                        "new": "HelmetPlate01_green.dds"
                    }
                ]
            },
            {
                "name": "Blue",
                "textures": [
                    {
                        "original": "on/m/HelmetPlate.dds",
                        "new": "HelmetPlate_blue.dds"
                    },
                    {
                        "original": "lmetPlate01.dds",
                        "new": "HelmetPlate01_blue.dds"
                    }
                ]
            }
        ]
    }
]
```
All the textures are in the same directory, but a variety of ways is used to point at them for showcase purposes. New texture paths shouldn't start with the `texture` directory as texture sets look for textures from `data/textures/` by default. The config is saved to the `configs` directory of the module as `iron_helmet_config.json`.

Next step is to run Texture Set Creator within zEdit with the above config. A plugin that overrides the original Iron Helmet records is used. The following pictures showcase the process:

![](https://user-images.githubusercontent.com/48054147/111688926-106a2200-8834-11eb-9852-448ceb9330f3.png)

![](https://user-images.githubusercontent.com/48054147/111688240-d00aa400-8833-11eb-9efd-425301c6ba8e.png)

![](https://user-images.githubusercontent.com/48054147/111688421-db5dcf80-8833-11eb-9f7c-74607c6182cc.png)

![](https://user-images.githubusercontent.com/48054147/111688631-e87abe80-8833-11eb-8439-6270d5635f07.png)

Result ingame:
![](https://user-images.githubusercontent.com/48054147/113303675-ff2c1580-9309-11eb-8a8d-bb523bdff118.jpg)
