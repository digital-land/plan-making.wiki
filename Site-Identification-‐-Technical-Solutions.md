This write up is part of a [series of write ups](https://github.com/digital-land/plan-making/wiki) looking at possible technical solutions to digitising the local plan process. This document should be understandable on its own but it is recommended to read the high level [Hosting Scenarios](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview) write up to get a view of how the different options fit within the bigger picture.

This document will be focusing specifically on the Site Identification process that has been looked at during the Alpha, not the full end to end journey. That being said, it will reference the Site Assessment process and geographic information system (GIS) mapping tools where relevant due to how tightly coupled they are.  (TODO add write up links)

# Overview
This document goes into the fine details of different technical options that are available, summarises the findings of the alpha tech investigation, and makes recommendations for going forward from a tech perspective.

The resulting discussion of this write up concludes that the biggest win comes from supporting Local Planning authorities (LPA) to collect GIS data, be that via a full site identification form or a map component that can be used within an existing content management system (CMS) form. Without this support most LPAs will struggle to follow the standards and guidance set out by DLUHC. As well as this, the technical options discussed in this document are not independent of each other. Almost all options can be built upon previous options like stepping stones, meaning the solution can incrementally add more support and advanced features if seen fit.

# Background and current process
Currently proposers, such as developers, submit their proposed sites to LPAs in a wide variety of formats during the call for sites process. Each submission is not uniform and may have come from different sources, such as emails or physical copies. This data can include GIS data, risk assessments, contact details, and any documentation the proposers deem relevant.

This means there is no standard format on the data being collected or how it is collected.  Nor is there guidance provided, making it a slow and tedious process for both the proposer and the LPA. This all raises questions around the storage and infrastructure required to support a common data standard and guidance.

# Technical Solutions Options
## Guidance with Data Standards
This solution involves DLUHC creating and hosting guidance as well as defining data standards and thus falls under the Federated 1 option of the Hosting Options document.

This solution involves creating guidance for LPAs in the Call to Site process and creating data standards specifically for the end product of the full process. This is a small step up from the current process and helps make specific parts of the process uniform across LPAs. It does not affect the actual Site Identification submission process but does affect the final output of the Call for Sites process so is still worth mentioning.

In this solution DLUHC would create a data standard for the allocated sites that specifies what data, and in what format, needs to be given to the Planning Data Platform at the end of the process. 

It is worth noting that this solution will also be done as part of all the following solutions and thus can be done as a step towards them.

## Site Identification Form Component
This solution primarily falls under the Federated 4 and Hybrid 1 options of the Hosting Options document. However, it is worth noting that it could easily be adapted for any option after Federated 4, e.g. Centralised.

DLUHC would create a component that is hosted by a CDN (content delivery network) that would display a site identification form wherever it is needed.This form would be schema driven, allowing each LPA to customise parts to fit their specific needs while also ensuring data that DLUHC requires is collected. This solution is very flexible and can be hosted on any type of website the LPA currently has, be that a CMS or basic static website.

While using a CDN, once the LPA has added the site identification form to their website, DLUHC has the ability to quickly and efficiently deliver updates such as bug fixes to the form, often without the LPA having to make any changes to their own code.

There are a couple of additional questions or options that need to be covered with the solution with answers that depend on the hosting option chosen.

![image](https://github.com/digital-land/plan-making/assets/110818566/29b03d6c-83df-4826-8c58-c5b6112638ce)

### How is the schema that drives the form created?
As mentioned, the form itself is schema driven which means on its own, it would be a technically challenging task to make changes to. However, there are a few options here. 

Firstly, DLUHC could host templates of the schema files that LPAs could download creating almost all of the form for them, then guidance pointing them towards the parts they may want to change and how.

A second solution would be a site identification form builder that allows LPAs to create and design their schema on a DLUHC hosted service. Similar to how PlanX currently works. This builder would work independently to the visualisation by allowing the LPA to download the schema, keeping them in ownership of the file.

### Where does the submitted data get stored?
_Please refer to [Federated 4](https://github.com/digital-land/plan-making/wiki/Hosting-Options-Overview#option-federated-4) and [Hybrid 1](https://github.com/digital-land/plan-making/wiki/Hosting-Options-Overview#option-hybrid-1) of the Hosting Options document for full details on this._

Small changes can be made to allow the component to support either federated data storage or centralised data storage. The component can also be agnostic of the cloud host chosen, be that AWS or Azure etc. However, in order to be agnostic, DLUHC would need to define an interface/contract for implementations to follow.

### How would an LPA include this in their website?
This section relates specifically to the hosting options Federated 4 and Hybrid 1 as LPAs will need to include the form in their existing website. The proposed solution is to allow the web team to add a code snippet to their website which delivers the DLUHC code via a CDN for them to use. They can then simply render the site identification form with a couple of lines as shown below.

_Injecting the DLUHC code into their website example_ 

![image](https://github.com/digital-land/plan-making/assets/110818566/483d7cfc-fd8d-4bd8-9a73-ff63fcecd0ce)

_Rendering the site identification component example_

![image](https://github.com/digital-land/plan-making/assets/110818566/cca8642d-b430-4cde-8f34-548d0841a1c7)

This code can be copied from guidance and only configuration options (such as “schemaFilePath” shown above) will need to be typed by the user.

This is the same process used for adding web chat bots to websites so it’s a common process known by almost all web developers and is a simple process to understand if it is new to them. When presenting this option to an LPA web manager, they didn’t indicate any problem with adding it, only specified that they would like the storage to be vendor agnostic, which this solution does support. A deeper look at operational feasibility can be found in the joint [write up](https://docs.google.com/presentation/d/1Bab4tE0LCu6-xlq0IJ_-ois8XEQLfU4SgSCLpns0nTg/edit?pli=1#slide=id.g27bdc4b4e71_0_118) with user research.

A problem that is worth noting regarding this solution is that if it is injected into an LPAs website, some common functionality is lost, such as completely managing the URL on internal page changes and the ability for web scrapers to find information within the form. There are workarounds for some of these, the URL can be altered with anchors and query strings to at least have a change in the URL but it may not follow common patterns.

## Centralised System
This solution is part of the Hybrid 2 and Centralised hosting options and can be either a centrally hosted system or a platform that each LPA can host themselves.

There are not many differences between this solution and the component solution. As mentioned at the start of that section, it could be written as a component then adapted into a centralised system instead / as well as.

The main differences between them is that the creation and editing of the form can be in the same location, however DLUHC must host the data storage themselves. 

## PlanX
This is another centralised option but is worth mentioning as it's an existing third party implementation.

PlanX is “a platform for creating and publishing digital planning services” and is already used by a number of LPAs to allow anyone to check if they need planning permission. This a customisable form which outputs a simple yes or no to the user. Part of this process also involves collecting GIS data and comparing that to constraints on the PDP. The same functionality that will be required in the site identification process.

Their platform provides a graphical flow chart that is then converted into a form that the public sees, allowing them to customise it to each LPAs needs.

There are a few issues with directly using PlanX though. It’s a [paid service](https://www.digitalmarketplace.service.gov.uk/g-cloud/services/767017245192862), so that may exclude some LPAs if funding is not provided for it and their current functionality does not completely cover all of the requirements of the site identification process.

Their GIS tool can not display constraints actively on the map and only checks them on the following page. This is not a major problem and their mapping component is open source so DLUHC could add this functionality themselves. It is worth noting that this means DLUHC would not own this code though.

The core problems come from data and specifically with use with the site assessment process after the submission. PlanX does store the submissions so that users can perform save and retrieve functionality and they are adding the functionality to send the data to a remote data storage (which will be required). However, currently they have no ability to reload an existing completed submission with additional questions. So new functionality would need to be developed to allow LPAs to request further information from a previous submission.

The final note is that this paid solution would only cover the site identification / submission process and not the site assessment process. A solution for that would still need to be developed by DLUHC.

## CMS - Content Management System
This section falls under the Hybrid 1 option of the hosting options.

This solution is very similar to the Site Identification Form Component solution but is worth mentioning on its own. CMSs, such as GovDrupal, are popular with LPAs so it's worth calling out specifically how a solution could be incorporated with them.

The proposed full form component as described previously could be hosted within a CMS without needing to be changed at all. However, if it was deemed valuable, a bespoke solution that only works in CMS, but more natively, could be developed.

Most CMS already contain the majority of the functionality required for a site identification form. So with written guidance and standards this can be made uniform and be supported by what a significant number of LPAs already have. The main part they are missing however is the ability to handle GIS data.

DLUHC could create a wrapper for a map component (TODO add map component write up) that can be natively incorporated into different CMS, for example, as a Drupal module. This would give these LPAs the ability to collect GIS data (in the format needed) without having to change much of their existing system.

This solution is smoother and more streamline for LPAs already using CMS but unlike the previous solutions, excludes any LPA that isn't.

It is also worth noting that for accessibility, the form  may require multiple options for submitting GIS data and it is not purely limited to being a map component. Further details on this can be found in the Map Component investigation.(TODO add map component write up)

# Alpha Technical Investigation
For the alpha, it was decided to investigate the Site Identification Form Component further. The reasons for this were that it was one of the harder, more unknown options but was also one of the most versatile. Meaning it could potentially work for most of the LPA cases. It also built naturally on from the data standards and guidance section that underpins all the options.

During the alpha, both the schema and the functionality to convert a schema into a form visualisation were explored in tandem. However a major part of the investigation was also related to the GIS input as part of the form. A more in depth look at that component can be found here. (TODO add map component write up)

In summary the investigation proved that it is very feasible to create a component that can be modified to be used in almost any hosting option and run efficiently using a combination of local storage and cloud storage. For reference, the individual technical challenges have been broken down into more detail below.

## JSON Schema and UI Schema
Json Schema, in conjunction with UI Schema, was explored as a potential format for the form specification. There are many reasons for this. Firstly it allows the JSON output of any LPAs form to be validated against easily using a commonly used internet standard. As well as this, since it’s a commonly used format, there are many existing tools that could potentially be used alongside it to reduce development time.

The main constraints and functionality the schema needs to handle, alongside basic data collection, are:

* Handle custom data definitions - specifically for gis / map data
* Handle dynamic questions that depend on the outputs of previous question
* Handle custom render types (eg specify it must render a map component)

Json Schema can handle both of the first points listed above using the features “definitions” and “schema dependencies”.

![image](https://github.com/digital-land/plan-making/assets/110818566/4fb6ea48-08f4-4153-99bd-f4e0ea774a30)

![image](https://github.com/digital-land/plan-making/assets/110818566/500b0d22-afc4-446a-b68a-8dbad318c4a3)



UI Schema then lets us specify what “widget” should be used for specific questions. A map is not a default option but they support custom widgets so a new map widget could be added to support this.

![image](https://github.com/digital-land/plan-making/assets/110818566/0c5f3455-9d52-48b9-8af8-5710f7cb2cbd)

![image](https://github.com/digital-land/plan-making/assets/110818566/77337947-09d5-4a16-b4b4-8b31311dedf6)

## Creation of a Schema
The schemas can be written by hand without the support of tools however this is very technically challenging. There are a few free tools that can help you in generating a JSONSchema and UISchema which make sure you are using the correct key terms and that your schema is valid. This reduces the difficulty but is still not recommended, however is a default option that exists without extra DLUHC work.

A better solution for the LPAs is if DLUHC creates a tool, most likely a form or editable flow diagram, that can create the schemas for them. This vastly reduces the technical skill required and also makes it completely valid in the format needed. An editable flow diagram is how PlanX currently creates their forms with their users

One key requirement that came out of this investigation is that some parts of the site identification form needs to be locked down to make sure all the required data is acquired. JSONSchema can enforce this but it’s worth investigating further if this should be built directly into the component itself.

## Data Storage
Site identification is a process for collecting submitted sites and thus requires this data to be stored somewhere so that it can be assessed and displayed in the future. For this component, some form of cloud storage will be required to keep this data.

Who hosts and stores the data is dependent on the hosting option selected, however in the investigation, it was made sure that the component option could work in a federated, centralised or even a hybrid solution. 

If the hosting option chosen includes allowing LPAs to manage their own data storage, this component must support being provider agnostic. This can be handled in a number of ways but most likely, because of other requirements such as security, the data storage will require a serverless interface that sits in front of the data store.

## Form Visualisation
Existing tools were investigated to determine if one already existed that could turn our defined schema into a form that fit our requirements. The first obvious library to look at was [react-jsonschema-form](https://github.com/rjsf-team/react-jsonschema-form) as it theoretically was doing exactly what was required. Turning a JSON Schema and UI Schema into a form.

However the problem, which turned out to be common across all investigated options, was that the questions would all be rendered in one page. Whereas to follow the GDS guidelines and the visual prototypes that were being put in front of LPAs, each question should be laid out on its own page.

This meant that, to follow the guidance and design, a fully custom visualisation component needed to be implemented. The benefit of this meant that it could be displayed in any way that was needed rather than trying to force an existing visualisation to fit. The downside however is that it takes more development time and only supports the parts of the schemas that have had time to be implemented.

# Recommendation going forward to beta
Every option is feasible technically but each option provides different benefits and downsides thus a recommendation depends on what criteria are most important. It’s worth reiterating that a lot of the earlier options can be done as incremental steps and picking one option does not exclude incrementing it to a more advanced version.That being said there are some recommendations that can be made overall, specifically what should be looked at going forward into beta.

The first recommendation is for using JSONSchema as it underpins almost all the solutions except using a third party host such as PlanX. A further write up of the data formatting, which includes this, can be found here. (todo add link to jens write up)

The second recommendation is the creation of a component to support LPAs collecting the site identification data themselves. That could be a map module for CMSs or the full site identification. From the discussions with LPA web managers, they did not indicate that they would have any problem implementing any 

This is a crucial bit of functionality that, from speaking to web managers at LPAs, is missing from their current capabilities. It is also a crucial building block for most options detailed above.

## Next Steps
There are a few more intricate questions that need to be explored going forward.

1. It remains to be identified the exact composition of a universal site identification form. A basic form may need to be created with a simple schema, but requirements for site assessment would need to be created in order to determined the best solution for creating and maintaining a form bespoke to individual LPAs.
2. In a federated scenario, conformity to accessibility standards need to be assessed and supported.
3. In order to support user functionality, a standardised definition is required for the interface to cloud storage and/or supporting APIs.
4. Depending on the desire to use existing system, e.g. Plan X, business decisions are required in order to determine the correct support and development needed.
5. Further investigation of LPAs’ ability and readiness to incorporate the different technical solutions.






