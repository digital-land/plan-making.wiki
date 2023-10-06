# Introduction
This write up is part of a series of write ups looking at possible technical solutions to digitising the local plan process. This document should be understandable on its own but it is recommended to read the high level Hosting Scenarios write up to get a view of how the different options fit within the bigger picture.
This document will be focusing specifically on what solutions already exist, potentially reusable libraries, and the map component that was created during the alpha.

# Overview
In the early stages of this project, a map component was deemed as a useful solution to wide selection of requirements all across the digital landscape:

* Site identification: Identifying pre-existing sites which are not available for building upon through data made available on the Planning Data platform. Being able to draw around the selected location to identify the location of a potential new site for building
* Policy creation
* On local council websites for reporting potholes, Vandalism etc. Being able to draw around the selected location in order to report geographical information to the council
 
During the alpha period of the project a range of solutions and libraries were investigated through documentation, small conceptual builds etc. in order to identify their potential usage in the project including: 
* OpenLayers
* Leaflet
* React Leaflet
* Plan X 
* The Open Systems Lab Map

After much deliberation it was decided that a bespoke map component built upon Open Layers was the most suitable.

Going forward in this project the following recommendations have been made: 
* Create a custom component instead of forcing others to our exact use case: Use Open layers or React Leaflet (if possible) in a beta component
* Investigate what other problems the map component could solve and write up further requirements required to support them.
* Test the map component directly with LPAs


# Requirements
The requirements for the map component were ascertained as so: 

* The functionality to draw site boundaries must be implemented. Users should be able to delineate where their site of interest is and extract said geospatial data for other uses.
* Data from the Planning data platform API must be able to be displayed on the map component showing pre-existing sites to inform the user of any restrictions on a site they may be interested in. The Planning data platform produces data in GeoJson format so that must be accommodated for.
* Additionally, there is a likely possibility of required user interactions outside of those stated in these requirements. Due to this, the map component must be able to be extended through widgets for these potentially arising use cases.
* Since the user can extract geospatial data, data must also be able to be displayed statically on the component.
* It must be able to be used within a form.
* It must be able to be used with a CMS.


# Existing Mapping Libraries

## OpenLayers

Open layers is an open source Javascript library for displaying dynamic maps on web pages. It can display map features and data.

Key features for our use case:

