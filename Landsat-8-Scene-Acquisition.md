### Introduction

In this section we will download Landsat 8 Scenes from the **USGS Earth Explorer Scenes Catalog**. Then, we will identify the components of a multi-spectral image provided by the catalog. In the next section, we will index those scenes into the datacube. 

### Download Landsat 8 Scenes

Landsat satellites collect pictures of earth called scenes. Colombia is covered by approximately 86 scenes of Landsat as depicted bellow. The yellow squares represent the scenes and red squares are called tiles.

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/colombia_scenes.png)

Each yellow square is labeled using the **path-row** notation. This notation allow user reference any Landsat scene specifying the PATH and ROW numbers. We can obtain scenes based on this notation using the [EarthExplorer](https://earthexplorer.usgs.gov/), this viewer require you to be registered. We will request scenes from 01/01/2016 to 12/31/2018 for the PATH=5 and ROW=57. This scene cover part of Vichada Department in Colombia. 

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/ee_1.png)


The next step is the selection of the Scene Collection (Dataset). We will use the Landsat Collection 1 - Level-2 (On-Demand). Each level of the Landsat collection perform different image corrections intended for different analysis. In particular, Level 2 performs Surface Reflectance Correction to mitigate atmospheric effects over images (scenes). Further information about Landsat Collection Levels can be found in [3].

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/ee_2.png)

After the Landsat Collection selection, we will get the scenes that match the criteria specified before. We have to select each scene we are interested in. A click on the **shopping cart icon** will select the scene to be downloaded.  The image icon will display a preview of the scene on the map. After selecting the images you need you must use the button **View Item Basket** to request the scenes. This request order will take several minutes since images are pre-processed (image correction) on-demand. 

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

Place the .tar.gz file into the directory you create for datacube projects, the **datacube** directory.

