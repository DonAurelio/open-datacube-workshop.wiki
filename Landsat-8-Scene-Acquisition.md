### Introduction

In this section we will download Landsat 8 Scenes from the **USGS Earth Explorer Scenes Catalog**. Then, we will identify the components of a multi-spectral image provided by the catalog. In the next section, we will index the image into the datacube. 

### Download Landsat 8 Scenes

Landsat satellites collect pictures of earth called scenes. Colombia is covered by approximately 86 scenes of Landsat as depicted bellow. The yellow squares represent the scenes and red squares are called tiles.

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/colombia_scenes.png)

Each yellow square is labeled using the **path-row** notation. This notation allow user reference any Landsat scene specifying the PATH and ROW numbers. We can obtain scenes based on this notation using the [EarthExplorer](https://earthexplorer.usgs.gov/), this viewer require you to be registered. We will request scenes from 01/01/2016 to 12/31/2018 for the PATH=5 and ROW=57. This scene cover part of Vichada Department in Colombia. 

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/ee_1.png)


The next step is the selection of the Scene Collection (Dataset). We will use the Landsat Collection 1 - Level-2 (On-Demand). Each level of the Landsat collection perform some image correction intended for different analysis. In particular, Level-2 performs Surface Reflectance Correction to mitigate atmospheric effects over images (scenes). Further information about Landsat Collection Levels can be found in [3].

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/ee_2.png)

After the Landsat Collection seleciton, we will get the scenes that match the criteria specified before. We have to select each scene we are interested in. A click on the **shopping cart icon** will select the scene to be downloaded.  The image icon will display a preview of the scene on the map. After selecting the images you need you must use the button **View Item Basket** to request the scenes. This request order will take several minutes since images are preprocessed (image correction) on-demand. 

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/ee_3.png)

You will receive and email on which the Earth Explorer platform will confirm the reception of your order, i.e., your request is in a queue waiting for being processed. A link may be available to track the status of your order.

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/ee_4.png)

Once the order starts being processed, another email will be sent. 

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/ee_5.png)

So you can check the status of your order using the link provided in the email.

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/ee_6.png)

Another email will be sent when the processing is completed and requested scenes are ready to be downloaded. Open the link.

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/ee_7.png)

Select the order

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/ee_8.png)

Download the scene

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/ee_9.png)

### Place the .tar.gz file into **shared** directory.

### Landsat 8 Surface Reflectance Scenes

The **Landsat 8 OLI LASRC** scenes the we will use on this workshop are images belonging to the Collection 1 - Level 2 (On demand) of the USGS Earth Explorer Image Catalog. Level 2 images have atmospheric Surface Reflectance corrections (SR). These corrections mitigate the effect of gases and aerosols that are in the atmosphere and can affect the reflectance of the earth felt by the satellite (sensor). Atmospheric corrections are carried out by the LASRC algorithm (Landsat Surface Reflectance Code)

During the generation of the corrected reflectance surface scenes, the LASRC algorithm evaluates the quality of each pixel and this information is recorded in 3 additional bands (**sr_aerosol**, **pixel_qa**, ** radsat_qa**) that are generated at the end of the reflectance corection.

## Scenes in General and Landsat Collection 1 Level-2 (On-Demand)

Scenes or images have unique identifiers that provide relevant information about the satellite from which they were taken and other relevant data about the scene, for example: **LC08_L1GT_029030_20151209_20160131_01_RT**, further information about this naming convention in [9].
As ordered scenes are atmospherically corrected, the resulting ones are compressed in tar.gz file with a different naming convention as depicted below.

For Example: LC080030572019050401T1-SC20190909195339

* L = Landsat
* C = Sensor (“C”=OLI/TIRS combined, “O”=OLI-only, “T”=TIRS-only, “E”=ETM+, “T”=“TM, “M”=MSS)
* 08 = Satellite (”07”=Landsat 7, “08”=Landsat 8)
* 003 = WRS path
* 057 = WRS row
* 20190504 = Acquisition date year, month, day (2019/05/04)
* 01 = Collection number (01, 02, …)
* T1 = Collection category (“RT”=Real-Time, “T1”=Tier 1, “T2”=Tier 2)

Probably this part is related with the day the scene was processed for atmospheric correction.

* SC = Unknown (information about this have to be verified on internet)
* 20190909195339 = Processing year, month, day, hour, min, sec (2019/09/09 - 19:53:39)

### What means index an image into the datacube?

Adding data (images) to the datacbe consists of telling the datacube where we have images in our file system. Then, it will be able to obtain information about the images including its location to create search indexes in the database and facilitate subsequent queries.