* Can render data from GeoJSON format. This would allow us to hit the planning data platforms API and render the response data onto the map without any format conversion.
* Functionality can be extended and customised. This is useful for adding an [interaction](https://openlayers.org/en/latest/apidoc/module-ol_interaction_Draw-Draw.html) to draw the boundary for site selection. ([Open Systems Lab map](https://github.com/theopensystemslab/map) is built on top of Open Layers).

The Open Layers API seems to be capable of providing everything we need. One downside is that the library is purely Javascript/Typescript meaning extra work would need to be done to create a react component from this library. We would also need to implement the boundary drawing ourselves, but the Open Systems Lab component is a good example of how this can be done, and we could incorporate elements from it into our codebase.

### Pros:

* Well established Library that is used by complex GIS applications and would be able to provide all of the features we need.
* Lots of documentation and examples.

### Cons:

* Library is purely Javascript/Typescript. We would need to write our own React/Preact wrapper component.
* Documentation is substantial, but not always the easiest to understand and the API has changed over the years meaning some examples are out of data.
* Doesn't natively support drawing site boundaries, so we would have to implement and maintain this functionality ourselves.

## Leaflet

Leaflet is an open source Javascript library for displaying dynamic maps on web pages. It can display map features and data.

Key features for our use case:

* Can render data from GeoJSON format. This would allow us to hit the planning data platforms API and render the response data onto the map without any format conversion.
* A diverse range of functionality designed around creating features on maps. Functionality can be extended and customised to further accommodate our needs.
* The Leaflet API seems to be capable of providing everything we need. One downside is that the library is purely Javascript/Typescript. This means we will have to build our own wrapper for a reusable React component. We would also need to implement the boundary drawing ourselves.

### Pros:

* Well established Library designed to be easy to use and requires minimal code to get a basic map working.
* Lots of documentation and examples.
* Large number of [plugins](https://leafletjs.com/plugins.html) which may provide some functionality that we need.

### Cons:

* Library is purely Javascript/Typescript. We would need to write our own React/Preact wrapper component.
* Because the library is more user friendly, examples of more complex features such boundary drawing are more difficult to find.
* Doesn't natively support drawing site boundaries, so we would have to implement and maintain this functionality ourselves.

## React Leaflet

React Leaflet is a library that provides React components for Leaflet maps. It has all of the features of Leaflet, but uses JSX components and hooks to draw and interact with the map.

Key features for our use case:

* Can render vector data from GeoJSON. This would allow us to hit the planning data platforms API and render the response data onto the map.
* Functionality can be extended and customised. This is useful for adding a [handler](https://leafletjs.com/examples/extending/extending-3-controls.html) to draw the boundary for site selection.
* Renders the map via [JSX components](https://react-leaflet.js.org/docs/api-map/#mapcontainer) and accesses the map API with [hooks](https://react-leaflet.js.org/docs/api-map/#hooks), providing a better developer experience.

As mentioned in the Leaflet overview, the API is capable of everything we need to build our map component. This library has the added benefit of not needing us to write our own JSX wrapper component.

However, because React Leaflet has a peer dependency on React, it will download React as part of the install. This is fine if we are using React, but if we are using Preact it will add a significant amount of unnecessary packages to our build (which we want to optimise if we are delivering our component library via a CDN).

### Pros:

* Everything from Leaflet, but with JSX components and hooks.

### Cons:

* (Only if we use Preact) Designed for React not Preact and requires React as a peer dependency.
* Similar to the purely Javascript Leaflet library, the ease of use may actually be a detriment to finding good examples of more complex features, such as site boundary drawing.
* Doesn't natively support drawing site boundaries, so we would have to implement and maintain this functionality ourselves.

# Existing Mapping Solutions

## Plan X 
Plan✕ is a[ Beta platform](https://www.planx.uk/) for creating and publishing digital planning services. The currently available service provided by Plan✕ is ‘Find out if you need planning permission’ which helps homeowners, and their agents find out whether the work they want to do even requires planning permission in the first place. 
 
It is a self-service digital planning guide to make planning simpler. Visitors to a Council’s planning website are guided through a series of questions, checking their proposed project against relevant policy to see where it complies or clashes. Planning officers maintain the guides via an editor interface. 
 
Once a planning authority is registered, they get “a single point of access for planning enquiries to a council’s website, allowing applicants to self-triage their project, checking whether their proposal requires planning permission, and if so, identifying issues in advance of making an application.”  

## The Open Systems Lab Map

Open System Labs map is a [web component ](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)that is built in Plan X on top of Open Layers and has functionality to draw a site boundary on the map.

Key features for our use case:

* Can draw a site boundary on a map and retrieve the coordinates which can then be redrawn by providing them as an input.

The components draw functionality is exactly what we want for drawing a site boundary. However, their API is somewhat restrictive, for example adding GeoJSON is automatically painted red under the assumption that it is a boundary. We want to add GeoJSON of multiple styles (e.g. different colour, opacity and shape). It probably is possible to access the underlying Open Layers map object and apply the layers this way, but having to work around the actual components API means we might be better off just implementing exactly what we want ourselves.
It is also worth noting that the library is currently version 0.7.4, which is not an official release and [cannot be considered stable](https://semver.org/#spec-item-4). Until there is a version 1.x.x we should be cautious about relying on this library.

### Pros:

* Provides out the box site boundary drawing.
* Integrated with Ordnance Survey data in addition to the base [Open Street Map](https://www.openstreetmap.org/about).

### Cons:
* API is very specific to drawing the site boundary, displaying national data layers from the planning data platform API would be challenging.
* Its documentation is quite limited and [npm usage is very low](https://www.npmjs.com/package/@opensystemslab/map).
* The map component has not been officially released and the API may change considerably over time.

## Analysis Outcome

All of the components investigated are capable of providing the functionality we need. The most optimal choice for production seems to be Open Layers - subject to the outcome of the investigation in this alpha. While it has a more complex API to reason with than Leaflet, having this higher ceiling may be beneficial for aspects such as drawing the site boundary.

Drawing boundaries has already been proven in Open Systems Lab’s map component and while there are limitations with that component, their implementation for drawing the boundary could be used as a starting point/example for the final tool - as their component is built on top of Open Layers too.

Inspiration can also be drawn from React Leaflet; even if it wasn’t used in this alpha. Their pattern of having a JSX map component and then hooks for accessing the map API was the best for developer experience. This pattern could be emulated if a custom Preact component wrapper was built around the Open Layers map.


## Boundary drawing Capabilities
The Mapping software requires the ability for users to select a site for their local plan. Thus the ability to render a polygon around the site has been implemented through a drawing tool. The drawing tool is built into the map software and can be enabled through the map component. Upon drawing or editing a boundary the key information is passed out of the map component to be used in the form or saved for later. Data containing coordinates of a single boundary can also be passed into the map component to be displayed as a drawn and editable component. 

![image](https://github.com/digital-land/plan-making/assets/93914515/747f8b81-97fe-470b-9667-09ecf1a56d43)

## Displaying PDP data layers
In order to aid in the act of site selection, data from the Planning data platform ( PDP ) can be displayed on the map component. The type of data (e.g. Ancient Forest, Brownfield Site etc.) can be selected through the dataset options on the side of the map component view. The PDP data displayed is restricted by the borders of the visible map, meaning that users are only rendering data on the visible portion of the map. This was done to avert large overhead as the PDP takes longer to return data on a large area. A future recommendation would be to follow suit of the [National map of planning data](https://www.planning.data.gov.uk/map/). Upon loading the platform a request is made to the PDP to collect all potentially used data. The data is then displayed immediately upon choosing datasets avoiding the overhead from the data requests completely.

![image](https://github.com/digital-land/plan-making/assets/93914515/b33a6abd-fec1-4947-a6d2-256e19fc2620)

# Key Findings and Recommendations
A reusable map component that can capture boundaries delivers a great deal of value due to; it being core functionality missing by LPAs currently, being able to natively display key information from the Planning Data Platform, and it having a wide range of uses beyond just the site identification form use investigated in the alpha.

## Recommendations
* Create a custom component instead of forcing others to our exact use case. Use Open layers or React Leaflet (if possible) in a beta component
* Investigate what other problems the map component could solve and write up further requirements required to support them.
* Test the map component directly with LPAs.