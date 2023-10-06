# Introduction 
This document intends to provide an overview of hosting scenarios for consideration when looking at services or sub-services as part of the ongoing Local Plan based discoveries, alphas and betas. 

## Disclaimer 
This document is open to change. It is a work-in-progress and could be built up over time to become more robust pending further research.

# Background
There is existing [guidance for plan making](https://mcas-proxyweb.mcas.ms/certificate-checker?login=false&originalUrl=https%3A%2F%2Fwww.gov.uk.mcas.ms%2Fguidance%2Fplan-making%3FMcasTsid%3D20892&McasCSRF=b9fbf34d1a7da3b26052337962078c6891ce81778dfebf20052db68f653058be), however, there is currently no existing centrally based tools to assist plan makers with production and publication of their local plans. 
 
The [original research](https://mcas-proxyweb.mcas.ms/certificate-checker?login=false&originalUrl=https%3A%2F%2Fdocs.google.com.mcas.ms%2Fpresentation%2Fu%2F0%2Fd%2F111e1LIZfljAZPk4NdNZdJl1vQqRHYGd7Xy0N_SjTeR0%2Fedit%3FMcasTsid%3D20892&McasCSRF=b9fbf34d1a7da3b26052337962078c6891ce81778dfebf20052db68f653058be%22%20\t%20%22_blank&McasTsid=20892) considered the increasing fidelity and complexity of the digital local plan product format. There are several prototypes that visualise the data after the process is complete, but none that consider the plan-making processes required to get that data in the first place. 
 
The new team have been researching, discovering, prioritising and designing new ways that DLUHC can help LPAs, PINs and the wider community (developers/landowners/general public) with the plan-making process.

As part of the research included looking at existing offerings from DLUHC, there is also some background on Planning Data Platform, Plan X and LocalGov Drupal below.

## Conceptual Solution Overview  
A previous document titled “Conceptual Solution Overview” first introduced some of the hosting concepts at a higher level. 

This previous document was then expanded upon in more detail using detailed diagrams (context and container). These can be found as image files in SharePoint.

## Proof of Concepts in SOW13 and SOW14
As part of the work conducted under statements of work for Selecting and Publicising Sites (SOW13) and Constructing Components of a Local Plan (SOW14), several Proof of Concepts (PoCs) have been developed. There were some important factors with regards to hosting scenarios that were demonstrated in these PoCs: 

* Validating that a hybrid or federated approach (utilising data standards as the communication between different elements of the overall architecture) can be successfully implemented/hosted by LPAs and accessed by DLUHC.
* Demonstrating that simple instructions could be followed by a planner and their web team and used as part of an end-to-end process to create content for the LPA website.

## Planning Data Platform  
Just as a quick reminder: the data team have created the Planning Data Platform (PDP) and you can read about the platform on their [Beta Website](https://mcas-proxyweb.mcas.ms/certificate-checker?login=false&originalUrl=https%3A%2F%2Fwww.planning.data.gov.uk.mcas.ms%2Fabout%2F%3FMcasTsid%3D20892&McasCSRF=b9fbf34d1a7da3b26052337962078c6891ce81778dfebf20052db68f653058be). In brief, their aim is to make land and housing data easier to find, understand, use and trust. 
 
The PDP is currently set up as a data collector. It aims to hold the URLs of individual Local Planning Authorities’ (LPAs) data and documents and attempts to read that data into a central repository. This is being done in conjunction with the aim of creating data standards across the sources in order to produce correct and consistent outputs.

In summary, this is a centrally run platform, but the data is collected from independent resources.

## Plan X
Plan✕ is a [Beta platform](https://www.planx.uk/) for creating and publishing digital planning services. The currently available service provided by Plan✕ is ‘Find out if you need planning permission’ which helps homeowners, and their agents find out whether the work they want to do even requires planning permission in the first place.

It is a self-service digital planning guide to make planning simpler. Visitors to a Council’s planning website are guided through a series of questions, checking their proposed project against relevant policy to see where it complies or clashes. Planning officers maintain the guides via an editor interface.

Once a planning authority is registered, they get “a single point of access for planning enquiries to a council’s website, allowing applicants to self-triage their project, checking whether their proposal requires planning permission, and if so, identifying issues in advance of making an application.” 

## LocalGov Drupal
[LocalGov Drupal](https://localgovdrupal.org/) is the publishing platform created by councils, for councils. It is built and maintained by a community of developers, content designers and digital leaders from local councils across the UK. 

In brief, it is a self-hosted CMS (Content Management System) and an [open-source](https://en.wikipedia.org/wiki/Open_source) project. It has its own [documentation](https://docs.localgovdrupal.org/) for developers and content designers.
 
# Hosting Scenarios
## Introduction
### What hosting decisions need to be made? 
Across the Local Plan-making process, DLUHC will publish a number of new standards (instructions), products (tools), and services that need to be accessed and used by local authorities with aim to help make the process of creating and using Local Plans simpler, faster and more accessible, for all parties involved. Local authorities will use these to generate and then publish new content and data. 
 
To support the whole user base with these changes, we have been investigating opportunities to utilise the most effective technical and digital solutions to ensure guidance, templates, tools, supporting data and general support effectively improve the end-to-end NLP Journey.

For each of these components, hosting decisions need to be made: 
* Where will the instructions, products, and services that DLUHC provide be hosted?
* How will they be accessed by LPAs? 
* Where will the data and content that LPAs generate be stored? 
* Where will the data and content that LPAs publish be hosted?
* Does it fit with the planned operating model and/or can it help inform the model? 

### What are the different ways DLUHC can host products and services?
Here we aim to discuss architectural patterns in the form of hosting scenarios that can be used to provide some perspective on the art of the possible. These possibilities can then be useful for consideration when looking at individual services or sub-services as part of the ongoing Local Plan based discoveries, alphas and betas.

There are several hosting scenarios, and they broadly fall into three categories: 

* **Federated**: Using a federated architecture pattern that allows data and its processing to be organised and held by each individual LPA but uses standards for interoperability and information sharing designed by DLUHC.

* **Centralised**: Using a centralised architecture pattern that sees all the functions, resources and data controlled by DLUHC (or a third party) on behalf of all the LPAs.

* **Hybrid**: Using a mixture of mostly federated architecture, but where some of the resources and data is controlled centrally by DLUHC (or a third party) on behalf of all the LPAs.

Each scenario is accompanied by a diagram and uses the following key to demonstrate “as-is”, “added in a previous option” and “new to this option” items. Thus, indicating how moving through scenarios replaces more and more of the as-is parts.

![image](https://github.com/digital-land/plan-making/assets/93914515/b217c0e1-4d3f-46c2-9eb0-e0df990f16a8)

Figure 1 - Scenarios Diagram Key
 
## Scenario: Federated 1
<div align="right">
<img align="right" src="https://github.com/digital-land/plan-making/assets/93914515/a86a1d62-16ac-4478-9866-e64406c279d8"/>
<p align="right">Figure 2 - Federated 1</p>
</div>
<div align="left">

Simply put this is the “Guidance with data standards” scenario. Technically this is building on what currently exists in terms of hosting and is very much like continuing the as-is scenario: DLUHC provided guidance and data standards with planning data collection. 

In summary this would, in terms of hosting, be:

* Online guidance for the planner, PINS and the public (including landowners and developers) that is targeted and legible to each user type to go on [www.gov.uk/guidance/plan-making](http://www.gov.uk/guidance/plan-making) (or new URL as appropriate) via the existing Whitehall Publisher process. 
* Online guidance with examples for technical staff creating and hosting the data files to go on [planning.data.gov.uk](https://github.com/digital-land/plan-making/wiki/planning.data.gov.uk). Formalising their specification for the standards needed in targeted areas, see [Specifications](https://digital-land.github.io/specification/specification/).

The guidance (online instructions and examples) and data standards form the backbone of all the scenarios.

**Technical Implications**

* Puts all the technical onus on the LPAs to create their data files. (This may exclude a lot of lower skilled/resourced LPAs.)
* Puts all the design onus on the LPAs for displaying their visualisations.
* Puts all the technical and design onus on the LPAs for running processes.
* Less development time required centrally by DLUHC, i.e. no tools provided.

**Policy Implications**

* Simple requirement on policy to indicate data file requirement including enforced update periods.
* Least restriction on innovation for those already using other technology.

**User Implications**

* Might cause a lot of back and forth with respect to data correction and feedback.

**Cost Implications**

* No additional costs associated to DLUHC hosting as it would be re-using existing infrastructure.
* No development costs for DLUHC outside of content design.
* May increase costs of LPAs due to the need to independently create and maintain data.
* No additional cost associated with LPA hosting as it would be re-using existing infrastructure.

</div>

## Scenario: Federated 2a
<img align="right" src="https://github.com/digital-land/plan-making/assets/93914515/56bba27d-c54a-47b6-aa41-6edc76374a96"/>
Figure 3 - Federated 2a

In this scenario we see the addition of small independent tools provided by DLUHC. These would be intended to help with the creating and maintaining of data files that still must be presented for data collection. 

In terms of hosting this would likely include downloadable programmatic tools hosted in public repositories on the Digital Land GitHub instance. NB. This is in addition to the guidance hosted in Federated 1 above. This might include tools just simply to help with or establish data standards.

**Technical Implications**

* Removes some of the technical onus on the LPAs to create their datafiles. (Still might exclude a lot of lower skilled/resourced LPAs.)
* Puts all the design onus on the LPAs for displaying their visualisations.
* Puts all the technical and design onus on the LPAs for running processes.
* Some development time required centrally by DLUHC, i.e. to develop tools provided. 

**Policy Implications**

* Simple requirement on policy to indicate data file requirement including enforced update periods.
* Still no restriction on innovation for those already using other technology.

**User Implications**

* Reduces room for error with data and thus less back and forth with planning data.

**Cost Implications**

* In terms of hosting, there is no additional cost to DLUHC as public repositories are free on GitHub.
* Tool development and maintenance cost required by DLUHC.
* Improved cost on Federated 1 for LPAs, due to less technical knowledge required and less time spent on the data feedback process.
* No additional cost associated with LPA hosting as it would be re-using existing infrastructure.

## Scenario: Federated 2b
<img align="right" src="https://github.com/digital-land/plan-making/assets/93914515/491a5a0b-d592-4b6e-b138-fe52ec97d3b9"/>
Figure 4 – Federated 2b
This scenario bears a resemblance to Federated 2a (hence the a and b nature of the numbering), but instead of small code-based tools, or even as well as, small independent web-based services would be provided and hosted by DLUHC. The difference here is instead of a code-based tool for generating or validating the data file, a web form is provided for creating and exporting the file(s) needed for data collection. 

In terms of hosting this would likely include small services hosted in public repositories on the Digital Land GitHub instance and served through GitHub Pages. Another option here is to have a separate deployment to a separate website provider, however, this would require more management and potentially some small extra cost. NB. This is in addition to the guidance hosted in Federated 1 above.

**Technical Implications**

* Removes all the technical onus on the LPAs to create their datafiles. Thus includes more LPAs.
* All the design onus is still on the LPAs for displaying their visualisations.
* All the technical and design onus is still on the LPAs for running processes.
* Slightly more development time required centrally by DLUHC, i.e. to develop service pages provided.

**Policy Implications**

* Simple requirement on policy to indicate data file requirement including enforced update periods.
* Still no restriction on innovation for those already using other technology.

**User Implications**

* Further reduces room for error with data and thus less back and forth with planning data.

**Cost Implications**

* In terms of hosting, there is no additional cost to DLUHC as serving “Pages” from public repositories is free on GitHub.
* Tool development and maintenance cost required by DLUHC.
* Further improved cost on Federated 1 for LPAs, due to much less technical knowledge required and even less time spent on the data feedback process.
* No additional cost associated with LPA hosting as it would be re-using existing infrastructure.

## Scenario: Federated 3
<img align="right" src="https://github.com/digital-land/plan-making/assets/93914515/a6b34466-d709-4d54-b162-2c57e6e15815"/>
Figure 5 - Federated 3

This scenario introduces more capabilities provided and hosted by DLUHC. Here we are introducing visualisation tools that can be used by LPA along with their generated data files. 

These tools are served in the form of client-side code that can be inserted into any web page and thus used on an LPAs website regardless of the CMS or in-house platform the LPA is using. 

A content delivery network (CDN) solution is required for this to work. However, there are multiple options that remain free continuously if connected to a public GitHub repository. Introducing a CDN also means that a component can be deployed to a location (URL) once, and then updated for new functionality that the LPAs receive quickly and efficiently, often without the need to change their own code.

More detailed documentation with instructions is required over and above that proposed in backbone guidance and data standards – however, it could be hosted alongside either and thus incurs no additional hosting cost.

**Technical Implications**

* Removes all the technical onus on the LPAs to create their datafiles. 
* Removes all the design onus on the LPAs for displaying their visualisations. (Some technical knowledge required to follow new instructions – but those familiar with maintaining their websites should have the capabilities.)
Thus includes even more LPAs.
* All the technical and design onus is still on the LPAs for running processes.
* Increased development time required centrally by DLUHC, i.e. to develop the client-side visualisation tools. 

**Policy Implications**

* Simple requirement on policy to indicate data file requirement including enforced update periods.
* Requirement could be introduced for exact visualisation standards.
* Still no restriction on innovation for those already using other technology.

**User Implications**

* Further reduces room for error with data and thus less back and forth with planning data.
* Makes the visualisations consistent and uniform, e.g. every LPA’s timetable will look the same.
* LPA Web Teams need to interact with new documentation.

**Cost Implications**

* In terms of hosting, there is no additional cost to DLUHC as serving visualisations from a CDN connected to public repositories is free.
* Increased development and maintenance cost required by DLUHC.
* Decreased cost on Federated 2b for LPAs, due to much less design required and even less time spent on the data feedback process.
* No additional cost associated with LPA hosting as it would be re-using existing infrastructure.

## Scenario: Federated 4
<img align="right" src="https://github.com/digital-land/plan-making/assets/93914515/94346380-7468-4b68-8a66-f504aed8cb65"/>
Figure 6 - Federated 4

This scenario introduces the next set of capabilities: processing tools. 

Generally, some of the processing tools require more than just client-side code like the visualisations in Federated 3 above. In other words, some form of storage and/or server-side functionality is required in order to operate effectively. 

This does come down to individual service requirements, e.g. only storage is required to collect site submissions, but if there is a requirement to update previously submitted submissions then a serverless function may be required to do some authentication.

As with Federated 3 above, more detailed documentation with instructions is required over and above that proposed in backbone guidance and data standards – however, it could be hosted alongside either and thus incurs no additional hosting cost.

**Technical Implications**

* Removes all the technical onus on the LPAs to create their datafiles. 
* Removes all the design onus on the LPAs for displaying their visualisations.
(Some technical knowledge required to follow new instructions – but those familiar with maintaining their websites should have the capabilities.)
Thus includes even more LPAs.
* Removes all the design onus on the LPAs for running processes.
(Some technical knowledge required to follow new instructions – but those familiar with maintaining their websites should have the capabilities.) Thus includes even more LPAs if they are familiar with cloud services.
* Increased development time required centrally by DLUHC, i.e. to develop the client-side processing tools and write documentation. 
* Many of the component pieces could be built on open platforms where the data would also be open - BUT if there is any personal data (e.g. site submission contact details) then data at this stage must be securely hosted on the LPA owned data store.

**Policy Implications**

* Simple requirement on policy to indicate data file requirement including enforced update periods.
* Requirements could be introduced for exact visualisation standards, or at the very least, recommended standards and exemplars.
* Requirements could be introduced for exact process standards, or at the very least, recommended standards and exemplars.

**User Implications**

* Further reduces room for error with data and thus less back and forth with planning data.
* Makes both visualisations and process consistent and uniform, e.g. every LPA’s Site Suggestions system will look the same.
* LPA Web Teams need to interact with new documentation.

**Cost Implications**

* In terms of hosting, there is no additional cost to DLUHC as serving visualisations from a CDN connected to public repositories is free.
* Increased development and maintenance cost required by DLUHC.
* Decreased cost on Federated 3 for LPAs, due to much less design required both visually and for processes and even less time spent on the data feedback process as lots of it is self-contained.
* There could be some initial small additional costs for some LPAs, but most could re-use existing infrastructure.

## Scenario: Hybrid 1
<img align="right" src="https://github.com/digital-land/plan-making/assets/93914515/00b0233d-acb0-434d-86fd-7f9a9a205422"/>
Figure 7 - Hybrid 1

This scenario is essentially the same as Federated 4, but DLUHC hosts the cloud storage and server-side functionality. 

The process tools would need to include a registration process for authorisation and filtering of the data storage. 

This data storage could be provided as part of the PDP or entirely separate.

**Technical Implications**

* Removes all the technical onus on the LPAs to create their datafiles. 
* Removes all the design onus on the LPAs for displaying their visualisations.
(Some technical knowledge required to follow new instructions – but those familiar with maintaining their websites should have the capabilities.) Thus includes even more LPAs.
* Removes all the design onus on the LPAs for running processes.
(Some technical knowledge required to follow new instructions – but those familiar with maintaining their websites should have the capabilities.)
Thus includes even more LPAs then Federated 4 as no knowledge of cloud services is required.
* No increased development time required centrally by DLUHC, just the requirement varies slightly. 
* Many of the component pieces could be built on open platforms where the data would also be open - BUT if there is any personal data (e.g. site submission contact details) then data at this stage must be securely hosted on the DLUHC owned data store.

**Policy Implications**

* Simple requirement on policy to indicate data file requirement including enforced update periods.
* Requirements could be introduced for exact visualisation standards, or at the very least, recommended standards and exemplars.
* Requirements could be introduced for exact process standards, or at the very least, recommended standards and exemplars.

**User Implications**

* Removes room for error with data as it is all held centrally.
* Makes both visualisations and process consistent and uniform, e.g. every LPA’s Site Suggestions system will look the same.
* LPA Web Teams need to interact with new documentation, but less so than with Federated 4.

**Cost Implications**

* In terms of hosting, there is additional cost to DLUHC for the cloud services, but sharing these across LPAs allow for reduced costs for each LPA that uses the service and ultimately once a certain number of LPAs join, the additional cost for the next LPA is negligible.
* Increased development and maintenance cost required by DLUHC.
* Decreased cost on Federated 3 for LPAs, due to much less design required both visually and for processes and even less time spent on the data feedback process as lots of it is self-contained.
* No additional cost associated with LPA hosting as it would be re-using existing infrastructure.
 
## Scenario: Federated 5
<img align="right" src="https://github.com/digital-land/plan-making/assets/93914515/3beefc08-867f-42a5-ba19-c4263aadb060"/>
Figure 8 - Federated 5

This scenario takes all the service(s) and wraps them up into what is called a self-hosted platform. This means that each individual LPA completely hosts all the functionality and resources required. 

However, the platform itself is developed and moderated (esp. in terms of it being open source) by DLUHC. 

This is like the way LocalGov Drupal operates, and it would even be an option to develop the services as part of the LocalGov Drupal library of tools. There are two options even for this, develop wholly Drupal only Custom Modules, or build wrappers for the tools created in the previous Federated scenarios. Building wrappers means that the tools hosted in CDNs mentioned above would still be available to other CMSs and in-house development but the recommendation for low capability LPAs would be to use Drupal. However, these tools would also work without the wrappers so developing a wrapper might not be necessary if there are good instructions

**Technical Implications**

* Removes all the technical onus on the LPAs to create their datafiles. 
* Removes all the design onus on the LPAs for displaying their visualisations.
* Removes all the design onus on the LPAs for running processes.
* Removes most of the technical onus on the LPAs in its entirety, if the installation process is made as simple as possible or if DLUHC operates a “we’ll install if for you” service (this is an even closer steppingstone to hybrid 2).
(However, there is a level of technical maintenance required.)
* Thus includes even more LPAs then Federated 4 as there is potentially less instructions and knowledge required.

**Policy Implications**

* Simple requirement on policy to indicate data file requirement including enforced update periods.
* Requirements could be introduced for exact visualisation standards, or at the very least, recommended standards and exemplars.
* Requirements could be introduced for exact process standards, or at the very least, recommended standards and exemplars.
* However, these recommendations could absolutely be made more straightforward given that the platform would be self-contained, and data would not need to move in and out of separate services.

**User Implications**

* Removes room for error with data as it is all coherently held in one place for each LPA.
* Makes both visualisations and process consistent and uniform, e.g. every LPA’s Site Suggestions system will look the same.
* LPA Web Teams need to interact with new documentation, but less so than with Federated 4 and Hybrid 1.

**Cost Implications**

* In terms of hosting, there is no additional cost to DLUHC for the cloud services and can fall back to operating everything in free tiers (if necessary).
* Increased development and maintenance cost required by DLUHC.
* Decreased cost on Federated 4 and Hybrid 1 for design, process and maintenance.
* There could be increased additional cost associated with LPA hosting as it may not be re-using existing infrastructure, e.g. if they don’t already have LocalGov Drupal but we recommended that they do, or if it was just a new platform then it would need cloud services like LocalGov Drupal also does.

## Scenario: Hybrid 2
<img align="right" src="https://github.com/digital-land/plan-making/assets/93914515/7b24a7fb-a672-45e1-a388-05e2da5442c6"/>
Figure 9 - Hybrid 2

This scenario is a halfway house between Federated 5 and Centralised. This is because here DLUHC presents the platform as a “one stop shop” where all the services reside but ultimately the data, and potentially all visualisations, are still publishable output artefacts that would be presented by LPAs on their own websites. 

The improvement here is that certain CMSs could be automatically hooked in so that they could publish at the click of a button. In this scenario, the LPAs are still responsible for the state of the published data and thus it doesn’t preclude the use of external PropTech solutions if the data standards are followed (NB. This is the case for all scenarios above).

**Technical Implications**

* Removes all the technical onus completely. 
* Removes all the design onus on the LPAs for displaying their visualisations.
* Removes all the design onus on the LPAs for running processes.
* Thus includes even more LPAs than all previous options as there is no technical instructions to follow – just built in services for creating and publishing.

**Policy Implications**

* Simple requirement on policy to indicate data file requirement including enforced update periods.
* Requirements could be introduced for exact visualisation standards, or at the very least, recommended standards and exemplars.
* Requirements could be introduced for exact process standards, or at the very least, recommended standards and exemplars.
* However, these recommendations could absolutely be made more straightforward given that the platform would be self-contained, and data would not need to move in and out of separate services.

**User Implications**

* Removes room for error with data as it is all coherently held in one place for each LPA.
* Makes both visualisations and process consistent and uniform, e.g. every LPA’s Site Suggestions system will look the same.
* LPA Web Teams would only need to provide the appropriate credentials to allow publishing to their sites.

**Cost Implications**

* In terms of hosting, there is additional cost to DLUHC for the cloud services, but only slight in excess of Hybrid 1.
* Further increased development and maintenance cost required by DLUHC, esp. to support publishing functionality.
* Removes cost on LPAs compared to Federated 4, Federated 5 and Hybrid 1 for design, process and maintenance.
 
## Scenario: Centralised
<img align="right" src="https://github.com/digital-land/plan-making/assets/93914515/38c3e691-ec3f-4b47-908f-66b9bbabe327"/>
Figure 10 - Centralised

As mentioned in previous documents this could be called “Digital Local Plans as a Platform”. A fully centralised solution would likely be an all-encompassing scalable cloud-based website using the GDS Design System, a robust backend and an appropriate data storage solution for the creation, reviewing, publishing, searching, and viewing of local plans. This would have to be fully funded, researched, specified and designed from the ground up. 

It could work similarly to, or even be integrated with, the existing PlanX capabilities and infrastructure or entirely independently as a central GOV.UK service like the [Tax Service.](https://www.tax.service.gov.uk/) These could be identified as a Centralised 1 and 2 pair of scenarios. Generally, these scenarios are architecturally the same, but with a slight variation in their operation model.

**Technical Implications**

* Given the existence of the Planning Data Platform, this is a viable solution for the future.
* However, there are likely many steppingstones that can be taken before reaching its full potential, i.e. all the other options above. 
* It would also be worth considering the existing PropTech market’s software and how that may be used in conjunction with the set of services provided by DLUHC on the platform. They would have to update their systems heavily in order integrate with the central platform.
* This platform would also need to follow Technical Design Authority processes and constraints over code base, modules used, security implementations, pen testing etc.
* This is a time-consuming process and may preclude any small independent services being produced to help in the meantime (as all resource would be required to work on the central platform).

**Policy Implications**

* Policy would have to stipulate that everything had to go through this central platform. 
* Increased liability/risk on DLUHC of holding all the data and maintaining the processes.
* Political risk of being seen as too prescriptive. 

**User Implications**

* Makes everything uniform and consistent but restricts individualism between LPAs.
* Disincentivises those wanting to be innovative.

**Cost Implications**

* All development and hosting will fall to DLUHC to fund. 
* Complete removes all technical, design, and hosting costs from LPAs.
* Everyone would have to be trained to use the new platform.

# Summary 
The intent of the above scenarios is to give a generalised view on technical, policy, user and cost implications. In practice, each service or sub-service may be wanting to use a particular scenario depending on the circumstances and the research in each area.

## An incremental approach
We have provided an overview of all hosting scenarios here for consideration when looking at individual services or sub-services as part of the ongoing Local Plan based discoveries, alphas and betas. This can actually be seen as a flexible incremental approach to hosting within the overall operating model.

![image](https://github.com/digital-land/plan-making/assets/114409037/2b9e0b95-1f64-4597-9541-2be80700571a)
Figure 11 - Overview.

# Conclusions
Independently, each of the scenarios above has its own merits. If we want to take out several categories discussed throughout the document in terms of best to worst, we might use the following evaluation criteria: 

* **DLUHC Cost**: _More cost in terms of hosting, development and maintenance to DLUHC_ being **Worst**; less cost **Best**.
* **DLUHC Technical Complexity**: _More technical development and maintenance required by DLUHC_ being **Worst**; less being **Best**.
* **LPA Cost**: _More cost in terms of hosting, development and maintenance to LPA_ being **Worst**; less cost **Best**.
* **LPA Technical Complexity**: _More technical development and maintenance required by LPAs_ being **Worst**; less being **Best**.
* **LPA Inclusivity**: _Scenario includes more LPAs through ease of use and integration_ being **Best**, including less being **Worst**.
* **LPA Freedom**: _Allowing more freedom for design of presentation and process_ (i.e. LPAs can continue doing thing the way they currently do) is **Best**; less freedom **Worst**.
* **Presentation Consistency**: _Presenting data in a more consistent way to the end user_ is **Best**; less consistency is **Worst**.
* **Process Consistency**: _Processing data, timelines and step-by-steps in a more consistent way_ is **Best**; less consistency is **Worst**.
* **PropTech Inclusivity**: _Including more PropTech innovation and integration_ being **Best**, including less being **Worst**.

**NOTE:** _Technical Feasibility and Operability are just two considerations - user desirability, usability, and viability for the organisation are other key criteria. DLUHC needs to make a decision for each individual instruction, tool, or service._

This gives us the following table.

![image](https://github.com/digital-land/plan-making/assets/114409037/ec4fedbc-ee1a-48b7-9d8b-c475540da7e6)
Figure 12 - Evaluating costs and benefits

This table is here to drive and enable discussion. Business decisions need to be made for the following questions:

* Which scenario is most likely to achieve my goals?
* What is the best course of action?
* Which scenario is most beneficial?

However, it’s important to remember that given each option really does build upon the previous there is flexibility around the approach for each given service, sub-service or product. There may also be a downside in doing each service differently: additional overhead, but this is reduced given the stepping-stone approach. There are also several observations which can help us answer those sorts of questions above.

**Observations:**

* Low DLUHC cost scenarios are good while DLUHC itself has low digital capability readily available. There are a lot of different services we can prototype using F2a, F2b and F3 as the basic approaches where DLUHC can host for free.
* In simple terms, F4, F5, and H1 are best as they contain the least red and in the grander scheme provide the most flexibility, i.e.
  * they don’t step on the toes of tools and processes that LPA are currently using or may want to use,
  * and, still provide tools and processes that raise the floor for low digital maturity LPAs.
  However, there is potential to exclude some LPAs either via cost due to change requests or simply through technical ability.
* While it might be appropriate to aim for F4 due to the cost sharing between DLUHC and LPAs, the jump up in lowering the technical complexity for LPA in H1 is substantial.
  * It also means that changes locally remain just to individual websites and do not require any additional services which may hike the price of change requests for those in long-running contracts with third parties.
* User research has shown a less favourable opinion on the self-hosted platforms as suggested in F5 due to the overhead of maintenance at LPAs over and above their normal services.
  * All the other scenarios require much less maintenance by the LPA. Centralised and H2 because they are hosted by DLUHC. F1 to F4 because it’s done with a distributed model.
* Individual LPA IT Policy/Strategy may come into play in all the non-Centralised scenarios, thus co-design is important.
* Centralised could work similarly to, or even be integrated with, the existing PlanX capabilities and infrastructure or entirely independently as a central GOV.UK service like the Tax Service. 
  * These could be identified as a Centralised 1 and 2 pair of scenarios. Generally, these options are architecturally the same, but with a slight variation in the overall operating model.
  * Opting for a fully centralised approach upfront could rule out many of the other options and could incur significant DLUHC costs and require hiring and setting up a team. However, this is dependant on the operating model. 
  * At this stage of the work, we would not recommend this because the benefits that this approach could bring do not yet justify the costs and narrowing down the other scenarios.
* More co-design work is needed with LPAs in the next phase of activity to build out the benefits of some of these approaches and understand the adoption implications.

**Business decisions will need to be made about the preferred hosting for each individual service or sub-service.**

# Final Words
Hosting scenarios that are less complex for LPAs to use require more complexity (and cost) for DLUHC to build (and maintain). Different services will have different user needs and existing workflows that complicate what LPAs need and can do. We can also group these into 5 at a higher architectural level.

![image](https://github.com/digital-land/plan-making/assets/114409037/5a5a270e-ff96-4e1a-86e1-92a94332b401)
Figure 13 - Trade-offs for government and LPAs

These options could be used as a stepping-stone approach where the overall service adds more and more capabilities and there is great flexibility in terms of delivery and development as we learn more and gain greater understanding and certainty. We can stay light and low cost with an aim to do more as time goes on. More co-design work is needed with LPAs in the next phase of activity to build out the benefits of these approaches and understand the adoption.

![image](https://github.com/digital-land/plan-making/assets/114409037/6c7c208f-125a-40fa-90b6-e4d63d05ffe6)
Figure 14 - An incremental approach

Vertical slices of the whole Local Plans service could be achieved through small components that we can build for quick wins, while also building up to the most encompassing solutions. Business decisions will need to be made by DLUHC about the preferred hosting for each individual service or sub-service. And individual LPAs would also be able to decide on which services or sub-services they use.
