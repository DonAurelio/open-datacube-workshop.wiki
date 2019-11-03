### Introduction

Adding scenes (images) into the datacube consists of telling it where we have images in our file system. On this section we will create a repository in the datacube to hold Landsat 8 scenes. This repository is called a **Product** in the Open Datacube Jargon. Finally, the scene we downloaded in the previous section will be indexed and ingested into the datacube.

### Product

The datacube needs to know about the properties of the scenes produced for every satellite we are interested in. As every satellite takes different **measurements** (a.k.a spectral **bands**), the datacube needs to care about organizing data of images from the same satellite together. For this reason, for every satellite a **Product** must be created in the datacube. To define a product we require Product Description File file.

* **Product Description File:** tells the datacube what a scene is (i.e., what information contains) and which bands (measurements) can be found for a given satellite scene (e.g., Landsat 8 Scene). This metadata will be used by the datacube to create a bunch of database tables to hold relevant information about the scene that facilitates subsequent scene queries.

#### Product Creation

The datacube require a folder on which it will place the scenes that it has indexed/ingested for each satellite (Product). For LS8_OLI_LASRC we will create that folder into the **/dc_storage** (datacube storage).

Create LS8_OLI_LASRC folder into **/dc_storage**

```sh 
cp -r open-datacube-workshop/products/LS8_OLI_LASRC/ /dc_storage/
```

Check the content of the **/dc_storage/LS8_OLI_LASRC** directory. If you noted, we provided a description description file (description_file.yml), a metadata generation script (mgen_script.py) and ingestion description file (ingest_file.yml). The metadata generation script and ingestion description files will be required on further steps.

```sh 
ls /dc_storage/LS8_OLI_LASRC

description_file.yml  ingest_file.yml  mgen_script.py
```

Check the products created in the datacube. If you don't have created one before this command will not display information.

```sh
datacube product list
```

Use the product definition file to create a LS8_OLI_LASRC Product 

```sh 
datacube product add /dc_storage/LS8_OLI_LASRC/description_file.yml

Added "ls8_collections_sr_scene"
```

List the Products created on the datacube

```sh 
datacube product list

creation_time: null
description: Landsat 8 USGS Collection 1 Higher Level SR scene proessed using LaSRC.
    30m UTM based projection.
format: GeoTiff
id: 1
instrument: OLI_TIRS
label: null
lat: null
lon: null
name: ls8_collections_sr_scene
platform: LANDSAT_8
product_type: LaSRC
time: null
```

### Scenes Indexing and Ingestion 

Scenes are indexed into the datacube database to be able to access such data through the datacube Python API. An optional step performed by the datacube is the ingestion. This step divide the scene in pieces. This pieces are stored in **/dc_stoarge** and improve the performance on queries made to the datacube, more details in [2]. For this step we require a **metadata generation script** (mgen_script.py) and **ingestion configuration file** (ingest_file.yml). Note that this files are configured for Landsat 8 Scenes, other satellites will require different settings.

* **Ingestion Configuration File:** "An ingestion config is a document which defines the way data should be prepared for high performance access. This can include slicing the data into regular chunks, re-projecting into to the desired projection and compressing the data." 

* **Metadata Generation Script (.py):** This script is used to generate a metadata file for a given scene (e.i., the scene bands). This metadata is used by the datacube to create indexes that easy scene data retrieval. 

#### Metadata Generation, Indexing and Ingestion of Landsat 8 Scenes

Create a folder for the landsat 8 scenes we are intended to index (and ingest) in */source_storage*

```sh 
mkdir /source_storage/LS8_OLI_LASRC
```

Copy the .tar.gz file you copied in **/shared** in **/source_storage**. Change LC080050572018122501T1-SC20190910190636 for the name of your .tar.gz file.

```sh 
cp ~/shared/LC080050572018122501T1-SC20190910190636.tar.gz /source_storage/LS8_OLI_LASRC
```

Install shapely, this Python module is needed by the ingestion script. 

```sh
pip3 install shapely
```

Use the ingestion script (IngestBatch.sh) to load the Landsat 8 Scene into the datacube. If the password of the **datacube** user is requested use **datacube** as password. The *IngestBatch.sh* script was developed to facilitate the process of metadata generation and ingestion into the datacube.

```sh 
./open-datacube-workshop/scripts/IngestBatch.sh /source_storage/LS8_OLI_LASRC/ /dc_storage/LS8_OLI_LASRC/ingest_file.yml /dc_storage/LS8_OLI_LASRC/mgen_script.py
```

Check all tasks run successfully

```sh 
8 successful, 0 failed
```

### Inspect Datacube Data

Sometimes you need to know about the data you have available throught the datacube. So you can perform the following command an get some information about it.

```sh 
datacube dataset search

id: ef0c0117-b67c-46b3-81c5-e791b586ab34
product: LS8_OLI_LASRC
status: active
locations:
- file:///dc_storage/LS8_OLI_LASRC/LS8_OLI_LASRC_4326_-75_3_20181225145405000000.nc
fields:
    creation_time: 2019-11-03 05:56:52.598146
    format: NetCDF
    instrument: OLI_TIRS
    label: null
    lat: {begin: 3.45057322591773, end: 3.798228}
    lon: {begin: -70.82510715597469, end: -69.92870500000001}
    platform: LANDSAT_8
    product_type: LaSRC
    time: {begin: '2018-12-25T14:54:05', end: '2018-12-25T14:54:05'}
---
```

The displayed information will give us some advice about how to query the datacube using the Python API. At the moment we are interested in the following information:

```sh
lat: {begin: 3.45057322591773, end: 3.798228}
lon: {begin: -70.82510715597469, end: -69.92870500000001}
...
time: {begin: '2018-12-25T14:54:05', end: '2018-12-25T14:54:05'}
```

### References

1. [Product](https://datacube-core.readthedocs.io/en/latest/architecture/data_model.html#product)
2. [Indexing Data](https://datacube-core.readthedocs.io/en/latest/ops/indexing.html#indexing-data)