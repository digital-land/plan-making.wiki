This page is part of a series looking at possible technical solutions to digitising the local plan process. It should be understandable on its own, but it is recommended to also read the [Hosting Options Overview](https://github.com/digital-land/plan-making/wiki/Hosting-Options-Overview), to get an idea of how the different options fit within the bigger picture.

The focus of this page is to provide an overview of the technical solution options for Local Planning Authorities (LPAs) to create timetables and host them on their local government websites. It will cover the different technical solutions, give an overview of the proof of concept built during the alpha, and provide recommendations going forward into beta.

# Background

Under the current Local Plan system, LPAs are required to publish a timetable within a Local Development Scheme (LDS) specifying the stages and timeframes for their preparation of a Local Plan. The LDS is not standardised, and LPAs are required to take the document to their Cabinet for approval before the LDS and timetable can be published. This means that timetables are rarely updated and LPAs are discouraged from making updates which would acknowledge delays.

As part of the [Levelling-up and Regeneration Bill](https://www.gov.uk/government/collections/levelling-up-and-regeneration-bill) (LURB), regulations will be updated to set clear timetables for plan production - with the expectation that they are produced within 30 months and updated at least every five years. The main goals of introducing a new timetable process are:

* Freeing up LPA time and resources
* Making it easier for the public to engage with the planning system
* Improving the ability to monitor Local Plan progress nationally.

This alpha investigated DLUHCs technical options, to help LPAs create and maintain timetables.


# Technical Options

The technical options that were the focus of this alpha can be grouped into 3 categories:
* Tools and online instructions, including examples and data standards, to aid the creation of timetable data.
* Strategies for storing timetable data so it can be retrieved at a later date.
* Online instructions and tools to visualise timetable data on LPAs websites.

## Creation of Timetable Data

Currently, many LPA timetables are stored in formats such as PDFs - which are not machine readable. This makes it difficult to monitor timetables nationally, as the data would need to be manually extracted and input into the [Planning Data Platform](https://www.planning.data.gov.uk/about/) (PDP). Furthermore, the data is not standardised, so it can be interpreted differently by different people. For example, without a data standard, the date 10-09-2023 could be interpreted as either the 10th of September or the 9th of October.

A [draft specification](https://digital-land.github.io/specification/specification/development-plan/) data standard for a timetable currently exists, with the intention to be published as an official data standard under the LURB. With this new standard, the data produced by each LPA should be standardised and in an open data format. This will make timetables both consistent and machine readable.

There are a range of options for how LPAs could create timetables in this new data format. They could create it manually, using online instructions and examples provided by DLUHC, which help them produce accurate data. Alternatively, DLUHC could provide a tool or website to help LPAs generate this data. This could validate that the data LPAs submit is correct, meaning data standards would be more robustly enforced.

### Online Instructions and Data Standards

This solution aligns with the Federated [1](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-1) hosting option. It would be very similar to what currently exists, but with new online instructions, examples and data standards published under the LURB. These new data standards would make timetable data more standardised across the different LPAs.

DLUHC could publish these instructions and data standards to their existing websites at no extra cost. LPAs would go to the DLUHC website and read the instructions and examples, after which they would use that information to create their own timetable data file. Unless the LPA had custom software, the process of creating the data file would be entirely manual. This manual process would put greater technical onus on lower skilled/resourced LPAs, as they may be unfamiliar with the data format or the standards.

Manual data creation would also increase the risk of errors in the data. Without any additional software to validate the data, it would have to be checked by hand. If there are errors with the data, it may get detected when it is submitted to the PDP as part of the national data. This would mean the LPAs could be informed of the errors and given the opportunity to rectify them. However, this would require a back-and-forth to correct and resubmit the data, making it a burden of both the LPA and the PDP.

To achieve consistency and allow for national tracking, online instructions and data standards is a bare minimum of what needs to be provided. All of the other solutions below build upon this idea, with the addition of tools/software to help with creating timetables.

### Downloadable Tools

This solution aligns with the Federated [2a](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-2a) hosting option. It would build upon the online instructions and data standards, by also providing a code-based tool to help LPAs validate their timetable data. This tool could be made freely available to all LPAs, by hosting it in a public repository on the Digital Land GitHub instance.

LPAs would go to the DLUHC hosted website and read the instructions and examples, after which they would use that information to create their own timetable data file. They could then download the tool (the download could be linked to from the online instructions) and run it to validate their data. The checks performed by the tool would ensure that the file meets the data standards e.g. dates are in the right format. If there are errors with the data, a message could be displayed, explaining to the user what needed to be changed. After the data has been corrected, the tool could be run again to verify there are no more errors.

Using a tool to validate the data that LPAs create would reduce the likelihood of errors - assuming that LPAs actually run the tool. While this would reduce the technical onus on LPAs, having to download and run the tool (potentially from the command line) may still be challenging for lower/resourced LPAs

### DLUHC Hosted Website

This solution aligns with the Federated [2b](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-2b) onwards hosting options. It would build upon the online instructions and data standards, by also providing a DLUHC hosted website to help LPAs create and validate their timetable data. The website could be hosted on existing DLUHC infrastructure, or via free hosting options such as GitHub pages.

LPAs would go to the DLUHC hosted website and read the instructions and examples, after which they would follow a link to a form where they can input the relevant timetable information. Once the form is complete, the timetable data file would be created by the website, with all of the information in the correct format. The data could also be reuploaded into the form, prepopulating all of the fields, allowing small edits to be made to update the timetable.

By having a form hosted on a website, the technical onus on LPAs would be greatly reduced. It could validate the information provided in real time, then if the data is invalid, provide helpful error messages. Plus, the form will output the file in the correct format, reducing the need for the LPA to understand how to structure the data.

### Content Management System

This solution aligns with the Federated [5](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-5) & Hybrid [2](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-hybrid-2) hosting options. It would build upon the online instructions and data standards, by also providing a form within a content management system (CMS), to help LPAs create and validate their timetable data. This would be implemented as a library for an existing CMS e.g. [LocalGov Drupal](https://localgovdrupal.org/).

LPAs would go to the DLUHC hosted website and read the instructions and examples for how to create a timetable. After which they would then go into their CMS and complete the timetable form. The form would validate that the information provided is valid, or provide helpful error messages if not. Once the form has been completed, publishing that to the LPAs website could be as simple as clicking a button - depending on the CMS.

A CMS would greatly reduce the technical onus on LPAs, by allowing them to easily create, update and publish timetables. However, the number of LPAs that could use this system would be limited to those that are using the same CMS that DLUHC choose to support. For example, if the CMS was LocalGov Drupal, only LPAs using LocalGov Drupal would benefit. One solution would be for DLUHC to provide both a hosted webform and a CMS component/module. This would mean maintaining two systems, but would support the maximum number of LPAs.

## Storage of Timetable Data

After an LPA has created a timetable, the data file needs to be preserved. This will allow it to be visualised on the LPAs website, as well as edited to reflect updates in progress. There are two approaches for storing data, these are federated and centralised. Federated data storage would mean each data file would be stored by the LPAs on their own systems. Centralised storage would mean each data file would be stored on infrastructure owned and maintained by DLUHC.

### Federated Data Storage

This solution aligns with the Federated [1](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-1), [2a](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-2a), [2b](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-2b), [3](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-3) & [4](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-4) hosting options. Each LPA would be responsible for storing and maintaining their timetable data files. If using a form to generate the timetable, once completed, the form would download the data file onto the LPAs computer. Finally, to display that information on the LPAs website, they would have to give their web team a copy of the data file to then visualise.

Having the data stored on each LPAs computer removes the risk/liability to DLUHC, as they would not be responsible for data loss. It would also remove the need to have dedicated people within DLUHC to manage and maintain the storage. Furthermore, there would be no need for a login/authentication system, as the data would only be accessible on the computers within the LPA.

However, this solution does have some limitations. By storing the data file on the LPAs computer, it becomes more difficult to share the data within an LPA. Plus, if the data does get shared, any changes made to one file will not be synced with other copies. Over time this will increase the risk of information becoming incorrect or outdated. Moreover, data is more likely to get lost or deleted from an LPAs file system - especially with lower skilled/resourced LPAs, who may not be confident managing multiple versions of files.

### Centralised Data Storage

This solution aligns with the Hybrid [1](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-hybrid-1) & (Centralised)[https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-centralised] hosting option. DLUHC would be responsible for storing and maintaining each LPAs timetable data files. If using a form to generate the timetable, once completed, the form would save the data file to DLUHC infrastructure. To display the information on their website, the LPAs web team would have to retrieve the file from DLUHCs infrastructure.

Not having the data stored on each LPAs computer removes the risk of data becoming out of sync. This is due to their only ever being one central copy of the data; any changes made would be applied to this same file and instantly visible to everyone. Also, there would be no risk of data being lost by the LPAs, as they would not have a copy of the data in the first place.

With DLUHC storing and maintaining the timetable data files, they would have to accept the risk/liability of having each LPAs data. DLUHC would also need to have dedicated people to manage and maintain the storage. Managing this storage would include providing each LPA with access to their data via authentication. Authentication could be achieved by making LPAs provide a username and password, but it would also have to restrict what can be seen to individual LPAs, as well as who can view/edit the data.

## Visualisation of Timetable Data

By introducing a new data standard for timetable data, it will be machine readable and easier to track nationally. However, a data format such as Comma-Separated Values (CSV) or JavaScript Object Notation (JSON) is difficult for humans to read. To make this information easily accessible and understandable, each LPA will have to convert their data into a more visual format. This visualisation can then be published to the LPAs website, making the timetable both easily understood and accessible to the public.

DLUHC has several options for LPAs to produce a visualisation of their timetable. They could just provide the online instructions and data standards, leaving the visualisation up to the individual LPAs and their web teams. Alternatively, DLUHC could provide a component or module that LPAs could use on their website - taking the data file and displaying it in a more visual format.

### Online Instructions and Data Standards

This solution aligns with the Federated [1](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-1) hosting option. It would be very similar to what currently exists, but with new online instructions, examples and data standards published under the LURB. DLUHC would not provide any tools to help LPA visualise this data, each individual LPA would be responsible for converting the data into a more visual format.

Leaving the data visualisations up to each LPA would result in cosmetic differences in presentation. However, the underlying data would be in a consistent format across all LPAs (due to the data standards), thus improving the consistency of the type of information displayed.

Having to create a new visualisation may prove challenging for lower skilled/resourced LPAs. If they currently publish timetables as a PDF, they may struggle to create a new web based display of the timetable. This would be less of a challenge for LPAs that already display timetables on their website, but it would still require work to convert to the new data format.

### CDN Timetable Component

This solution aligns with the Federated [3](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-3), [4](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-4) & Hybrid [1](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-hybrid-1) hosting options. DLUHC would distribute a visualisation component that LPAs could use to display timetable data on their websites. A content delivery network (CDN) could be used to freely distribute the component, LPAs would then add the timetable to their website via small code snippets. Online instructions and examples could be published in addition to the component, showing how to incorporate it into existing LPA websites.

Providing a component to visualise timetable data would reduce the technical onus on lower skilled/resourced LPAs, as they would not be forced to create their own. But, using the component would not be mandatory either, more skilled/resourced LPAs would be free to innovate and create their own visualisations if desired. Furthermore, the component could be built to support customisation, allowing LPAs to modify its appearance to better match their own website.

Distributing the component via a CDN means it could be added to almost any existing LPA website. The code snippets to display the timetable would be static - the only change that would ever be needed, would be to give the component a new/updated timetable file. CDN distribution also means, any updates DLUHC makes would automatically be rolled out to all LPAs using the component.

### Native Content Management System Module

This solution aligns with the Federated [5](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-federated-5) & Hybrid [2](https://github.com/digital-land/plan-making/wiki/Hosting-Scenarios-Overview#scenario-hybrid-2) hosting options. It is similar to the CDN Timetable Component solution, but the visualisation would be distributed via a CMS module instead of a CDN. This would be implemented as a library for an existing CMS e.g. [LocalGov Drupal](https://localgovdrupal.org/) and works in tandem with the CMS data creation solution.

LPAs would go into their CMS and complete a form to create a timetable. Upon completion, the form would allow the LPA to publish the timetable to their website. Depending on the CMS, this could be as simple as clicking a button.

A CMS would greatly reduce the technical onus on LPAs, by allowing them to easily create, update and publish timetables. However, the number of LPAs that could use this system would be limited to those that are using the same CMS that DLUHC choose to support. For example, if the CMS was LocalGov Drupal, only LPAs using LocalGov Drupal would benefit. One solution would be for DLUHC to provide both a CDN component and a CMS component/module. This would mean maintaining two systems, but would support the maximum number of LPAs.

# Alpha Investigation and Proof of Concept

As part of the alpha an end-to-end proof of concept for timetables was built. This used the existing timetable data standard, defined by the Planning Data Platform, then built upon that with tools for: data creation, storage and visualisation.

## Creation of Timetable Data

To investigate how timetable data files could be created, a PoC timetable form was created to capture and output timetable data. The form matched the UCD prototype designs and followed the recommended GDS pattern by asking questions across multiple pages.

<p align="center">
<kbd>
<img src="https://github.com/digital-land/plan-making/assets/47323438/2f272b98-8ea8-4c43-8517-ba9cf42bd09e" />
</kbd>
</P>

The form showcased how a DLUHC hosted form could allow LPAs to:

* Create a brand new timetable from scratch, where the fields in the form are empty and the LPA must provide all of the information.
* Edit an existing timetable, by re-uploading an existing data file. This would pre-populate all of the fields in the form with the previous responses, allowing the LPA to make small edits to parts of the information.

The pages on the form could be validated to ensure that LPAs provide information that meets data standards. For example, validating that dates are not in the past. If errors did occur, a message indicating that the data is invalid could be presented to the user, giving them instant visual feedback to help correct the data.


Once all of the questions in the form were answered, the user would be taken to a final page with a download button. Clicking this button would save a copy of the file to the user's computer.

## Storage of Timetable Data

A federated data storage solution was used for the PoC. This options was explored because:

* Federated data storage is a less common and more difficult solution, therefore we wanted to test the validity of this approach.
* It was indicated that LPAs would likely want to retain control of their data, making a federated approach the more likely solution going into beta.

Federated storage proved to be an effective solution for the timetable data file. The form would provide a download of the file, which would get saved onto the user’s computer. This file could then be used to publish a visualisation of the timetable to a website. The federated data could also be edited by re-uploading it into the form.

<p align="center">
<kbd>
<img src="https://github.com/digital-land/plan-making/assets/47323438/f4ade73f-592e-492f-862f-f548ab1a1432" />
</kbd>
</P>

While a federated solution was explored, this does not preclude using centralised storage. As part of other PoC work, centralised storage was also proven effective for managing form data. This approach kept data in a local cache and periodically synced the data with an s3 bucket-like storage. It was designed to be vendor agnostic, proving any cloud provided storage provider could be used.

The format of the data file was also an important consideration of the PoC work. Initially Comma-Separated Values (CSV) was used as the timetable file format. This matched the format many LPAs currently use to store timetable data. However, this format had several downsides when used in this PoC:

* Validation and processing the data was more difficult and mistakes were more likely to be introduced.
* Two files were needed to represent a full timetable: one for general timetable information, (e.g. title, description, publish date, etc.) and one for the timetable stages. This made it more difficult for LPAs to manage the data in a federated storage solution.

Therefore, the format used in the PoC was JavaScript Object Notation (JSON) instead. This data format was both easier to validate than CSV data and it only needed one file to store all of the data.


## Visualisation of Timetable Data

The timetable visualisation supported being added to an LPAs existing website via a CDN. The visualisation was built using a JavaScript library (React), so could be added to any existing HTML web page or CMS with small code snippets.

<p align="center">
<kbd>
<img src="https://github.com/digital-land/plan-making/assets/47323438/a380a1e5-7c55-4e8a-a082-cb6b74c84f7e" />
</kbd>
</P>

The steps needed would be as follows:

Inject the DLUHC code into an existing webpage or CMS via the CDN:
```
<head>
  <script type="module" src="https://cdn.jsdelivr.net/dluhc.js"></script>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/dluhc.css" />
</head>
```

Render the timetable component with the data file:
```
<body>
  <div id="timetable" role="main"></div>
  <script type="module">
    window.DLUHC.renderTimetable(
      {
        schemaFilepath: "/public/timetable.json",
      },
      document.getElementById("timetable")
    );
  </script>
</body>
```

All of this code is static, so can be copied from online instructions and examples. The only parts that would need to change would be the configuration options, such as the location of their timetable data file.

# Recommendations Going Forward to Beta

Every option discussed is technically feasible, but has different benefits and downsides. Therefore, a recommendation depends on what criteria are most important. The options presented are not final, they can be built upon as incremental steps to reach a specific goal. Based on the findings from the alpha investigation, some recommendations can be made as a starting point for beta.

The PoC shows that there is a small-scale technically viable solution for timetables which falls under the federated 3 hosting option. This would be a beta service consisting of:

* Online instructions, including examples and data standards.
* A small web based service hosted by DLUHC as an enabler to data file creation. The output of which is a single JSON file.
* Visualisation components, distributed via a CDN, that can be used by LPAs on their websites with a simple code snippet.

These options don’t preclude the LPAs from handcrafting data files, or creating their own visualisations. It merely aims to help them do so, in order to meet new policy. These options could be further refined and made available to LPAs to trial. This would give a better understanding if this solution can really help them meet the new policy criteria and where the immediate pitfalls are, especially with regards to adoption.
