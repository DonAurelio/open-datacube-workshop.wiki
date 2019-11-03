### Introduction

Adding data (images) to the datacube consists of telling the datacube where we have images in our file system. Then, it will be able to obtain information about the images including its location to create search indexes in the database and facilitate subsequent queries. On this section we will create a repository in the datacube to hold Landsat 8 scenes. This repository is called a **Product** in the Open Datacube Jargon. Finally, the scene we downloaded in the previous section will be indexed and ingested into the datacube.

### Product

The datacube needs to know about the properties of the scenes produced for every satellite we are interested in. As every satellite takes different **measurements** (a.k.a spectral **bands**), the datacube needs to care about organizing data of images from the same satellite together. For this reason, for every satellite a **Product** must be created in the datacube. To define a product we require 3 files: description, ingestion, and metadata generation files.

* **Product Description File:** This file tells the datacube what is a Landsat 8 Scene (i.e., what information contains) and which bands (measurements) can be found for a given satellite scene (e.g., Landsat 8 Scene). This metadata will be used by the datacube to create a bunch of database tables to hold relevant information about the scene that facilitates subsequent scene queries.

* **Ingestion Configuration File:** "An ingestion config is a document which defines the way data should be prepared for high performance access. This can include slicing the data into regular chunks, re-projecting into to the desired projection and compressing the data." 

* **Metadata Generation Script (.py):** This script is used to generate a metadata file for a given scene (e.i., the scene bands). This metadata is used by the datacube to create indexes that easy scene data retrieval. 

### Product Creation

The datacube require a folder on which it will place the scenes that it has indexed/ingested for each satellite (Product). For LS8_OLI_LASRC we will create that folder into the **/dc_storage** (datacube storage). In this directory we will also place the metadata generation script, description and ingestion files.

Create LS8_OLI_LASRC folder into **/dc_storage**

```sh 
cp -r open-datacube-workshop/products/LS8_OLI_LASRC/ /dc_storage/
```

Check the content of the **/dc_storage/LS8_OLI_LASRC** directory. If you noted, we provided the metadata generation script, description and ingestion files on the LS8_OLI_LASRC folder.

```sh 
ls /dc_storage/LS8_OLI_LASRC

description_file.yml  ingest_file.yml  mgen_script.py
```

Check the products created in the datacube, if you don't have created one before this command will not display information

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

### Data Indexing and Ingestion

Scenes are indexed into the datacube database to be able to access such data through the datacube Python API. An optional step performed by the datacube is the ingestion. This step divide the scene in pieces. This pieces are stored in dc_stoarge and improve the performance on queries made to the datacube, more details in [2]. 

Create a folder for the landsat 8 scenes we are intended to index (and ingest) in */source_storage*

```sh 
mkdir /source_storage/LS8_OLI_LASRC
```

Copy the .tar.gz file you copied in **/datacube_shared** in **/source_storage**. Change LC080050572018122501T1-SC20190910190636 for the name of your .tar.gz file.

```sh 
cp ~/shared/LC080050572018122501T1-SC20190910190636.tar.gz /source_storage/LS8_OLI_LASRC
```

Install shapely, this Python module is needed by the ingestion script. 

```sh
pip3 install shapely
```

Use the ingestion script to load the Landsat 8 Scene into the datacube. If the password of the **datacube** user is requested use **datacube** as password. 

```sh 
./open-datacube-workshop/scripts/IngestBatch.sh /source_storage/LS8_OLI_LASRC/ /dc_storage/LS8_OLI_LASRC/ingest_file.yml /dc_storage/LS8_OLI_LASRC/mgen_script.py
```

Check all tasks run successfully

```sh 
8 successful, 0 failed
```

### References

1. [Product](https://datacube-core.readthedocs.io/en/latest/architecture/data_model.html#product)
2. [Indexing Data](https://datacube-core.readthedocs.io/en/latest/ops/indexing.html#indexing-data)