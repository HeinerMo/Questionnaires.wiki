# Architecture
The following section describes the architecture used to develop the system.

## Layers
This system has four layers that makes the system safer and maintainable.

### Entity
This layer defines the entities required by the system:
1. Answer: Represents and answer given by and user to a question. 
2. Answer Option: Stores the user selected answer in the questions where there are predefined options, such as in single choice, multiple choice, scale and true or false.
3. Category: Each question can have a category that can be specified by the "admin" that is adding said question. This categories are created and maintained by the "sysadmin" role from the sysadmins control panel.
4. Office: Each user has assigned one o more offices. Questionnaires can be configure such that only users from an specific office can provide answers.
5. Option: This entity represents the values to be displayed on single choice, multiple choice, scale and true or false questions.
6. Question: This entity represents all the information related to a question.
7. Questionnaire: This entity represents all the questions and information related to a questionnaire. This includes questions, description, offices, owner, reviewers, open date, close date, and questionnaire type.
8. Questionnaire Type: Questionnaires can be: 
  * Internal, meaning they can only be answered by employees of the company, requiring a login with the employee's company credentials. 
  * Anonymous, meaning they can be answered by employees but doesn't require then to login, keeping all answers anonymous which can be useful for questionnaires where sensible topics are being evaluated and employees may not feel safe identifying themselves.
  * External, meaning that anyone with the questionnaires URL can answer, including people outside the company's network.
9. Question Type: There are several types of questions:
  * Single choice.
  * Multiple choice.
  * Long Answers.
  * True or false.
  * Scale.
  * Number.
10. Questionnaire Reviewer: By default questionnaire results can be reviewed by the admin who created it, but in some cases it may be useful to let another user review the results. In this case, the admin who created the questionnaire can add another user as a "reviewer".
11. Category: Each question has a category that is specified by the admin who created the question. An example of a category could be "Technology" The categories are created and maintained by the "sysadmin" role. 
12. Sub Category: Same as in previous point, each question can have a subcategory, following the previous example, a subcategory for "Technology" can be "Mobile devices". This subcategories are created and maintained by the "sysadmin" role.
13. User: There are several roles that the system must handle:
  * Admin: This role can create, review and update questions and questionnaires.
  * SysAdmin: This role has total access to all aspects of the system: create, update and delete categories, subcategories, questionnaires (even if they are not the owner), view questionnaires results and in general, they are in charge of maintaining the system.

### Views.
This layer consist of the front end application developed in Angular.

### Data Access.
This layer consist of a Rest API that access the data in the database and serves it to the business layer in a safe manner using the entities of the Entity layer.

### Business.
Serves the data from the business layer to the View layer for it to be displayed, modified or updated. Using the entities of the Entity layer.

## Physical Distribution
This system was designed to interact with two more systems that where already present in the organization: The security API and the Report generating system. The development team did not had access to this internal systems, so the security API was replaced with a mock up version that had limited functionality and the reports system was replaced with a simple tabular view.
When deployed, this system should have four separate servers: 
1. A server for the view layer. 
2. A server for the Rest API (Data, entity and business layers)
3. A server for the security API.
4. A server for the report API. 