This document is part of a series looking at possible technical solutions to digitising the local plan process. It should be understandable on its own, but it is recommended to also read the Hosting Options Overview document, to get an idea of how the different options fit within the bigger picture.

This document focuses on providing an overview of the technical solution options for Local Planning Authorities (LPAs) to create timetables and host them on their local government websites. It will cover the different technical solutions, give an overview of the proof of concept built during the alpha, and provide recommendations going forward into beta.


# Background

Under the current Local Plan system, LPAs are required to publish a timetable within a Local Development Scheme (LDS) specifying the stages and timeframes for their preparation of a Local Plan. The LDS is not standardised, and LPAs are required to take the document to their Cabinet for approval before the LDS and timetable can be published. This means that timetables are rarely updated and LPAs are discouraged from making updates which would acknowledge delays.

As part of the Levelling-up and Regeneration Bill (LURB), regulations will be updated to set clear timetables for plan production - with the expectation that they are produced within 30 months and updated at least every five years. In this Alpha we have been investigating how DLUHC can help LPAs create and maintain timetables. The main goals of introducing a new timetable process are: freeing up LPA time and resources, making it easier for the public to engage with the planning system, and improving the ability to monitor Local Plan progress nationally.


# Technical Options

The technical options that were the focus of this alpha can be grouped into 3 categories:



* Tools and online instructions, including examples and data standards, to aid the **_creation of timetable data_**.
* Strategies for **_storing timetable data_** so it can be retrieved at a later date.
* Online instructions and tools to **_visualise timetable data_** on LPAs websites.


## Creation of Timetable Data

