# AI-assisted applicant screening — MBA project case study

**Keith Bartlett | CIS 9559 – AI for Business | December 2026**

## Overview

This academic project explored how a business product owner can direct AI-assisted software development and evaluate a working solution against explicit requirements. The scenario involved a healthcare recruitment team reviewing applications. The resulting offline browser-based prototype generates screening recommendations and explanations for human review. It uses deterministic rules, not a generative AI model at runtime.

## My contribution

* Directed problem definition, requirements analysis, data-handling decisions and preparation of a standalone build specification.
* Defined 18 acceptance criteria covering accuracy, consistency, explainability, data handling and performance.
* Directed seven successive application versions and evaluated recommendations using a separate course-provided scoring utility.
* Documented limitations, human oversight requirements and implementation tradeoffs.

ChatGPT assisted planning, analysis and specification development. Claude generated all application code and implemented revisions under my direction. I did not manually write or review the source code. My role was product ownership and functional evaluation, not software engineering.

## Evaluation highlights

|Measure|Recorded course result|
|-|-|
|Agreement with expected practice decisions|**120/120 (100%)**|
|Incorrect rejections|0|
|Matched-pair consistency checks|5/5|
|Development versions|7|
|Volume test|500 applications; 0.08 seconds recorded|

The practice dataset was reused during development, not held out for independent validation. These results do not establish generalizability, production readiness or absence of bias. See the [evaluation summary](evaluation-summary.md) for context.

## Prototype demonstration

!\[Aggregate results from a ten-record fictional demonstration](images/demo-results.png)

*Actual cropped screenshot of Version 7 running ten newly created fictional records after course submission. Five recommendations were Proceed and five Reject. This demonstration is separate from the original course evaluation. Individual records, detailed rules and source code are not shown.*

## Development approach

I translated stakeholder needs into requirements, defined observable success criteria, examined data quality and ambiguous inputs, and directed iterative implementation and functional evaluation. The project emphasized traceable decisions, explainable outputs and human oversight rather than autonomous hiring. See the [project summary](project-summary.md).

## Academic context and acknowledgments

Completed at Baruch College's Zicklin School of Business, City University of New York (CUNY), under Danny H. Park, Adjunct Lecturer. The course supplied the business scenario, screening criteria, practice datasets and evaluation utility. I gratefully acknowledge Professor Park's instruction and permission to showcase my coursework in a professional portfolio.

## Availability and responsible use

To preserve the integrity of future course offerings, this public case study withholds the executable application, detailed build specification, original instructional materials, datasets, expected labels and scoring utility. The functional prototype and more detailed project documentation may be available for individual review upon request, subject to applicable academic and data privacy considerations.

This is an educational prototype, not intended for actual employment decisions. It has not undergone independent security, legal or production-readiness review. Real-world use would require independent validation, privacy and fairness safeguards, legal review and human oversight. This portfolio is independently presented and does not imply endorsement by Baruch College, CUNY, or the instructor.

Public case-study documentation and fictional demonstration inputs were prepared after course submission with ChatGPT assistance. No open-source license is granted.

