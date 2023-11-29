OHDSI Network Study README Template
=================

An OHDSI study repository is expected to have a README.md file where the header conforms to a standard. A template README file is provided here:

**[README file template](templateREADME.md)**

Here is a good example of a filled out network study [Type2DMLegend](https://github.com/ohdsi-studies/LegendT2dm).

Another required element of an OHDSI study repository is the _Study Protocol_ document. A [template protocol document](https://github.com/OHDSI-JHU/NetworkStudy_Template/blob/master/Documents/Protocol.Rmd) is included in the Documents folder of this repo.

Here is the [LegendT2dm protocol document](https://github.com/ohdsi-studies/LegendT2dm/blob/master/Documents/Protocol/Protocol.Rmd) as an example.

**Tip:**
In Github, md (markdown) files are automatically, but html are not.  Prepend the html url with this to view your changes.  [LegendT2M Protocol hmtl viewer](https://htmlpreview.github.io/?https://github.com/ohdsi-studies/LegendT2dm/blob/master/docs/Protocol.html)

When initiating a repository, please copy this file, rename it to 'README.md', and fill in the fields as appropriate.

The information in the repository README file will be used to automatically update the [list of OHDSI research studies](https://data.ohdsi.org/OhdsiStudies/), so it is important to fill in the template accurately, and keep it up-to-date.

## Elements in the README template

| Element | Description |
| ------- | ----------- |
| [Study title]      | A meaningful title of the research project.            
| Study status badge | A badge indicating the study status. See [below](#study-status) for valid options. |
| Next Steps |  What needs to be done next and what is the time expected |
| Research Question | A brief description of the research question being addressed. |
| Analytics use case | One or more analytics use cases included in the study (in a comma-separated list). See [below](#analytics-use-cases) for valid options. |
| Study type | The type of study. See [below](#study-types) for valid options. |
| Tags | Zero, one, or more additional keywords that can be used to filter the list of studies. The list of tags is not restricted, but be conservative in making up new tags. For example: `EHDEN` to identify studies that are part of the [EHDEN project](https://www.ehden.eu/). |
| Study lead | The name of the study lead.|
| Study lead forums tag | The OHDSI forums tag of the study lead, which can be used to contact the lead. It is recommended to make this a hyperlink to lead's forums profile |
| Study team | The team leading the study. |
| Phenotype Development | Identify phenotype definitions |
| Phenotype Evaluation | Indicating dataset used and steps to evaluate phenotype validity. Identify the "noisy positive" (highly specific) and "noisy negative" (highly sensitive) cohorts used for phenotype evaluation. |
| Cohort Definitions | A brief description of the exposure and outcome cohorts and delineation of the JSON definitions included in the _Phenotypes_ and _Cohorts_ folders |
| Cohort Diagnostics | A hyperlink to the R Shiny app where the cohort diagnostics results can be viewed. |
| Analysis Specifications | A brief description of the analysis design choices made by the study team. A detailed description of the study design should be included in the study protocol document. |
| HADES Packages | List the HADES software packages required for network study execution. |
| Study Sites | List the data partners involved in the network study and indicate the status of each site corresponding to: preparing for analysis, running analysis, results produced. |
| Results explorer | A hyperlink to a web app (e.g. a Shiny app) where the results of the study can be explored. |
| Study start date | When did work on the study commence? This date typically indicates when development of the protocol was initiated. Format: [Month] [Day], [Year] (e.g. May 1, 2019)|
| Study end date | When was the study completed? This typically indicates when the analyses were completed and the results have been collected. Do not enter future (planned) dates here. Format: [Month] [Day], [Year] (e.g. May 1, 2019)| 
| Protocol | A hyperlink to the protocol. The protocol is expected to be a document in the study repository itself. | 
| Publications | Zero, one or more hyperlinks to papers produced as part of the study (comma-separated). | 


### Study Status

Choose one of the following options:

| Badge             | Description                          |
| ----------------- | ------------------------------------ |
| <img src="https://img.shields.io/badge/Study%20Status-Repo%20Created-lightgray.svg" alt="Study Status: Repo Created"> | The study repository has just been created. Work has not yet commenced. | 
| <img src="https://img.shields.io/badge/Study%20Status-Started-blue.svg" alt="Study Status: Started"> | A first commit was made (to something else than the README file). Work has commenced. |
| <img src="https://img.shields.io/badge/Study%20Status-Design%20Finalized-brightgreen.svg" alt="Study Status: Design Finalized"> | The protocol and study code have been finalized. | 
| <img src="https://img.shields.io/badge/Study%20Status-Results%20Available-yellow.svg" alt="Study Status: Results Available"> | The study results are publicly available, for example in a paper or results explorer app. | 
| <img src="https://img.shields.io/badge/Study%20Status-Complete-orange.svg" alt="Study Status: Complete"> | The study is complete, no further dissemination planned. | 
| <img src="https://img.shields.io/badge/Study%20Status-Suspended-red.svg" alt="Study Status: Suspended"> | The study has been suspended, and may or may not be continued at a later point in time. | 

Copy the relevant markdown code from [this page](badgesMarkdownCode.md), and paste it in your README file, just below the study title.

### Study Progress

| Study Attribute | Value |
| ------- | ----------- |
| IRB materials sufficient for review | No, Yes |
| Cohort definition available | No, Yes |
| Data partner recruitment status | Not Ready, Open, Closed |
| Deadline for adding new data partners | MM/DD/YYYY |
| Protocol building team recrutiment status | Not Ready, Open, Closed |
| Deadline for adding new protocol building team members | MM/DD/YYYY |
| Manuscript preparation team recruitment status | Not Ready, Open, Closed |
| Deadline for adding new manuscript preparation team members | MM/DD/YYYY |


### Analytics Use Cases

Choose one or more options from: 

- `Characterization`
- `Population-Level Estimation`, or
- `Patient-Level Prediction` 

See [the Data Analytics Use Cases chapter](https://ohdsi.github.io/TheBookOfOhdsi/DataAnalyticsUseCases.html) for more details.

### Study types

Can be either:

- `Methods Research` if the study explores a methodological question, for example an evaluation of various propensity score approaches. 
- `Clinical Application` if the study aims to answer a clinically relevant question, for example 'Does drug A cause outcome B?'.