Currently, many LPA timetables are stored in formats such as PDFs - which are not machine readable. This makes it difficult to monitor timetables nationally, as the data would need to be manually extracted and input into the [Planning Data Platform](https://www.planning.data.gov.uk/about/) (PDP). Furthermore, the data is not standardised, so it can be interpreted differently by different people. For example, without a data standard, the date 10-09-2023 could be interpreted as either the 10th of September or the 9th of October.

A [draft specification](https://digital-land.github.io/specification/specification/development-plan/) data standard for a timetable currently exists, with the intention to be published as an official data standard under the LURB. With this new standard, the data produced by each LPA should be standardised and in an open data format. This will make timetables both consistent and machine readable.

There are a range of options for how LPAs could create timetables in this new data format. They could create it manually, using online instructions and examples provided by DLUHC, which help them produce accurate data. Alternatively, DLUHC could provide a tool or website to help LPAs generate this data. This could validate that the data LPAs submit is correct, meaning data standards would be more robustly enforced.


### Online Instructions and Data Standards

This solution aligns with the Federated 1 hosting option. It would be very similar to what currently exists, but with new online instructions, examples and data standards published under the LURB. These new data standards would make timetable data more standardised across the different LPAs.

DLUHC could publish these instructions and data standards to their existing websites at no extra cost. LPAs would go to the DLUHC website and read the instructions and examples, after which they would use that information to create their own timetable data file. Unless the LPA had custom software, the process of creating the data file would be entirely manual. This manual process would put greater technical onus on lower skilled/resourced LPAs, as they may be unfamiliar with the data format or the standards.

Manual data creation would also increase the risk of errors in the data. Without any additional software to validate the data, it would have to be checked by hand. If there are errors with the data, it may get detected when it is submitted to the PDP as part of the national data. This would mean the LPAs could be informed of the errors and given the opportunity to rectify them. However, this would require a back-and-forth to correct and resubmit the data, making it a burden of both the LPA and the PDP.

To achieve consistency and allow for national tracking, online instructions and data standards is a bare minimum of what needs to be provided. All of the other solutions below build upon this idea, with the addition of tools/software to help with creating timetables.


### Downloadable Tools

This solution aligns with the Federated 2a hosting option. It would build upon the online instructions and data standards, by also providing a code-based tool to help LPAs validate their timetable data. This tool could be made freely available to all LPAs, by hosting it in a public repository on the Digital Land GitHub instance.

LPAs would go to the DLUHC hosted website and read the instructions and examples, after which they would use that information to create their own timetable data file. They could then download the tool (the download could be linked to from the online instructions) and run it to validate their data. The checks performed by the tool would ensure that the file meets the data standards e.g. dates are in the right format. If there are errors with the data, a message could be displayed, explaining to the user what needed to be changed. After the data has been corrected, the tool could be run again to verify there are no more errors.

Using a tool to validate the data that LPAs create would reduce the likelihood of errors - assuming that LPAs actually run the tool. While this would reduce the technical onus on LPAs, having to download and run the tool (potentially from the command line) may still be challenging for lower/resourced LPAs


### DLUHC Hosted Website

This solution aligns with the Federated 2b onwards hosting options. It would build upon the online instructions and data standards, by also providing a DLUHC hosted website to help LPAs create and validate their timetable data. The website could be hosted on existing DLUHC infrastructure, or via free hosting options such as GitHub pages.

LPAs would go to the DLUHC hosted website and read the instructions and examples, after which they would follow a link to a form where they can input the relevant timetable information. Once the form is complete, the timetable data file would be created by the website, with all of the information in the correct format. The data could also be reuploaded into the form, prepopulating all of the fields, allowing small edits to be made to update the timetable.

By having a form hosted on a website, the technical onus on LPAs would be greatly reduced. It could validate the information provided in real time, then if the data is invalid, provide helpful error messages. Plus, the form will output the file in the correct format, reducing the need for the LPA to understand how to structure the data.


### Content Management System

This solution aligns with the Federated 5 and Hybrid 2 hosting options. It would build upon the online instructions and data standards, by also providing a form within a content management system (CMS), to help LPAs create and validate their timetable data. This would be implemented as a library for an existing CMS e.g. [LocalGov Drupal](https://localgovdrupal.org/).

LPAs would go to the DLUHC hosted website and read the instructions and examples, after which they would then go into their CMS and complete the timetable form. Once the form has been completed, publishing that to the LPAs website could be as simple as clicking a button - depending on the CMS.

A CMS would greatly reduce the technical onus on LPAs, by allowing them to easily create, update and publish timetables. Similar to a webform, it could also validate that the information provided is correct. However, the number of LPAs that could use this system would be limited to those that are using the same CMS that DLUHC choose to support. For example, if the CMS was LocalGov Drupal, only LPAs using LocalGov Drupal would benefit. One solution would be for DLUHC to provide both a hosted webform and a CMS component/module. This would mean maintaining two systems, but would support the maximum number of LPAs.


## Storage of Timetable Data

Once a timetable has been created, the datafile needs to be stored somewhere. LPAs will need to retrieve the datafile to visualise it on their websites, and make edits to reflect updates in progress. The two approaches for data storage are federated and centralised. Federated storage means that each datafile would be stored by the LPAs on their own systems. Centralised storage means that the data would be stored on infrastructure owned by DLUHC.


### Federated Data Storage

This solution aligns with the Federated 1, 2a, 2b, 3 & 4 hosting options. Federated data storage means it would be the LPAs who are responsible for storing and maintaining the datafile. They would access the file from within their systems when visualising the output on their websites. If using a tool or web form, as described in the creation of timetable data section above, the file would be saved/downloaded onto the LPAs computer.

If the data was stored by each LPA there would be no risk/liability to DLUHC, since they are not responsible for the data. There would also be no need for a login/authentication system, since the files are only accessible on the computers they are stored on, which will already have login/security. Plus, not having DLUHC hosted storage removes the need for dedicated people to manage/maintain it.

Compared to a centralised solution, federated storage does make the timetable creation process less streamlined. It would be more difficult to share data between different people within an LPA. Plus, after data has been shared there is the possibility that it becomes out of sync, since there is no single source of truth. Furthermore, data could be lost or deleted and LPAs would then have to create the timetable again.


### Centralised Data Storage

This solution aligns with the Hybrid 1 & Centralised hosting option. Centralised data storage means it would be DLUHC who are responsible for storing the timetable datafiles and making them accessible to LPAs to visualise on their websites. After an LPA creates a datafile, it would be stored within DLUHC cloud infrastructure - they would not be given a copy of that file.

Whenever an LPA wants to access a timetable datafile again, they will have to access it via the centralised system. This would remove the risk of LPAs manually editing the datafile or data getting lost. It would also prevent data from becoming out of sync, as there would be a single file that everyone accesses, with any changes made being visible to everyone immediately.

To control who can access and modify the timetable datafiles, DLUHC would have to provide login/authentication functionality. This could just be providing a username and password, but it would also have to restrict what can be seen to individual LPAs. DLUHC would also have to accept the risk/liability of having all the LPAs data. Plus, they would need to have dedicated people to manage/maintain the storage and authentication systems.


## Visualisation of Timetable Data

An LPAs timetable should be accessible via their website. This means taking the timetable datafile they have created and producing a visual output from it. This could be achieved in a number of ways. We could provide only online instructions and data standards, leaving the visualisation up to the individual LPAs and their web teams. Or we could provide a visualisation tool for LPAs to use, allowing them to easily display a timetable on their website.


### Online Instructions, Including Data Standards and Examples 

This solution aligns with the Federated 1 hosting option. It would be similar to what currently exists, DLUHC would not provide any visualisation tools, but would make timetable data more standardised across the different LPAs. This would be achieved by providing online instructions, including data standards and examples for LPAs to use when creating timetable data. The LPAs web team would then be responsible for visualising this data on their websites.

Leaving the visualisation to each individual LPA would result in cosmetic differences between different LPA timetables, and the underlying data would be consistent across all LPAs - because they are adhering to the data standards. However, lower skilled/resourced LPAs may find it difficult to create or update visualisations to work with new data standards.


### CDN Timetable Component

This solution aligns with the Federated 3, 4 and Hybrid 1 hosting options. A content delivery network (CDN) would be used to distribute a visualisation tool that LPAs can use along with their timetable datafiles. This tool would be client side code which inserts a timetable onto any web page, regardless of the web infrastructure being used by the LPA.

Providing a visualisation tool would reduce the technical onus on LPAs, as the visualisation could easily be added to LPAs websites even when they are lower skilled/resourced. This would provide a more consistent visualisation than what currently exists, but would also be optional. Therefore, if more skilled/resourced LPAs wanted to innovate, they would be free to build their own visualisations.

There may also be cases where LPAs want to use the CDN component, but modify it to match their website’s existing theme. The component could be built in a way that allows it to be easily customised, by providing CSS classes with defaults that can be overridden. LPA web teams would then be able to adjust the styling of the component to match their website’s colour scheme, typeface, font size, etc.


### Native Content Management System Module

This solution aligns with the Federated 5 and Hybrid 2 hosting options. This is similar to the CDN Timetable Component solution, but the visualisation would be distributed via a CMS module instead of a CDN. The timetable visualisation tool would be a CMS module that LPAs could incorporate into their existing system. They would complete a form and the visualisation generated would be published to their website with the click of a button.

While this would greatly reduce the technical onus on LPAs, allowing them to easily create, update and publish timetables, it would be restricted to the LPAs using the CMS(s) DLUHC choose to support. To provide a solution for the maximum number of LPAs, DLUHC could provide both a Centralised Website and a CMS module. This would allow LPAs who don’t use a CMS, or don’t use a CMS supported by DLUHC, to use the DLUHC hosted website instead. This would, however, mean developing and maintaining two systems.


# Alpha Investigation and Proof of Concept

As part of the Apha an end-to-end proof of concept for timetables was built. This used the existing timetable data standard, defined by the Planning Data Platform, then built upon that with tools for: data creation, storage and visualisation.


## Creation of Timetable Data

To investigate how timetable data files could be generated, a PoC timetable form was created to capture and output timetable data. The form matched the UCD prototype designs and followed the recommended GDS pattern by asking questions across multiple pages.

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

While a federated solution was explored, this does not preclude using centralised storage. As part of other PoC work, centralised storage was also proven effective for managing form data. This approach kept data in a local cache and periodically synced the data with an s3 bucket-like storage. It was designed to be vendor agnostic, proving any cloud provided storage provider could be used.

The format of the data file was also an important consideration of the PoC work. Initially Comma-Separated Values (CSV) was used as the timetable file format. This matched the format many LPAs currently use to store timetable data. However, this format had several downsides when used in this PoC:



* Validation and processing the data was more difficult and mistakes were more likely to be introduced.
* Two files were needed to represent a full timetable: one for general timetable information, (e.g. title, description, publish date, etc.) and one for the timetable stages. This made it more difficult for LPAs to manage the data in a federated storage solution.

Therefore, the format used in the PoC was JavaScript Object Notation (JSON) instead. This data format was both easier to validate than CSV data and it only needed one file to store all of the data.


## Visualisation of Timetable Data

The timetable visualisation supported being added to an LPAs existing website via a CDN. The visualisation was built using a JavaScript library (React), so could be added to any existing HTML web page or CMS with small code snippets. The steps needed would be as follows:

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




































































