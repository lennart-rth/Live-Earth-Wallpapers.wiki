# The `config.yml` file
* You can customize your wallpaper composition to your needs and taste by writing your own `config.yml` file.
* Pass your own script to the program by adding the -c flag to the program call.
## Example config file:

```
settings:
  width: 1920
  height: 1080
  bg-color: "#000000"

planets:
  meteosat-11:
    x: 960
    y: 540
    size: 1060
    color: natural_color
```
**The Tab width must be 2 spaces!**

### Settings block
* The `settings` Block specifies the global settings for your wallpaper.\
+ `bg-color` is a hex string and needs to be in quotation marks.

### Planets block
* All displayed images are listed here.
* Each satellite image consist of its own block. The name of the block specifies the satellite source.  
* To see a list of all available satellites and their exact names, go to [Supported Satellites](#Supported-Satellites)
* Each satellite has its individual set of parameters.
* **Coordinate System (0,0) is in the Top Left Corner and positive values go Down/Right!**
* **Pixel Coordinates for planet positioning is always refers to the center of the planet!**

#### Meteosat, Goes, Himawari
| name  | description                                                                 |
|-------|-----------------------------------------------------------------------------|
| x     | The Image`s position along the x axis.                                      |
| y     | The Image`s position along the y axis.                                      |
| size  | The size in pixel of one image side (Images are quadratic)                  |
| color | The Color composite Product. Choose between "natural_color" and "geocolor". |

#### SDO
| name      | description                                                                           |
|-----------|---------------------------------------------------------------------------------------|
| x         | The Image`s position along the x axis.                                                |
| y         | The Image`s position along the y axis.                                                |
| size      | The size in pixel of one image side (Images are quadratic)                            |
| bandwidth | The bandwidth Channel. Choose between "0171", "0171pfss", "0304", "0304pfss", "HMIIC. |

#### Sentinel

| name      | description                                                 |
|-----------|-------------------------------------------------------------|
| x         | The Image`s position along the x axis.                      |
| y         | The Image`s position along the y axis.                      |
| width     | Th width of the image in pixel.                             |
| height    | The height of the Image in pixel.                           |
| scale     | The of the image in Km.                                     |
| latitude  | The latitude of the position the image is centered around.  |
| longitude | The longitude of the position the image is centered around. |

## A few Example Files and its images


# Supported Satellites.

## Geostationary Satellites

| Satellite   | natural_color                                                                                                                       | geocolor                                                                                                                       |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| goes-16     | ![goes-16_natural_color](https://user-images.githubusercontent.com/80266866/201499036-c376bc4b-0e0f-4fdf-a4a5-cbb4297eff5c.png)     | ![goes-16_geocolor](https://user-images.githubusercontent.com/80266866/201499026-86434e88-5ecb-42c2-a0b1-9fd117c36666.png)     |
| goes17      | ![goes-17_natural_color](https://user-images.githubusercontent.com/80266866/201499052-7296b29a-5f8c-423b-a334-fe249e18bce7.png)     | ![goes-17_geocolor](https://user-images.githubusercontent.com/80266866/201499047-f58118a8-9dc6-4674-9778-7b8ceb244cef.png)     |
| goes-18     | ![goes-18_natural_color](https://user-images.githubusercontent.com/80266866/201499074-e2236cee-2cac-47f2-8f40-633eb968aa40.png)     | ![goes-18_geocolor](https://user-images.githubusercontent.com/80266866/201499070-bc0ab015-5723-4ce5-899a-823f0830d659.png)     |
| meteosat-9  | ![meteosat-9_natural_color](https://user-images.githubusercontent.com/80266866/201499103-6c5938ea-5cc7-4e94-901e-25a0a449b4da.png)  | ![meteosat-9_geocolor](https://user-images.githubusercontent.com/80266866/201499085-346c6f9e-f59e-4dce-a900-0de791213222.png)  |
| meteosat-11 | ![meteosat-11_natural_color](https://user-images.githubusercontent.com/80266866/201499123-a81c65df-ca62-40b1-abaf-b5c20813af42.png) | ![meteosat-11_geocolor](https://user-images.githubusercontent.com/80266866/201499111-a33502be-fb60-4f8f-9f97-6bce51604a0e.png) |
| himawari    | ![himawari-8_natural_color](https://user-images.githubusercontent.com/80266866/201499137-aab68c04-ce13-45ad-92c3-32ed7c2fa7e4.png)  | ![himawari-8_geocolor](https://user-images.githubusercontent.com/80266866/201499132-571bcab2-a43f-4c99-a5ed-52a8676b760f.png)  |

## Nasa Solar Dynamics Obervatory (SDO)

| Satellite | normal                                                                                                               | pfss                                                                                                                    |
|-----------|----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| 0304      | ![1024_0304](https://user-images.githubusercontent.com/80266866/201499212-9b2913c7-d838-4dcb-b703-d5c1e139c786.jpg)  | ![1024_0304pfss](https://user-images.githubusercontent.com/80266866/201499214-8c47b70b-ce84-4a9d-81c3-cf823a7610ed.jpg) |
| 0171      | ![1024_0171](https://user-images.githubusercontent.com/80266866/201499208-084fc740-089d-4086-8329-20362e30cdc6.jpg)  | ![1024_0171pfss](https://user-images.githubusercontent.com/80266866/201499209-a1094069-a64f-4781-b5fa-e71bba0b0f6f.jpg) |
| HMIIC     | ![1024_HMIIC](https://user-images.githubusercontent.com/80266866/201499215-f032544b-f853-41e8-8fe5-31c652cd03c1.jpg) |                                                                                                                         |

## Sentinel
![arctic](https://user-images.githubusercontent.com/80266866/201498892-283b12ef-b448-437f-980d-e618c0e0616a.png)
![caribic](https://user-images.githubusercontent.com/80266866/201498896-5d700ee0-d09c-4b0b-b0ed-52fcd22ad8c4.png)
![desert](https://user-images.githubusercontent.com/80266866/201498897-d62af3f4-318f-4c11-80fc-9d91da47911b.png)






