### Welcome to the Open Datacube Workshop  wiki!

This introductory workshop you will learn how to use the open datacube to perform analysis on Landsat 8 Satellite Images using Python. 

### Content

1. Gentle introduction to remote sensing and satellite image processing
2. Setting a development environment for Image Processing
3. Landsat 8 Scene Acquisition
4. Landsat 8 scene Indexation/Ingestion
5. First Application

### Motivation

About 710 Earth Observation satellites are orbiting the Earth. "The satellites collect about 1,200 scenes (images) that take up about 1 terabyte of data every day". The **Open Datacube (ODC)** initiative tackles the problem of organize, query and retrieve massive spatio-temporal data in a homogeneous way. We can then, query a satellite image like in the example depicted bellow:

```python
import datacube

dc = datacube.Datacube(app="Hello World")

xarr = dc.load(
    # Satellite 
    product="LS8_OLI_LASRC",
    # Area to be requested 
    latitude=(3,4),
    longitude=(-70, -69),
    # The query return the images that were obtained 
    # in the time range specified
    # Time format (YYYY-MM-DD)
    time=("2018-01-01","2018-12-31"),
    # Image spectrac bands
    measurements=['blue']
)
```


