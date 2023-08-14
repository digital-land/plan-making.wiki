As part of this alpha we need to validate that site boundaries are not within certain risk areas (e.g. flood zone), or if they are, certain mitigation measures have been outlined. National data can be retrieved from [planning data platforms API](https://www.planning.data.gov.uk/docs). This would allow us to take the coordinates for a given boundary and check for features contained within it.

## Fetching Data

The API can return data as HTML, JSON or GeoJSON. GeoJSON responses will allow us to render the response data directly onto a map. The example below shows data from the API rendered on an [Open Layers](https://openlayers.org/) map:

![map](https://github.com/digital-land/plan-making/assets/47323438/da00181b-8792-4ff9-807a-66e1eebcc50f)

The blue boxes show the features returned by the API. This was returned from this API call: [https://www.planning.data.gov.uk/entity.geojson?dataset=article-4-direction-area&geometry=POLYGON((-1.5786701855932819%2054.986824675189496,%20-1.5786701855932819%2054.957574875524955,%20-1.661852772756467%2054.957574875524955,%20-1.661852772756467%2054.986824675189496,%20-1.5786701855932819%2054.986824675189496))](https://www.planning.data.gov.uk/entity.geojson?limit=100&dataset=article-4-direction-area&geometry=POLYGON((-1.5786701855932819%2054.986824675189496,%20-1.5786701855932819%2054.957574875524955,%20-1.661852772756467%2054.957574875524955,%20-1.661852772756467%2054.986824675189496,%20-1.5786701855932819%2054.986824675189496))) 

The key parts of the request are:
* **Entity:** In the above example we are fetching the data as GeoJson to display on a map, but HTML and JSON are also valid response types.
* **Dataset:** The type of feature we want to retrieve, if not specified, will just return any features. The list of valid datasets can be found from this request: https://www.planning.data.gov.uk/dataset.json 
* **Geometry:** The area we want to limit our search to. In this case it was the bounds of the map, which is a polygon (square) with 4 pairs of latitude and longitude coordinates. We have to send the first pair of coordinates at the end to mark the complete connection of the points of the polygon.

The full list of API parameters can be found here: https://www.planning.data.gov.uk/docs 

## API Performance
The larger the area being searched / the higher the response limit on features returned, the longer the API takes to respond (10s of seconds). This should not be too much of an issue if we are only searching for data for local planning authorities. The API also supports pagination which means the requests for large datasets could be done in batches to reduce load times.