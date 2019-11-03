# Welcome to the Open Datacube Workshop  wiki!

### Abstract

About 710 Earth Observation satellites are orbiting the Earth. "The satellites collect about 1,200 scenes (images) that take up about 1 terabyte of data every day". The Open Datacube initiative tackles the problem of organize, query and retrieve massive spatio-temporal data using a simple Python application as depicted bellow.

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

### Content

1. Gentle introduction to remote sensing and satellite image processing
