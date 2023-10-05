# Introduction 
This document intends to provide an overview of hosting options for consideration when looking at services or sub-services as part of the ongoing Local Plan based discoveries, alphas and betas. 

## Disclaimer 
This document is open to change. It is a work-in-progress and could be built up over time to become more robust pending further research.

# Background
There is existing [guidance for plan making](https://mcas-proxyweb.mcas.ms/certificate-checker?login=false&originalUrl=https%3A%2F%2Fwww.gov.uk.mcas.ms%2Fguidance%2Fplan-making%3FMcasTsid%3D20892&McasCSRF=b9fbf34d1a7da3b26052337962078c6891ce81778dfebf20052db68f653058be), however, there is currently no existing centrally based tools to assist plan makers with production and publication of their local plans. 
 
The [original research](https://mcas-proxyweb.mcas.ms/certificate-checker?login=false&originalUrl=https%3A%2F%2Fdocs.google.com.mcas.ms%2Fpresentation%2Fu%2F0%2Fd%2F111e1LIZfljAZPk4NdNZdJl1vQqRHYGd7Xy0N_SjTeR0%2Fedit%3FMcasTsid%3D20892&McasCSRF=b9fbf34d1a7da3b26052337962078c6891ce81778dfebf20052db68f653058be%22%20\t%20%22_blank&McasTsid=20892) considered the increasing fidelity and complexity of the digital local plan product format. There are several prototypes that only demonstrate the viewing possibilities, given the local plan has already been written and the data provided to DLUHC, and doesn’t consider any of the plan-making processes.  
 
The new team have been researching, discovering, prioritising and designing new ways that DLUHC can help LPAs, PINs and the wider community (developers/landowners/general public) with the plan-making process.

As part of the research included looking at existing offerings from DLUHC, there is also some background on Planning Data Platform, Plan X and LocalGov Drupal below.

## Conceptual Solution Overview  
A previous document titled “Conceptual Solution Overview” first introduced some of the options at a higher level. 

This previous document was then expanded upon in more detail using detailed diagrams (context and container). These can be found as image file in SharePoint.

## Proof of Concepts in SOW13 and SOW14
As part of the work conducted under statements of work for Selecting and Publicising Sites (SOW13) and Constructing Components of a Local Plan (SOW14), several Proof of Concepts (PoCs) have been developed. There were some important factors with regards to hosting options that were demonstrated in these PoCs: 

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
 
# Hosting Options
There are several hosting options, and they all fall under the banner of either federated, centralised or hybrid.

**Federated**: Using a federated architecture pattern that allows data and its processing to be organised and held by each individual LPA but uses standards for interoperability and information sharing designed by DLUHC.

**Centralised**: Using a centralised architecture pattern that sees all the functions, resources and data controlled by DLUHC (or a third party) on behalf of all the LPAs.

**Hybrid**: Using a mixture of mostly federated architecture, but where some of the resources and data is controlled centrally by DLUHC (or a third party) on behalf of all the LPAs.

Each option is accompanied by a diagram and uses the following key to demonstrate “as-is”, “added in a previous option” and “new to this option” items. Thus, indicating how moving through options replaces more and more of the as-is parts.

![image](https://github.com/digital-land/plan-making/assets/93914515/b217c0e1-4d3f-46c2-9eb0-e0df990f16a8)

Figure 1 - Options Diagram Key

 
## Option: Federated 1
Simply put this is the “Guidance with data standards” option. Technically this is building on what currently exists in terms of hosting and is very much like continuing the as-is option: DLUHC provided guidance and data standards with planning data collection. 

In summary this would, in terms of hosting, be:

* Online guidance for the planner, PINS and the public (including landowners and developers) that is targeted and legible to each user type to go on [www.gov.uk/guidance/plan-making](http://www.gov.uk/guidance/plan-making) (or new URL as appropriate) via the existing Whitehall Publisher process. 
* Online guidance with examples for technical staff creating and hosting the data files to go on [planning.data.gov.uk](https://github.com/digital-land/plan-making/wiki/planning.data.gov.uk). Formalising their specification for the standards needed in targeted areas, see [Specifications](https://digital-land.github.io/specification/specification/).

The guidance and data standards form the backbone of all the options.

![image](https://github.com/digital-land/plan-making/assets/93914515/a86a1d62-16ac-4478-9866-e64406c279d8)

Figure 2 - Federated 1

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

## Option: Federated 2a
In this option we see the addition of small independent tools provided by DLUHC. These would be intended to help with the creating and maintaining of data files that still must be presented for data collection. 

In terms of hosting this would likely include downloadable programmatic tools hosted in public repositories on the Digital Land GitHub instance. NB. This is in addition to the guidance hosted in Federated 1 above. This might include tools just simply to help with or establish data standards.

![image](https://github.com/digital-land/plan-making/assets/93914515/56bba27d-c54a-47b6-aa41-6edc76374a96)

Figure 3 - Federated 2a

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

## Option: Federated 2b
This option bares a resemblance to Federated 2a (hence the a and b nature of the numbering), but instead of small code-based tools, or even as well as, small independent web-based services would be provided and hosted by DLUHC. The difference here is instead of a code-based tool for generating or validating the data file, a web form is provided for creating and export the file(s) needed for data collection. 

In terms of hosting this would likely include small services hosted in public repositories on the Digital Land GitHub instance and served through GitHub Pages. Another option here is to have a separate deployment to a separate website provider, however, this would require more management and potentially some small extra cost. NB. This is in addition to the guidance hosted in Federated 1 above.

![image](https://github.com/digital-land/plan-making/assets/93914515/491a5a0b-d592-4b6e-b138-fe52ec97d3b9)

Figure 4 – Federated 2b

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

## Option: Federated 3
This option introduces more capabilities provided and hosted by DLUHC. Here we are introducing visualisation tools that can be used by LPA along with their generated data files. 

These tools are served in the form of client-side code that can be inserted into any web page and thus used on an LPAs website regardless of the CMS or in-house platform the LPA is using. 

A content delivery network (CDN) solution is required for this to work. However, there are multiple options that remain free continuously if connected to a public GitHub repository.

More detailed documentation with instructions is required over and above that proposed in backbone guidance and data standards – however, it could be hosted alongside either and thus incurs not additional hosting cost.

![image](https://github.com/digital-land/plan-making/assets/93914515/a6b34466-d709-4d54-b162-2c57e6e15815)

Figure 5 - Federated 3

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

## Option: Federated 4
This option introduces the next set of capabilities: processing tools. 

Generally, some of the processing tools require more than just client-side code like the visualisations in Federated 3 above. In other words, some form of storage and/or server-side functionality is required in order to operate effectively. 

This does come down to individual service requirements, e.g. only storage is required to collect site submissions, but if there is a requirement to update previously submitted submissions then a serverless function may be required to do some authentication.

As with Federated 3 above, more detailed documentation with instructions is required over and above that proposed in backbone guidance and data standards – however, it could be hosted alongside either and thus incurs not additional hosting cost.

![image](https://github.com/digital-land/plan-making/assets/93914515/94346380-7468-4b68-8a66-f504aed8cb65)

Figure 6 - Federated 4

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

## Option: Hybrid 1
This option is essentially the same as Federated 4, but DLUHC hosts the cloud storage and server-side functionality. 

The process tools would need to include a registration process for authorisation and filtering of the data storage. 

This data storage could be provided as part of the PDP or entirely separate.

![image](https://github.com/digital-land/plan-making/assets/93914515/00b0233d-acb0-434d-86fd-7f9a9a205422)

Figure 7 - Hybrid 1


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

 
## Option: Federated 5
This option takes all the service(s) and wraps them up into what is called a self-hosted platform. This means that each individual LPA completely hosts all the functionality and resources required. 

However, the platform itself is developed and moderated (esp. in terms of it being open source) by DLUHC. 

This is like the way LocalGov Drupal operates, and it would even be an option to develop the services as part of the LocalGov Drupal library of tools. There are two options even for this, develop wholly Drupal only Custom Modules, or build wrappers for the tools created in the previous Federated options. Building wrappers means that the tools hosted in CDNs mentioned above would still be available to other CMSs and in-house development but the recommendation for low capability LPAs would be to use the Drupal. However, these tools would also work without the wrappers so developing wrapper might not be necessary if there are good instructions.

![image](https://github.com/digital-land/plan-making/assets/93914515/3beefc08-867f-42a5-ba19-c4263aadb060)

Figure 8 - Federated 5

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

## Option: Hybrid 2
This option is a halfway house between Federated 5 and Centralised. This is because here DLUHC presents the platform as a “one stop shop” where all the services reside but ultimately the data, and potentially all visualisations, are still publishable output artefacts that would be presented by LPAs on their own websites. 

The improvement here is that certain CMSs could be automatically hooked in so that they could publish at the click of a button. In this scenario, the LPAs are still responsible for the state of the published data and thus it doesn’t preclude the use of external PropTech solutions if the data standards are followed (NB. This is the case for all options above).

![image](https://github.com/digital-land/plan-making/assets/93914515/7b24a7fb-a672-45e1-a388-05e2da5442c6)

Figure 9 - Hybrid 2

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
 
## Option: Centralised
As mentioned in previous documents this could be called “Digital Local Plans as a Platform”. 

A fully centralised solution would likely be an all-encompassing scalable cloud-based website using the GDS Design System, a robust backend and an appropriate data storage solution for the creation, reviewing, publishing, searching, and viewing of local plans. This would have to be fully funded, researched, specified and designed from the ground up. 

It could work similarly to, or even be integrated with, the existing PlanX capabilities and infrastructure or entirely independently as a central GOV.UK service like the [Tax Service.](https://www.tax.service.gov.uk/) These could be identified as a Centralised 1 and 2 pair of options. Generally, these options are architecturally the same, but perhaps there is a slight variation in functionality and management – local branding for example.

![image](https://github.com/digital-land/plan-making/assets/93914515/38c3e691-ec3f-4b47-908f-66b9bbabe327)

Figure 10 - Centralised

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
The intent of the above options is to give a generalised view on technical, policy, user and cost implications. In practice, each service or sub-service may be wanting to use a particular option depending on the circumstances and the research in each area.

There are a few levels to the way these options can be put together, and this first diagram indicates how more tools and services (i.e. functionality) can be added or how some functions and/or resources can be hosted differently to achieve different levels of interoperability and information sharing.

![image](https://github.com/digital-land/plan-making/assets/93914515/2b69d6e1-f88d-48f4-aa03-b4530308c822) 

Figure 11 - Flow of options from small changes to large changes

This could, therefore, be used as a stepping-stone approach where the overall service adds more and more capabilities and moves more central as feedback is received and actioned. It’s worth noting that it may not be necessary to choose one option over another as given this link between them, nothing needs to be set in stone at this stage and we can move between the options.

Vertical slices of the whole Local Plans service can be achieved through components that we can build small for quick wins while also building up to the most encompassing solutions.

# Conclusions
Each of the options above has its own merits. If we want to take out several categories discussed throughout the document in terms of best to worst, we might use the following.

* DLUHC Cost: 
More cost to DLUHC being Worst; less cost Best.
* DLUHC Technical Complexity: 
More complexity to DLUHC being Worst; less being Best.
* LPA Cost:
More cost to LPA being Worst; less cost Best.
* LPA Technical Complexity:
More complexity to LPA being Worst; less being Best.
* LPA Inclusivity:
Including more LPAs being Best, including less being Worst.
* LPA Freedom:
Allowing more freedom for design of presentation and process is Best; less freedom Worst.
* Presentation Consistency:
Presenting data in a more consistent way to the end user is Best; less consistency is Worst.
* Process Consistency:
Processing data, timelines and step-by-steps in a more consistent way to the end user is Best; less consistency is Worst.
* PropTech Inclusivity:
Including more PropTech innovation being Best, including less being Worst.

This gives us the following table.
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/LFRANC~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<link rel=themeData
href="file:///C:/Users/LFRANC~1/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/LFRANC~1/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>EN-GB</w:LidThemeOther>
  <w:LidThemeAsian>X-NONE</w:LidThemeAsian>
  <w:LidThemeComplexScript>X-NONE</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
  </w:Compatibility>
  <w:DoNotOptimizeForBrowser/>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="false"
  DefSemiHidden="false" DefQFormat="false" DefPriority="99"
  LatentStyleCount="376">
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 9"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="header"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footer"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index heading"/>
  <w:LsdException Locked="false" Priority="35" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of figures"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope return"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="line number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="page number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of authorities"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="macro"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="toa heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 5"/>
  <w:LsdException Locked="false" Priority="10" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Closing"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Signature"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="true"
   UnhideWhenUsed="true" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Message Header"/>
  <w:LsdException Locked="false" Priority="11" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Salutation"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Date"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Note Heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Block Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="FollowedHyperlink"/>
  <w:LsdException Locked="false" Priority="22" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Document Map"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Plain Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="E-mail Signature"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Top of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Bottom of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal (Web)"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Acronym"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Cite"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Code"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Definition"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Keyboard"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Preformatted"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Sample"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Typewriter"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Variable"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Table"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation subject"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="No List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Contemporary"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Elegant"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Professional"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Balloon Text"/>
  <w:LsdException Locked="false" Priority="59" Name="Table Grid"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Theme"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" QFormat="true"
   Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" QFormat="true"
   Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" QFormat="true"
   Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" QFormat="true"
   Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" QFormat="true"
   Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" QFormat="true"
   Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" SemiHidden="true"
   UnhideWhenUsed="true" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="TOC Heading"/>
  <w:LsdException Locked="false" Priority="41" Name="Plain Table 1"/>
  <w:LsdException Locked="false" Priority="42" Name="Plain Table 2"/>
  <w:LsdException Locked="false" Priority="43" Name="Plain Table 3"/>
  <w:LsdException Locked="false" Priority="44" Name="Plain Table 4"/>
  <w:LsdException Locked="false" Priority="45" Name="Plain Table 5"/>
  <w:LsdException Locked="false" Priority="40" Name="Grid Table Light"/>
  <w:LsdException Locked="false" Priority="46" Name="Grid Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="Grid Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="Grid Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="46" Name="List Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="List Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="List Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hashtag"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Unresolved Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Link"/>
 </w:LatentStyles>
</xml><![endif]-->
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin:0in;
	text-align:justify;
	line-height:115%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Arial",sans-serif;
	mso-fareast-font-family:Arial;
	color:#434343;
	mso-ansi-language:EN-GB;
	mso-fareast-language:EN-GB;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-family:"Arial",sans-serif;
	mso-ascii-font-family:Arial;
	mso-fareast-font-family:Arial;
	mso-hansi-font-family:Arial;
	mso-bidi-font-family:Arial;
	color:#434343;
	mso-font-kerning:0pt;
	mso-ligatures:none;
	mso-ansi-language:EN-GB;
	mso-fareast-language:EN-GB;}
.MsoPapDefault
	{mso-style-type:export-only;
	text-align:justify;
	line-height:115%;}
@page WordSection1
	{size:8.5in 11.0in;
	margin:1.0in 1.0in 1.0in 1.0in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
-->
</style>
<!--[if gte mso 10]>
<style>
 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Table Normal";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0in 5.4pt 0in 5.4pt;
	mso-para-margin:0in;
	text-align:justify;
	line-height:115%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Arial",sans-serif;
	color:#434343;
	mso-ansi-language:EN-GB;
	mso-fareast-language:EN-GB;}
</style>
<![endif]-->
</head>

<body lang=EN-US style='tab-interval:.5in;word-wrap:break-word'>
<!--StartFragment-->

<div align=center>



Option | DLUHC Cost | DLUHC Technical Complexity | LPA Cost | LPA Technical Complexity | LPA Inclusivity | LPA Freedom | Presentation Consistency | Process Consistency | PropTech Inclusivity
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Federated 1 | Best | Best | Worst | Worst | Worst | Best | Worst | Worst | Best
Federated 2a | Better | Better | Worst | Worst | Worse | Better | Worse | Worse | Better
Federated 2b | Better | Better | Worse | Worse | Worse | Better | Worse | Worse | Better
Federated 3 | Average | Average | Average | Worse | Average | Better | Average | Worse | Average
Federated 4 | Average | Average | Average | Worse | Average | Better | Better | Average | Average
Hybrid 1 | Worse | Average | Better | Average | Average | Better | Better | Average | Average
Federated 5 | Average | Worse | Average | Average | Better | Average | Better | Better | Average
Hybrid 2 | Worse | Worse | Better | Better | Better | Worse | Best | Best | Worse
Centralised | Worst | Worst | Best | Best | Best | Worst | Best | Best | Worst



</div>

<!--EndFragment-->
</body>

</html>

This table is here just to provide a discussion point and doesn’t necessarily provide a direct answer to questions such as:

* Which option is most likely to achieve my goals?
* What is the best course of action?
* Which option is most beneficial?

However, it’s important to remember that given each option really does build upon the previous there is flexibility around the approach for each given service, sub-service or product. There are also several observations which can help us answer those sorts of questions above.

**Observations:**

* Low DLUHC cost options are good while DLUHC itself has low digital capability readily available. There are a lot of different services we can prototype using F2a, F2b and F3 as the basic approaches.
* In simple terms, F4, F5, and H1 are best as they contain the least red and in the grander scheme provide the most flexibility, i.e. they don’t step on the toes of tools and processes that LPA are currently using or may want to use, but still provide tools and processes that raise the floor for low digital maturity LPAs.
* While it might be appropriate to aim for F4 due to the cost sharing between DLUHC and LPAs, the jump up in lowering the technical complexity for LPA in H1 is substantial. It also means that changes locally remain just to individual websites and do not require any additional services which may hike the price of change requests for those in long-running contracts with third parties.
* User research has shown a less favourable opinion on the self-hosted platforms as suggested in F5 due to the overhead of maintenance at LPAs over and above their normal services.
* Individual LPA IT Policy may come into play in all the options excluding Centralised.
* Opting for a fully centralised approach would rule out many of the other options and would incur significant DLUHC costs and require hiring and setting up a team. At this stage of the work, we would not recommend this option because the benefits that this approach could bring do not yet justify the costs and narrowing down the other options.
* More co-design work is needed with LPAs in the next phase of activity to build out the benefits of some of these approaches.



