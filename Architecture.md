# Architecture
The following section describes the architecture used to develop the system.
## Layers
This system has four layers that makes the system safer and maintainable.
### Entity
This layer defines the entities required by the system:
* Answer: Represents an answer given by a user to a question.
* Answer Option: Stores the user selected answer in the questions where there are predefined options, such as in single choice, multiple choice, scale and true or false.
* Category: Each question can have a category that can be specified by the "admin" that is adding said question. These categories are created and maintained by the "sysadmin" role from the sysadmins control panel.
* Office: Each user has assigned one or more offices. Questionnaires can be configured such that only users from a specific office can provide answers.
* Option: This entity represents the values to be displayed on single choice, multiple choice, scale and true or false questions.
* Question: This entity represents all the information related to a question.
* Questionnaire: This entity represents all the questions and information related to a questionnaire. This includes questions, description, offices, owner, reviewers, open date, close date, and questionnaire type.
* Questionnaire Type: Questionnaires can be:
* Internal, meaning they can only be answered by employees of the company, requiring a login with the employee's company credentials.
* Anonymous, meaning they can be answered by employees but doesn't require them to login, keeping all answers anonymous which can be useful for questionnaires where sensible topics are being evaluated and employees may not feel safe identifying themselves.
External, meaning that anyone with the questionnaire's URL can answer, including people outside the company's network.
* Question Type: There are several types of questions:
   * Single choice.
   * Multiple choice.
   * Long Answers.
   * True or false.
   * Scale.
   * Number.
* Questionnaire Reviewer: By default questionnaire results can be reviewed by the admin who created it, but in some cases it may be useful to let another user review the results. In this case, the admin who created the questionnaire can add another user as a "reviewer".
*Category: Each question has a category that is specified by the admin who created the question. An example of a category could be "Technology" The categories are created and maintained by the "sysadmin" role.
* Sub Category: Same as in previous point, each question can have a subcategory, following the previous example, a subcategory for "Technology" can be "Mobile devices". This subcategories are created and maintained by the "sysadmin" role.
* User: There are several roles that the system must handle:
Admin: This role can create, review and update questions and questionnaires.
   * SysAdmin: This role has total access to all aspects of the system: create, update and delete categories, subcategories, questionnaires (even if they are not the owner), view questionnaires results and in general, they are in charge of maintaining the system.
## Views.
This layer consists of the front end application developed in Angular.
## Data Access.
This layer consists of a Rest API that accesses the data in the database and serves it to the business layer in a safe manner using the entities of the Entity layer.
## Business.
Serves the data from the business layer to the View layer for it to be displayed, modified or updated. Using the entities of the Entity layer.
# Physical Distribution
This system was designed to interact with two more systems that were already present in the organization: The security API and the Report generating system. The development team did not have access to these internal systems, so the security API was replaced with a mock up version that had limited functionality and the reports system was replaced with a simple tabular view. When deployed, this system should have four separate servers:
* A server for the view layer.
* A server for the Rest API (Data, entity and business layers)
* A server for the security API.
* A server for the report API.
