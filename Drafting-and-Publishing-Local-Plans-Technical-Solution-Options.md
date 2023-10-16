This page is part of a series looking at possible technical solutions to digitising the local plan process. It should be understandable on its own, but it is recommended to also read the [Hosting Scenarios Overview](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview), to get an idea of how the different options fit within the bigger picture.
The focus of this page is to provide an overview of the technical solution options for Local Planning Authorities (LPAs) to create a local plan and host it on their local government websites. It will cover the different technical solutions, give an overview of the proof of concept built during the Alpha, and provide recommendations going forward into Beta.

# Background

Under the current Local Plan system, LPAs are required to publish a document that outlines:

* Site Allocations - where the council would like development to occur.
* Planning Policy - rules that people should follow if they want to build in that area.

Local Plans are not standardised, with LPAs drafting and publishing them in different ways, with many LPAs relying on a paper-based, manual process. This causes plan making to be a long and costly process, with low engagement and confidence in planning. This then leads to the local plan not being used and development goes in a different direction.

The main goals of introducing a new process for creating a local plan are:
* Making local plans simpler, faster and more accessible.
* Introducing a greater level of consistency between local plans.
* Enabling users of local plans to have increased confidence in the content.

This alpha investigated DLUHCs technical options, to help LPAs create and maintain a local plan - focusing particularly on the creation of a policy within a local plan.

# Technical Options

The technical options that were the focus of this alpha can be grouped into 3 categories:
* Tools and online instructions, including examples and data standards, to aid the creation of policy data.
* Strategies for storing policy data so it can be retrieved at a later date.
* Online Instructions and tools to visualise policy data on LPAs websites.

## Creation of Policy Data