![alt text](https://raw.githubusercontent.com/DonAurelio/open-datacube-workshop/master/img/ee_10.png)

Use the following command to check if you can see the .tar.gz file into the **shared** directory within the container. Probably your .tar.gz file have a different name.

```sh 
ls -l shared/

LC080050572018122501T1-SC20190910190636.tar.gz
```

Create a directory to unzip the contents of the .tar.gz file

```sh 
mkdir -p shared/scene_content
```

Unzip the .tar.gz file into the **shared/scene_content** directory. Change **LC080050572018122501T1-SC20190910190636** by the name of your file.

```sh 
tar -xzf LC080050572018122501T1-SC20190910190636.tar.gz -C shared/scene_content
```
List the content of the **shared/scene_content** directory.

```sh 
ls -l $HOME/shared/scene_content/

total 1092500
-rw-r--r-- 1 datacube datacube     11360 Sep 11 00:06 LC08_L1TP_005057_20181225_20190129_01_T1.xml
-rw-r--r-- 1 datacube datacube    117248 Jan 29  2019 LC08_L1TP_005057_20181225_20190129_01_T1_ANG.txt
-rw-r--r-- 1 datacube datacube      8690 Sep 11 00:04 LC08_L1TP_005057_20181225_20190129_01_T1_MTL.txt
-rw-r--r-- 1 datacube datacube 117738265 Sep 11 00:06 LC08_L1TP_005057_20181225_20190129_01_T1_pixel_qa.tif
-rw-r--r-- 1 datacube datacube 117738243 Sep 11 00:06 LC08_L1TP_005057_20181225_20190129_01_T1_radsat_qa.tif
-rw-r--r-- 1 datacube datacube  58900436 Sep 11 00:06 LC08_L1TP_005057_20181225_20190129_01_T1_sr_aerosol.tif
-rw-r--r-- 1 datacube datacube 117738271 Sep 11 00:06 LC08_L1TP_005057_20181225_20190129_01_T1_sr_band1.tif
-rw-r--r-- 1 datacube datacube 117738271 Sep 11 00:06 LC08_L1TP_005057_20181225_20190129_01_T1_sr_band2.tif
-rw-r--r-- 1 datacube datacube 117738271 Sep 11 00:06 LC08_L1TP_005057_20181225_20190129_01_T1_sr_band3.tif
-rw-r--r-- 1 datacube datacube 117738271 Sep 11 00:06 LC08_L1TP_005057_20181225_20190129_01_T1_sr_band4.tif
-rw-r--r-- 1 datacube datacube 117738271 Sep 11 00:06 LC08_L1TP_005057_20181225_20190129_01_T1_sr_band5.tif
-rw-r--r-- 1 datacube datacube 117738271 Sep 11 00:06 LC08_L1TP_005057_20181225_20190129_01_T1_sr_band6.tif
-rw-r--r-- 1 datacube datacube 117738271 Sep 11 00:06 LC08_L1TP_005057_20181225_20190129_01_T1_sr_band7.tif
``` 
### Landsat 8 Collection 1 - Level 2 (On demand) .tar.gz file naming convention

As depicted in the last command, a single Landsat Scene is composed of several files. In particular the .tif files band1...7 are the bands of the multi-spectral scene (image) and pixel_qa, radsat_qa, aerosol are quality bands generated by a correction algorithm. the _sr__ used on each band stands for Surface Reflectance corrected images.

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

### Landsat Image Identifier

Scenes or images have unique identifiers that provide relevant information about the satellite from which they were taken and other relevant data about the scene, for example: **LC08_L1TP_005057_20181225_20190129_01_T1** is the scene identifier of the image we have downloaded, this name is present in all .tif files. Further information about this naming convention in [9].

### Landsat 8 Surface Reflectance Scenes

The **Landsat 8 OLI LASRC** scenes the we will use on this workshop are images belonging to the Collection 1 - Level 2 (On demand) of the USGS Earth Explorer Image Catalog. Level 2 images have atmospheric Surface Reflectance corrections (SR). These corrections mitigate the effect of gases and aerosols that are in the atmosphere and can affect the reflectance of the earth felt by the satellite (sensor). Atmospheric corrections are carried out by the LASRC algorithm (Landsat Surface Reflectance Code)

During the generation of the corrected reflectance surface scenes, the LASRC algorithm evaluates the quality of each pixel and this information is recorded in 3 additional bands (**aerosol**, **pixel_qa**, ** radsat_qa**) that are generated at the end of the reflectance correction.

### References

1. [The Worldwide Reference System](https://landsat.gsfc.nasa.gov/the-worldwide-reference-system/)
2. [Cuadrícula Landsat para Colombia](https://www.arcgis.com/home/webmap/viewer.html?webmap=6e2a67d6808c4752afc1a9080ae42390)
3. [Landsat Science Products - Collection Levels](https://www.usgs.gov/land-resources/nli/landsat/landsat-science-products)
4. [Landsat Surface Reflectance](https://www.usgs.gov/land-resources/nli/landsat/landsat-surface-reflectance?qt-science_support_page_related_con=0#qt-science_support_page_related_con)
5. [USGS EROS Archive - Landsat Archives - Landsat 8 OLI/TIRS Level-2 Data Products - Surface Reflectance](https://www.usgs.gov/centers/eros/science/usgs-eros-archive-landsat-archives-landsat-8-olitirs-level-2-data-products?qt-science_center_objects=0#qt-science_center_objects)
6. [Landsat File Naming Convention – Scene Identifiers](https://gisgeography.com/landsat-file-naming-convention/)
7. [Pre collection identifier](https://landsat.usgs.gov/sites/default/files/images/Scene_ProductID_compare-.jpg)
8. [Google Earth Engine, Landsat collection structure](https://developers.google.com/earth-engine/landsat)
9. [What is the naming convention for Landsat Collections Level-1 scenes?](https://www.usgs.gov/faqs/what-naming-convention-landsat-collections-level-1-scenes?qt-news_science_products=0#qt-news_science_products)
10. [Designación de Bandas para Satelites Landsat](https://www.usgs.gov/faqs/what-are-band-designations-landsat-satellites?qt-news_science_products=0#qt-news_science_products)
11. [Evaluación de la Calidad de los Pixeles en Landsat 8](https://www.usgs.gov/land-resources/nli/landsat/landsat-8-surface-reflectance-quality-assessment?qt-science_support_page_related_con=1#qt-science_support_page_related_con)
12. [Lansat Surface Reflectance Code (LASRC) Product Guide](https://prd-wret.s3-us-west-2.amazonaws.com/assets/palladium/production/atoms/files/LSDS-1368_L8_SurfaceReflectanceCode-LASRC_ProductGuide-v2.pdf)
