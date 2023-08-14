This document outlines the analysis we have completed on several pre-existing map components we could use in this alpha.

The main attributes we are looking for are:
* Ability to display national data from the [planning data platform API](https://www.planning.data.gov.uk/) (e.g. JSON/[GeoJSON](https://geojson.org/)) on the map.
* Supports/can be extended to support drawing a site boundary on the map.
* The boundary and national data can be extracted from the map and reapplied at a later date.

The map will be part of our Javascript component library that will be delivered via a CDN, this analysis is therefore focused on only Javascript libraries, with the intention of using them inside a React/Preact component library.

## [Open Layers](https://openlayers.org/)

Open layers is an open source Javascript library for displaying dynamic maps on web pages. It can display map tiles, vector data and markers from any source.

Key features for our use case:
* Can render vector data from GeoJSON. This would allow us to hit the planning data platforms API and render the response data onto the map.
* Functionality can be extended and customised. This is useful for adding an [interaction](https://openlayers.org/en/latest/apidoc/module-ol_interaction_Draw-Draw.html) to draw the boundary for site selection. ([Open Systems Lab map](https://github.com/theopensystemslab/map) is built on top of Open Layers).

The Open Layers API seems to be capable of providing everything we need. One downside is that the library is purely Javascript/Typescript. This means we will have to build our own wrapper for a reusable React component. We would also need to implement the boundary drawing ourselves, but the Open Systems Lab component is a good example of how this can be done, and we could incorporate elements from it into our codebase.

**Pros:**
* Well established Library that is used by complex GIS applications and would be able to provide all of the features we need.
* Lots of documentation and examples.

**Cons:**
* Library is purely Javascript/Typescript. We would need to write our own React/Preact wrapper component.
* Documentation is substantial, but not always the easiest to understand and the API has changed over the years meaning some examples are out of data.
* Doesn't natively support drawing site boundaries, so we would have to implement and maintain this functionality ourselves.

## [The Open Systems Lab Map](https://github.com/theopensystemslab/map)

Open System Labs map is a [web component ](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)that is built on top of Open Layers and has functionality to draw a site boundary on the map.

Key features for our use case:
* Can draw a site boundary on a map and retrieve the coordinates which can then be redrawn by providing them as an input.

The components draw functionality is exactly what we want for drawing a site boundary. However, their API is somewhat restrictive, for example adding GeoJSON is automatically painted red under the assumption that it is a boundary. We want to add GeoJSON of multiple styles (e.g. different colour, opacity and shape). It probably is possible to access the underlying Open Layers map object and apply the layers this way, but having to work around the actual components API means we might be better off just implementing exactly what we want ourselves.

It is also worth noting that the library is currently version 0.7.4, which is not an official release and [cannot be considered stable](https://semver.org/#spec-item-4). Until there is a version 1.x.x we should be cautious about relying on this library.

**Pros:**
* Provides out the box site boundary drawing.
* Integrated with Ordnance Survey data in addition to the base [Open Street Map](https://www.openstreetmap.org/about).

**Cons:**
* API is very specific to drawing the site boundary, displaying national data layers from the planning data platform API would be challenging.
* Its documentation is quite limited and [npm usage is very low](https://www.npmjs.com/package/@opensystemslab/map).
* The map component has not been officially released and the API may change considerably over time.

## [Leaflet](https://leafletjs.com/)

Leaflet is an open source Javascript library for displaying dynamic maps on web pages. It can display map tiles, vector data and markers from any source.

Key features for our use case:
* Can render vector data from GeoJSON. This would allow us to hit the planning data platforms API and render the response data onto the map.
* Functionality can be extended and customised. This is useful for adding a [handler](https://leafletjs.com/examples/extending/extending-3-controls.html) to draw the boundary for site selection.

The Leaflet API seems to be capable of providing everything we need. One downside is that the library is purely Javascript/Typescript. This means we will have to build our own wrapper for a reusable React component. We would also need to implement the boundary drawing ourselves.

**Pros:**
* Well established Library designed to be easy to use and requires minimal code to get a basic map working.
* Lots of documentation and examples.
* Large number of [plugins](https://leafletjs.com/plugins.html) which may provide some functionality that we need.

**Cons:**
* Library is purely Javascript/Typescript. We would need to write our own React/Preact wrapper component.
* Because the library is more user friendly, examples of more complex features such boundary drawing are more difficult to find.
* Doesn't natively support drawing site boundaries, so we would have to implement and maintain this functionality ourselves.

## [React Leaflet](https://react-leaflet.js.org/)

React Leaflet is a library that provides React components for Leaflet maps. It has all of the features of Leaflet, but uses JSX components and hooks to draw and interact with the map.

Key features for our use case:
* Can render vector data from GeoJSON. This would allow us to hit the planning data platforms API and render the response data onto the map.
* Functionality can be extended and customised. This is useful for adding a [handler](https://leafletjs.com/examples/extending/extending-3-controls.html) to draw the boundary for site selection.
* Renders the map via [JSX components](https://react-leaflet.js.org/docs/api-map/#mapcontainer) and accesses the map API with [hooks](https://react-leaflet.js.org/docs/api-map/#hooks), providing a better developer experience.

As mentioned in the Leaflet overview, the API is capable of everything we need to build our map component. This library has the added benefit of not needing us to write our own JSX wrapper component. 

However, because React Leaflet has a peer dependency on React, it will download React as part of the install. This is fine if we are using React, but if we are using Preact it will add a significant amount of unnecessary packages to our build (which we want to optimise if we are delivering our component library via a CDN).

**Pros:**
* Everything from Leaflet, but with JSX components and hooks.

**Cons:**
* (Only if we use Preact) Designed for React not Preact and requires React as a peer dependency.
* Similar to the purely Javascript Leaflet library, the ease of use may actually be a detriment to finding good examples of more complex features, such as site boundary drawing.
* Doesn't natively support drawing site boundaries, so we would have to implement and maintain this functionality ourselves.

## Analysis Outcome
All of the components investigated are capable of providing the functionality we need. The most optimal choice for production seems to be Open Layers - subject to the outcome of the investigation in this alpha. While it has a more complex API to reason with than Leaflet, having this higher ceiling may be beneficial for aspects such as drawing the site boundary.

Drawing boundaries has already been proven in Open Systems Lab’s map component and while there are limitations with that component, their implementation for drawing the boundary could be used as a starting point/example for our tool - as their component is built on top of Open Layers too.

We can also draw inspiration from React Leaflet; even if we are not using it in this alpha. Their pattern of having a JSX map component and then hooks for accessing the map API was the best for developer experience. We could emulate this pattern if we write our own Preact component wrapper around the Open Layers map.




















































