Currently, many LPA policies are stored in formats such as PDFs - which are not machine readable. This makes it difficult to monitor policies nationally, as the data would need to be manually extracted and input into the [Planning Data Platform](https://www.planning.data.gov.uk/about/) (PDP). Furthermore, the data is not standardised, so it can be interpreted differently by different people. For example, without a data standard, the date 10-09-2023 could be interpreted as either the 10th of September or the 9th of October.

A [draft specification](https://digital-land.github.io/specification/specification/development-plan/) data standard for a development plan currently exists, with the intention to be published as an official data standard under the LURB. With this new standard, the data produced by each LPA should be standardised and in an open data format. This will make policies both consistent and machine readable.
There are a range of options for how LPAs could create policies in this new data format. They could create it manually, using online instructions and examples provided by DLUHC, which help them produce accurate data. Alternatively, DLUHC could provide a tool or website to help LPAs generate this data. This could validate that the data LPAs submit is correct, meaning data standards would be more robustly enforced.

### Online Instructions and Data Standards

This solution aligns with the [Federated 1](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-1) hosting option. It would be very similar to what currently exists, but with new online instructions, examples and data standards published under the LURB. These new data standards would make policy data more standardised across the different LPAs.

DLUHC could publish these instructions and data standards to their existing websites at no extra cost. LPAs would go to the DLUHC website and read the instructions and examples, after which they would use that information to create their own policy data file. Unless the LPA had custom software, the process of creating the data file would be entirely manual. This manual process would put greater technical onus on lower skilled/resourced LPAs (especially when creating GIS data), as they may be unfamiliar with the data format or the standards.

Manual data creation would also increase the risk of errors in the data. Without any additional software to validate the data, it would have to be checked by hand. If there are errors with the data, it may get detected when it is submitted to the PDP as part of the national data. This would mean the LPAs could be informed of the errors and given the opportunity to rectify them. However, this would require a back-and-forth to correct and resubmit the data, making it a burden of both the LPA and the PDP.

To achieve consistency and allow for national tracking, online instructions and data standards is a bare minimum of what needs to be provided. All of the other solutions below build upon this idea, with the addition of tools/software to help with creating policies.

### Downloadable Tools

This solution aligns with the [Federated 2a](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-2a) hosting option. It would build upon the online instructions and data standards, by also providing a code-based tool to help LPAs validate their policy data. This tool could be made freely available to all LPAs, by hosting it in a public repository on the Digital Land GitHub instance.

LPAs would go to the DLUHC hosted website and read the instructions and examples, after which they would use that information to create their own policy data file. They could then download the tool (the download could be linked to from the online instructions) and run it to validate their data. The checks performed by the tool would ensure that the file meets the data standards e.g. dates are in the right format. If there are errors with the data, a message could be displayed, explaining to the user what needed to be changed. After the data has been corrected, the tool could be run again to verify there are no more errors.

Using a tool to validate the data that LPAs create would reduce the likelihood of errors - assuming that LPAs actually run the tool. While this would reduce the technical onus on LPAs, having to download and run the tool (potentially from the command line) may still be challenging for lower/resourced LPAs.

### DLUHC Hosted Website

This solution aligns with the [Federated 2b](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-2b) onwards hosting options. It would build upon the online instructions and data standards, by also providing a DLUHC hosted website to help LPAs create and validate their policy data. The website could be hosted on existing DLUHC infrastructure, or via free hosting options such as GitHub pages.

LPAs would go to the DLUHC hosted website and read the instructions and examples, after which they would follow a link to a form where they can input the relevant policy information. Once the form is complete, the policy data file would be created by the website, with all of the information in the correct format. The data could also be reuploaded into the form, prepopulating all of the fields, allowing small edits to be made to update the policy.

By having a form hosted on a website, the technical onus on LPAs would be greatly reduced. This is especially true for GIS information, such as the area a policy applies to. The form could validate the information provided in real time, then if the data is invalid, provide helpful error messages. Plus, the form will output the file in the correct format, reducing the need for the LPA to understand how to structure the data.

### Content Management System

This solution aligns with the [Federated 5](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-5) & [Hybrid 2](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-hybrid-2) hosting options. It would build upon the online instructions and data standards, by also providing a form within a content management system (CMS), to help LPAs create and validate their policy data. This would be implemented as a library for an existing CMS e.g. [LocalGov Drupal](https://localgovdrupal.org/).

LPAs would go to the DLUHC hosted website and read the instructions and examples for how to create a policy. After which they would then go into their CMS and complete the policyform. The form would validate that the information provided is valid, or provide helpful error messages if not. Once the form has been completed, publishing that to the LPAs website could be as simple as clicking a button - depending on the CMS.

Most content management systems have the majority of the functionality needed to build the policy form. The only missing component would be the ability to handle GIS data. If the form has an interactive map (for LPAs to draw an area which a policy applies to), it would have to be built as a custom component or module.

A CMS would greatly reduce the technical onus on LPAs, by allowing them to easily create, update and publish policies. However, the number of LPAs that could use this system would be limited to those that are using the same CMS that DLUHC choose to support. For example, if the CMS was LocalGov Drupal, only LPAs using LocalGov Drupal would benefit. One solution would be for DLUHC to provide both a hosted webform and a CMS component/module. This would mean maintaining two systems, but would support the maximum number of LPAs.

## Storage of Policy Data

After an LPA has created a policy, the data file needs to be preserved. This will allow it to be visualised on the LPAs website, as well as edited to reflect updates in progress. There are two approaches for storing data, these are federated and centralised. Federated data storage would mean each data file would be stored by the LPAs on their own systems. Centralised storage would mean each data file would be stored on infrastructure owned and maintained by DLUHC.

### Federated Data Storage

This solution aligns with the [Federated 1](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-1), [2a](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-2a), [2b](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-2b), [3](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-3) & [4](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-4) hosting options. Each LPA would be responsible for storing and maintaining their policy data files. If using a form to generate the policy, once completed, the form would download the data file onto the LPAs computer. Finally, to display that information on the LPAs website, they would have to give their web team a copy of the data file to then visualise.

Having the data stored on each LPAs computer removes the risk/liability to DLUHC, as they would not be responsible for data loss. It would also remove the need to have dedicated people within DLUHC to manage and maintain the storage. Furthermore, there would be no need for a login/authentication system, as the data would only be accessible on the computers within the LPA.

However, this solution does have some limitations. By storing the data file on the LPAs computer, it becomes more difficult to share the data within an LPA. Plus, if the data does get shared, any changes made to one file will not be synced with other copies. Over time this will increase the risk of information becoming incorrect or outdated. Moreover, data is more likely to get lost or deleted from an LPAs file system - especially with lower skilled/resourced LPAs, who may not be confident managing multiple versions of files.

### Centralised Data Storage

This solution aligns with the [Hybrid 1](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-hybrid-1) & [Centralised](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-centralised) hosting option. DLUHC would be responsible for storing and maintaining each LPAs policy data files. If using a form to generate the policy, once completed, the form would save the data file to DLUHC infrastructure. To display the information on their website, the LPAs web team would have to retrieve the file from DLUHCs infrastructure.

Not having the data stored on each LPAs computer removes the risk of data becoming out of sync. This is due to their only ever being one central copy of the data; any changes made would be applied to this same file and instantly visible to everyone. Also, there would be no risk of data being lost by the LPAs, as they would not have a copy of the data in the first place.

With DLUHC storing and maintaining the policy data files, they would have to accept the risk/liability of having each LPAs data. DLUHC would also need to have dedicated people to manage and maintain the storage. Managing this storage would include providing each LPA with access to their data via authentication. Authentication could be achieved by making LPAs provide a username and password, but it would also have to restrict what can be seen to individual LPAs, as well as who can view/edit the data.

## Visualisation of Policy Data

By introducing a new data standard for policy data, it will be machine readable and easier to track nationally. However, a data format such as Comma-Separated Values (CSV) or JavaScript Object Notation (JSON) is difficult for humans to read. To make this information easily accessible and understandable, each LPA will have to convert their data into a more visual format. This visualisation can then be published to the LPAs website, making the policy both easily understood and accessible to the public.

DLUHC has several options for LPAs to produce a visualisation of their policies. They could just provide the online instructions and data standards, leaving the visualisation up to the individual LPAs and their web teams. Alternatively, DLUHC could provide a component or module that LPAs could use on their website - taking the data file and displaying it in a more visual format.

### Online Instructions and Data Standards

This solution aligns with the [Federated 1](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-1) hosting option. It would be very similar to what currently exists, but with new online instructions, examples and data standards published under the LURB. DLUHC would not provide any tools to help LPA visualise their data, each individual LPA would be responsible for converting the data into a more visual format.

Leaving the data visualisations up to each LPA would result in cosmetic differences in presentation. However, the underlying data would be in a consistent format across all LPAs (due to the data standards), thus improving the consistency of the type of information displayed.

Having to create a new visualisation may prove challenging for lower skilled/resourced LPAs. If they currently publish policies as a PDF, they may struggle to create a new web based display of the policy. This would be less of a challenge for LPAs that already display policies on their website, but it would still require work to convert to the new data format.

### CDN Policy Component

This solution aligns with the [Federated 3](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-3), [4](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-4) & [Hybrid 1](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-hybrid-1) hosting options. DLUHC would distribute a visualisation component that LPAs could use to display policy data on their websites. A content delivery network (CDN) could be used to freely distribute the component, LPAs would then add the policy to their website via small code snippets. Online instructions and examples could be published in addition to the component, showing how to incorporate it into existing LPA websites.

Providing a component to visualise policy data would reduce the technical onus on lower skilled/resourced LPAs, as they would not be forced to create their own. But, using the component would not be mandatory either, more skilled/resourced LPAs would be free to innovate and create their own visualisations if desired. Furthermore, the component could be built to support customisation, allowing LPAs to modify its appearance to better match their own website.

Distributing the component via a CDN means it could be added to almost any existing LPA website. The code snippets to display the policy would be static - the only change that would ever be needed, would be to give the component a new/updated policy file. CDN distribution also means, any updates DLUHC makes would automatically be rolled out to all LPAs using the component.

### Native Content Management System Module

This solution aligns with the [Federated 5](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-5) & [Hybrid 2](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-hybrid-2) hosting options. It is similar to the CDN Policy Component solution, but the visualisation would be distributed via a CMS module instead of a CDN. This would be implemented as a library for an existing CMS e.g. [LocalGov Drupal](https://localgovdrupal.org/) and works in tandem with the CMS Data Creation solution.

LPAs would go into their CMS and complete a form to create a policy. Upon completion, the form would allow the LPA to publish the policy to their website. Depending on the CMS, this could be as simple as clicking a button.

A CMS would greatly reduce the technical onus on LPAs, by allowing them to easily create, update and publish policies. However, the number of LPAs that could use this system would be limited to those that are using the same CMS that DLUHC choose to support. For example, if the CMS was LocalGov Drupal, only LPAs using LocalGov Drupal would benefit. One solution would be for DLUHC to provide both a CDN component and a CMS component/module. This would mean maintaining two systems, but would support the maximum number of LPAs.

# Alpha Investigation and Proof of Concept

As part of the alpha an end-to-end proof of concept for a policy builder was built. This used an example data standard, then built upon that with tools for: data creation, storage and visualisation.

## Creation of Policy Data

To investigate how policy data files could be created, a PoC policy form was created to capture and out policy data. The form matched the UCD prototype designs and asked all questions on a single page. It showcased how a DLUHC hosted for could allow LPAs to create a brand new policy from scratch. It would also be possible to extend the functionality of the form, allowing previously created policy data to be uploaded into the form and edited.

<p align="center">
<kbd>
<img src="https://github.com/digital-land/plan-making/assets/47323438/37bb3656-fbf3-496d-8f8f-d9b67505c648" />
</kbd>
</p>

The pages on the form could be validated to ensure that LPAs provide information that meets data standards. For example, validating that dates are not in the past. If errors did occur, a message indicating that the data is invalid could be presented to the user, giving them instant visual feedback to help correct the data.

Once all of the questions in the form were answered, the user would be taken to a final page with a download button. Clicking this button would save a copy of the file to the user's computer.

## Storage of Policy Data

A federated data storage solution was used for the PoC. This options was explored because:

* Federated data storage is a less common and more difficult solution, therefore we wanted to test the validity of this approach.
* It was indicated that LPAs would likely want to retain control of their data, making a federated approach the more likely solution going into beta.

Federated storage proved to be an effective solution for the policy data file. The form would provide a download of the file, which would get saved onto the user’s computer. This file could then be used to publish a visualisation of the policy to a website.

While a federated solution was explored, this does not preclude using centralised storage. As part of other PoC work, centralised storage was also proven effective for managing form data. This approach kept data in a local cache and periodically synced the data with an s3 bucket-like storage. It was designed to be vendor agnostic, proving any cloud provided storage provider could be used.

The format of the data file was also an important consideration of the PoC work. The draft specification for a development policy currently requires Comma-Separated Values (CSV) as the policy file format. However, this format had several downsides when used in this PoC:

* Validation and processing the data was more difficult and mistakes were more likely to be introduced.
* Two files were needed to represent a full policy: one for the policy one for the policy area. This would make it more difficult for LPAs to manage the data in a federated storage solution.

Therefore, the format used in the PoC was JavaScript Object Notation (JSON) instead. This data format was both easier to validate than CSV data and it only needed one file to store all of the data. Despite the limitations discussed, CSV is still a valid format. Plus, it is not a binary choice between CSV and JSON, both formats could be supported if desired.

## Visualisation of Policy Data

The policy visualisation supported being added to an LPAs existing website via a CDN. The visualisation was built using a JavaScript library (React), so could be added to any existing HTML web page or CMS with small code snippets.

<p align="center">
<kbd>
<img src="https://github.com/digital-land/plan-making/assets/47323438/68771ab6-dff5-4258-b8b0-c77a68912a74" />
</kbd>
</p>

The steps needed would be as follows:

Inject the DLUHC code into an existing webpage or CMS via the CDN:
```
<head>
  <script type="module" src="https://cdn.jsdelivr.net/dluhc.js"></script>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/dluhc.css" />
</head>
```

Render the policy component with the data file:
```
<body>
  <div id="policy" role="main"></div>
  <script type="module">
    window.DLUHC.renderPolicy(
      {
        schemaFilepath: "/public/policy.json",
      },
      document.getElementById("policy")
    );
  </script>
</body>
```

All of this code is static, so can be copied from online instructions and examples. The only parts that would need to change would be the configuration options, such as the location of their policy data file.

# Technical Recommendations
Every option discussed is technically feasible, but has different benefits and downsides. Therefore, a recommendation depends on what criteria are most important. The options presented are not final, they can be built upon as incremental steps to reach a specific goal. Based on the findings from the alpha investigation, some recommendations can be made as next steps for Drafting and Publishing Local Plans.

The PoC proves there is a scalable technically viable solution for policy that can incorporate maps into forms. This can be built into any of the hosting options from Federated 2b up to Centralised. The data findings demonstrate that there is a wide variety of possible models that could fit policy but refinement is required, especially around controlled lists, e.g. policy themes.

Recommendation would therefore be to create a way to work with LPAs in order to refine possible data standards and the way that data is captured. Making it available to LPAs so that we can do co-design work and better understand if this implementation can really help them meet that new policy criteria and where the immediate pitfalls are. This would involve progressing to an additional alpha where a prototype “research tool” is created, acting as a starting point for gathering policy data from LPAs.
