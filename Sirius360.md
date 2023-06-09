











**Sirius360 Application User Document** 


















|**Document Tracking Information** |
| :-: |
|**Subject** |Sirius360 User Guide |**Number** |**2.0.0** |
|**Effective Date** |26/5/2023 |**Supersedes** | |
|**Latest Revision** |yes |**Signoff Required.** |Yes |
|**Department** |DOE PS |**SME / Author** |Tanvi Narkhede / Abinash Mohapatra|
|**Document Location** |DOE SharePoint |**Document Type** |Internal |
|**Document Status** |Complete | | |



|**Sign Off (if required)** |**Typed Name = Electronic Signature** |**Date Approved** |
| :-: | :-: | :-: |
|Approver |` `Santhosh ||
|Approver | | |



|**Document Change History** |
| :-: |
|**Version** |**Author/editor** |**Description of Change** |**Date** |
| | | | |
| | | | |
| | | | |
| | | | |















# Table of Contents
[Overview	3](#_toc135992004)

[Purpose	3](#_toc135992005)

[Target Audience	4](#_toc135992006)

[Definitions	4](#_toc135992007)

[Key Features	5](#_toc135992008)

[Personas	8](#_toc135992009)

[Sys Admin	8](#_toc135992010)

[App Admin	19](#_toc135992011)

[Sponsor	28](#_toc135992012)

[SME	32](#_toc135992013)

[Assessor	42](#_toc135992014)

[Assessee	49](#_toc135992015)

[Flow Of the Application	51](#_toc135992016)



















# <a name="_toc135992004"></a>Overview
Application of choice in the space of DevOps Real-time Maturity Assessment providing instant, reliable metrics on DevOps Implementations. **Sirius360** is software which can be used for assessments of projects at enterprise, business unit, program or at project level. 

# <a name="_toc135992005"></a>Purpose
This Document describes how to use Sirius360, distinct roles, and responsibilities, and lists all the features and functionalities. 

# <a name="_toc135992006"></a>Target Audience
Business decision makers, consultants, strategists, and specialists. 

# <a name="_toc135992007"></a>Definitions
- **User defined areas** 

The areas that have been created by a user. 

- **User defined function**

The function that has been created by a user. 

- **User defined sub function**

The sub function that has been created by a user. 

- **Default areas** 

The areas that have been created by the Sys Admin. The default areas can be updated/deleted only by the Sys Admin. 

- **Default Function**

The function that has been created by the Sys Admin. The default function can be updated/deleted only by the Sys Admin. 


- **Default Sub Function**

The Sub Function that has been created by the Sys Admin. The default Sub Function can be updated/deleted only by the Sys Admin. 

- **User defined questions** 

The questions that were created by the SME of an organization. 

- **Default questions** 

The questions that were created by the Sys Admin. The default questions can be updated / deleted only the Sys Admin. 

- **User defined assessments** 

The assessments that were created by the SME of an organization. 

- **Default assessments** 

The default assessments are the ones that were created by the Sys Admin. The default assessments can be updated / deleted only the Sys Admin. 

# <a name="_toc135992008"></a>Key Features
**Login and Logout:** 

A user can login and logout from the Sirius360 Application by clicking on the profile image button on top right of the application. 




**Profile page** 

Every role in the application has a profile page which can be accessed to reset the password and to view different notifications. 



**Change password:** 

User can change the password by accessing the profile page (Icon located at top right of application). 




**Key features supported by Personas**  

||**PERSONAS**|
| - | :-: |
|**FEATURES**|**System Admin**|<p>**App** </p><p>**Admin**</p>|**Sponsor**|**SME**|**Assessor**|**Assessee**|
|Add Project|||||||
|Area Path|||||||
|Assessment List|||||||
|Assign Assessment|||||||
|Assign Assessor|||||||
|Audit Trail|||||||
|Community|||||||
|CSAT|||||||
|Customer|||||||
|Dashboard|||||||
|Discussion Forum|||||||
|Goal Tracker|||||||
|My Assessment|||||||
|Published Assessment|||||||
|Question Bank|||||||
|Recommendation|||||||
|Review Assessment|||||||
|Settings|||||||





# <a name="_toc135992009"></a>Personas
By default, there are Six types of User personas defined. Personas are a generalized way of talking about the ideal target we are aiming to communicate with and design for. Personas are people who use Sirius360. They may or may not be the person in the organization but working in a similar role with distinct job tiles.  

If a new user persona is needed, or an existing user defined persona has to be updated, see our guide on [How to Create a User Persona](https://about.gitlab.com/handbook/engineering/ux/persona-creation/index.html). They help us not only define our messaging and marketing delivery, but also our product. Keeping personas in mind allows us to use the correct language and make the best decisions to address their specific problems and pain points.  

We describe the following personas in terms of the jobs they do, their motivations and challenges. Understanding our users through this lens helps us contribute to a product that supports their workflow. 

- Sys Admin  
- App Admin 
- Sponsor 
- SME 
- Assessor 
- Assessee 


## <a name="_toc135992010"></a>Sys Admin 
- Age: 25-30 years young 
- Experience: Approx. 5+ years for end-to-end systems/app admin 
- Functional Area of Work: IT / Managed Services, Maintain and scale IT infrastructure and configurations, Onboarding/Offboarding, upgrade & Backup. 
- Personal Challenges at work: Work life balance. 




On login, the Sys Admin has access to the below menu items:  

- Area Path 
- Question Bank 
- Assessment List 
- Customer 
- Community 
- Recommendation 
- CSAT 


**Detailed description of each Menu item and feature accessible to Sys Admin** 



1. **Area Path** 

Only Sysadmin has access to Area, Function and Sub Function which are accessible only by the SMEs of any particular organization. 



**1.2 Question bank** 

By clicking on the “Question bank” menu, the System Admin can create questions which will be default questions to all customers.  The Sys Admin can update the default questions in the question bank page. 

To add a “new question”, the System admin must click on the “Add question” button which will open a form where the System Admin must select to which “System admin defined Area/Function/Sub Function” the question needs to be added to. 

To create a new assessment, the System Admin must select one or more “system admin defined/default questions” from the question bank page and click on “Create assessment button”. This will open a form where Assessment Title, Assessment Frequency and Assessment duration details need to be provided. 

***\*Assessment Title:*** 

***\*Assessment Frequency:*** 

***\*Assessment duration:*** 

**Note:** *Assessment needs to be published from the assessment list page to be available in the SME’s portal* 



System admin can also download reference question template by clicking on “click here...” link 



Once the reference question template is downloaded, the System admin can import the excel file. 







The System admin can also export the existing questions from the question bank page by clicking on the “export button”. 



**1.3 Assessment List** 

The default assessments that were created can be viewed in the “Assessment list” page. The Sys Admin can download, publish/unpublish an assessment. The Sys Admin can also view the list questions assigned to an assessment by clicking on the Assessment Id. 







**1.4 Customers** 

The System admin can view list of all the customers, can edit customer details and inactive a customer here. The System admin can also add customer on clicking “Add Customer” button. 









On clicking the Customer name, the system admin can add Subscriptions and App Admin for the customer.  



**1.4.1 Subscriptions** 

The system admin can view the subscription details here and can also add subscription by clicking on “Add Subscription” button. In the “Add Subscription” Dialog, the System admin can specify the number of users allowed in the “User Chunk”, Contract Sign date, and Duration of the subscription period. The system admin can also configure the no. of users by clicking on the settings icon on the right side of “App Admin” button. 

Note: The duration of the subscription period is minimum 3 months. 





**1.4.2 App Admin** 

The System admin can view the app admin details under the “App Admin” tab and can also inactive or reset password. To add a new App Admin, the system admin needs to click on the “App Admin” button. 















**1.5 Community** 

The system Admin can view list of questions which are published to the community by all the customers here.** 



**1.6 Recommendation** 

The system admin can add Recommendation for an Area Path which has questions added to it by the system admin. By clicking plus icon under “Actions” the system admin can add recommendation for every level. Once recommendation has been added to the area path, the system admin can view the recommendation by clicking the “eye” icon under “Actions.” 







**1.7 CSAT** 

CSAT is for customer feedback for all the features which are being used by the customer. Minimum rating is specified by the system admin and the system admin can select any feature for which the feedback from the customer is required and according to the Rating by the customer the graph is populated. 












## <a name="_toc135992011"></a>App Admin 
- Age: 25-30 years 
- Experience: Approx. 5+ years for end-to-end systems/app admin 
- Functional Area of Work: IT / Managed Services, End to end app admin and management. 
- Personal Challenges at work: Work life balance. 

On login, the App Admin has access to the below menu items:  

- Add Project 
- Assign Assessor 
- Settings 
- Audit Trail 

**Detailed description of each Menu item and feature accessible to App Admin.** 

1. **Add project:** 

The app admin can view the list of projects at the organization level. App admin can also create a new project by clicking on the “Create Project” menu at top right corner of the page. The App admin can edit/delete a project from the “Add project page”.  









1. **Assign Assessor** 

The app admin can view the list of projects and the assessors assigned to individual projects. He can also assign an assessor to a project by clicking on the “Assign Assessor” button at top right of the page and by selecting the project and the assessor. 

**Note1:** *Before assigning the assessment, the Assessee needs to be assigned to the BU/department which can be done by the app admin under Settings>User Management.*  

**Note2:** *The assessment needs to be under the published status to be assigned to an Assessee* 

\*Due date: The date by which the assessment needs to be completed. 







1. **Settings:** 

The App Admin can access various settings of the application by clicking on the settings button. The tabs available under the settings are: 

- Company Profile 
- Email Configuration 
- RBAC 
- Subscriptions 
- User Management 



1. **Company Profile:** 

Under the company profile tab, the App admin can enter the company name, registered and billing address of the organization. The App admin can also create BU/Departments of the organization by accessing the company profile tab. 

1. **Organization:** 

An organization is created by default when the client is added to the application by the Sys Admin. An App admin can create or edit a BU/department that is created under the organization. To delete a BU/department, the App admin needs to remove/delete the associated units before deleting the BU/department. 




1. **Email Configuration:** 

Under the email configuration tab, the App admin can enter the details of the email id from which emails need to be triggered for various events. The below mentioned details need to be provided to configure the desired email address. 

- SMTP Mail server 
- SMTP Port number 
- Sender e-mail address 
- SMTP User ID 
- SMTP Password 

After the desired email is configured, for any event an email will be triggered and sent to the respective user. 

For example: Addition of user, assigning of assessment, assigning assessor, Assessment submission, etc. 

**Note:** If you are unable to configure your organization email id, you can use the default email id of Sirius360. All emails from Sirius360 App will be triggered from the Email ID: <sirius360@sirius.io> by clicking on the button “Use default email id”. 




1. **RBAC:** 

Under the RBAC (Role Based Access Control) tab,  

- The App admin can view the default roles and user defined roles.  
- The App admin can assign various features to the roles. 
- The App admin can create, edit, and delete user defined roles 





**2.3.4 Subscriptions:**  

Here the App Admin can view Subscription details - 

- Subscription Key 
- Contract Sign Date 
- Effective to 
- Status 
- Users 



**2.3.5 User Management:** 

Under the user management tab, the App Admin  

- Can view the list of users under his organization.  
- Can create a new user by accessing the “Add user button” and by providing the details as required. 
- Can edit “Organization Name” and “Role” of a user.  
- App Admin can also reset password. 











1. **Audit trail:** 

Using this component admin can monitor all the records of application events. 

**Note:** *Latest 50 records are stored in the application* 







## <a name="_toc135992012"></a>Sponsor 
- Age:  45 to 55 years 
- Functional Area of Work: Senior Manager, Director, VP, Business Head, Leads a team of 200+ people. P&L Authority 
- Personal Challenges at work: Gets less time for family, Stress, Has to manage work life balance. Multitasking, Travel often. 


On login, Sponsor has access to the below menu items:  

- Dashboard 
- Published Assessment 
- Goal Tracker 
- Discussion Forum 

**Detailed description of each Menu items accessible to Sponsor.** 

**3.1 Dashboard:**  

The sponsor can view the various reports of his organization, BU, and projects. The reports consist of the maturity, level and the results of the last assessment taken of the unit (Unit represents the Organization/BU/Project). 





**3.2 Published Assessment:**  

This page displays the various details of the assessments that have been published by the SME. The default published assessments from the System Admin are also shown here. Clicking the assessment id, the sponsor can view the particular assessment details also. 





**3.3 Goal Tracker:**

The sponsor can view a list of active and obsolete goals here. The Sponsor can also create a goal by clicking on “Create Goal” button. The sponsor needs to specify details like Goal period, Review cycle (quarterly or half yearly) and a KRA, KPI and required assessment level.  

**NOTE:** for 1 KRA max 5 KPIs can be added** 





**3.4 Discussion Forum**

The Sponsor can view the list of questions and can even search a question which has feedback added to it by the assessee or any other personas. The sponsor can then add relevant comment to the question.







## <a name="_toc135992013"></a>SME
- Age: 35-45 years 
- Experience: Approx. 12 years for end-to-end product development 
- Functional Area of Work: Work closely with Analyst, Sponsor, Assessor and assessee as required to understand client challenges and solve effectively. 
- Personal Challenges at work: Work life balance, multi-Tasking 

On login, the SME has access to the below menu items:  

- Dashboard 
- Area Path 
- Question Bank 
- Assessment List 
- Community 
- Discussion Forum 



**Detailed description of each Menu item and feature accessible to SME.** 

1. **Dashboard** 

In the dashboard, the SME can view various reports of his organization, BU, and projects. The reports consist of the maturity, level and the results of the last assessment taken of the particular unit (Unit represents the Organization/BU/Project). 









1. **Area Path** 

`           `**4.2.1 Creating Area** 

- By clicking on the Area menu, SME can Create, Read, Update and Delete user defined areas and can view the default areas. The default areas can only be updated by the Sys Admin. 
- A SME can create a user defined area, by clicking on the “Create Area” button available on top right of the page. To create a new user defined area, SME must provide the “Area Name” and “Area description” in the create new area form. 
- By clicking on the More option under Actions Column, click on Add Function to add a function under Area.   
- The default Function can only be updated by the Sys Admin. 
- By clicking on the More option under Actions Column, click on “Add Sub Function” to add a sub function under Function under Area.   
- The default sub function can only be updated by the Sys Admin. 









1. **Question bank** 

By clicking on the “Question bank” menu, the SME will be able to view the default and user created questions. The SME will only be able to edit/delete user created questions and the Sys Admin will only be able to update the default questions in the question bank page. 

To add a “new user defined question”, the SME must click on the “Add question” button which will open a form where the SME has to select to which “user defined Area/Function/Sub Function” the question needs to be added to. 

To create a new assessment, the SME must select one or more “user defined/default questions” from the question bank page and click on “Create assessment button”. This will open a form where Assessment Title, Assessment Frequency and Assessment duration details need to be provided. 

***\*Assessment Title:*** 

***\*Assessment Frequency:*** 

***\*Assessment duration:*** 

**Note:** *Assessment needs to be published from the assessment list page to assign an Assessor / Assessee to the assessment.* 

The SME can also publish a question to community by clicking on “More” and then “Publish to Community”







SME can also download reference question template by clicking on “click here...” link 



Once the reference question template is downloaded, the SME can import the excel file. 





The SME can also export the existing questions from the question bank page by clicking on the “export button”. 






1. **Assessment List** 

By clicking on the “Assessment List” menu, The SME can view the default and user defined assessments. The SME can  

- Download any assessment by clicking on the “Export Assessment” button 
- Publish/Unpublish a user defined assessment by clicking on the publish/unpublish button. 
- The SME can also view the list questions assigned to an assessment by clicking on the Assessment Id. 
- On clicking “Track Assessment” we can see Assessment History. 

**Note:** *Assessment must be published to assign an Assessor / Assessee to the assessment.* 











1. **Community:**  

Here the SME can view the list of questions that have been published from the Question Bank through the process – Question Bank -> User created questions -> More -> Publish to Community.

Here the SME can click on a question and add comments and rating to it.

SME can also pull questions on clicking “Pull Question” button can also be pulled from here and added to an area path.















**4.6**	**Discussion Forum:**  

The SME can view the list of questions and can even search a question which has feedback added to it by the assessee or any other personas. The SME can then add relevant comment to the question.




## <a name="_toc135992014"></a>Assessor 

- Age: 30-35 years 
- Experience: Approx. 8+ years for end-to-end product development 
- Functional Area of Work: Product development/Project Manager. 
- Personal Challenges at work: Work life balance. 

On login, the Assessor has access to the below menu items:  

- Dashboard 
- Assign Assessment 
- Published Assessment 
- Review Assessment 
- Discussion Forum 

**Detailed description of each Menu item and feature accessible to Assessor.** 

1. **Dashboard** 

From the dashboard, the assessor can select the project and the assessment to view the different reports of the specific project/assessment. 





1. **Assign Assessment** 

By clicking on the Assign assessment menu, the assessor can view the different assessments and to whom the assessments are assigned to. The assessor can also assign an assessment to an Assessee* by clicking on the “Assign Assessment” button and by providing the required details. The Assessor must check “Review Required” so that the assessor can review an assessment in “Review Assessment” tab. 

The Assessor can also filter the assessments based on the assessment status by clicking on the filter icon at the right side of “Assessment Status” column.

**Note1:** *Before assigning the assessment, the Assessee needs to be assigned to the BU/department which can be done by the app admin under Settings>User Management.*  

**Note2:** *The assessment needs to be under the published status to be assigned to an Assessee* 

\*Due date: The date by which the assessment needs to be completed. 









1. **Published Assessment** 

The Assessor can view different assessments that have been published by the SME by accessing the “Published assessment menu”. The assessor can view different questions assigned to the assessment by clicking on the assessment id. 





**5.4 Review Assessment:**  

The Assessor can Review the assessment taken by the assessee and “accept” or “reject” it. On clicking “Accept” the assessor needs to give feedback and submit it. After Reviewing the assessment, the assessor can view the assessment on clicking “view” button under “Actions” column. 













**5.5 Discussion Forum** 

The assessor can view the list of questions and can even search a question which has feedback added to it by the assessee. The assessor can then add relevant comment to the question.




## <a name="_toc135992015"></a>Assessee 
- Age: 25-30 years 
- Experience: Approx. 0 to 8 years working at a junior level and contributing to the development of the product. 
- Functional Area of Work:  Product development/L1 support 
- Personal Challenges at work: Work life balance. 

On login, Assessee* has access to the below mentioned menu items:  

- Dashboard 
- My Assessments 
- Discussion Forum 

**Detailed description of each Menu item and feature accessible to Assessee** 

1. **Dashboard** 

The assessee can view the number of assessments assigned, overdue, completed and rejected assessments by accessing the dashboard menu.  

The assessee can also access the options to Take/ Retake an assessment from the dashboard. 





**6.2 My Assessments**  

The assessee can view the assigned assessments and can take/retake assessments. Details like  

Assessment id, Assessment Name, Project Name, Due Date, Review, Reviewed By, Reviewed Date and Status. 



**6.3 Discussion Forum** 

The Assessee can view the list of questions for which he has given feedback here. The other Personas from the company which are “Sponsor”, “SME” and “Assessor” can add relevant comments to a particular question. Only those questions will be visible for which feedback has been provided by the Assessee which can be done by going to – My Assessments -> Take/Retake Assessment -> Give Feedback.


After giving a feedback, Click on Discussion Forum to view the Question.


# <a name="_toc135992016"></a>Flow Of the Application
1. **System Admin**
   1. System Admin will create Area Paths, Questions, Assessments and Recommendations for Area Path, which will be visible to all the registered customers.
   1. ` `System admin adds customers, subscriptions and app admin.
1. **App Admin**
   1. ** App Admin can login with the credentials which system admin created after adding the Subscription for the respective company.
   1. ` `The app admin needs to add details in the email configuration in settings or can use default email. After that the app admin needs to create users with different personas in user management tab.
   1. ` `Next the app admin needs to add a project and then assign an assessor to it.
1. **SME**
   1. ** The SME can add new Area Path or use the default Area Path. Then he needs to select questions from the Question Bank and create Assessments.
   1. ` `The SME needs to publish the Assessments in Assessment List for the Assessor to view them.
1. **Assessor**
   1. ** The Assessor needs to Assign Assignments to the Assessee from Assign Assessments tab and while assigning the assessee he needs to check the “Review Required” checkbox.
   1. ` `The Assessee can review assessments and once the assessment has been reviewed the maturity level is visible in the Dashboard
1. **Assessee**
   1. ** The Assessee can view Assigned Assignment in the Dashboard and can take the assessments. 
1. SME
   1. ` `The SME can add Goals from Goal Tracker to achieve a desired Assessment level. He can also view the Published assessments.



Registered Office Address: #100, 4<sup>th</sup> Cross, Chikkaramaiah Layout, Jinkathimanahalli Main Road, Bengaluru – 560036      

Mobile: +91 080 28474611 | Email: <info@devopsenabler.com> | Website: https://devopsenabler.com


