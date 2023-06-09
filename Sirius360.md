
<p style="text-align:center;"><img src="https://drive.google.com/file/d/1-SepGIcRZMWlyT2TaWZIFPqYsrlU9Zx8/edit" alt="Logo"></p>
# Sirius360 Application User Document



|  |  **Document Tracking Information**  |  |  |
|----------|----------|----------|----------|
|   **Subject**   |   Sirius360 User Guide   |  **Number**  |  2.0.0  |
|   **Effective Date**   |   yes   |  **Supersedes**  |    |
|   **Latest Revision**   |   yes   |  **Signoff Required.**  |  yes  |
|   **Department**   |   DOE PS   |  **SME/Author**  |	Tanvi Narkhede / Abinash Mohapatra  |
|   **Document Location**   |   DOE SharePoint   |  **Document Type**  |  Internal  |
|   **Document Status**   |   Complete   |    |    |


|    |    |    |
|------------|------------|------------|
|  **Sign Off (if required)**  |  **Typed Name = Electronic Signature**  |  **Date Approved**|
|  Approver  |Santosh  |    |
|    |    |    |





|  |  **Document Change History** |  |  |
|----------|----------|----------|----------|
|   **Version**   |**Author/Editor**   |**Description of Change**  |  **Date**  |
|      |      |      |	    |
|      |      |      |	    |
|      |      |      |	    |
|      |      |      |	    |



## Table of Contents
- [Overview](#Overview)
- [Purpose](#Purpose)
- [Target Audience](#Target-Audience)
- [Definitions](#Definitions)
- [Key Features](#Key-Features)
- [Personas](#Personas)
    - [Sys Admin](#Sys-Admin)
    - [App Admin](#App-Admin)
    - [Sponsor](#Sponsor)
    - [SME](#SME)
    - [Assessor](#Assessor)
    - [Assessee](#Assessee)
- [Flow Of the Application](#Flow-Of-the-Application)



### <u>Overview</u>
Application of choice in the space of DevOps Real-time Maturity Assessment providing instant, reliable metrics on DevOps Implementations. Sirius360 is software which can be used for assessments of projects at enterprise, business unit, program or at project level. 

### <u>Purpose</u>
This Document describes how to use Sirius360, distinct roles, and responsibilities, and lists all the features and functionalities. 

### <u>Target Audience</u>
Business decision makers, consultants, strategists, and specialists. 

### <u>Definitions</u>
+ **User defined areas** 
  - The areas that have been created by a user. 

+ **User defined function**
  - The function that has been created by a user. 

+ **User defined sub function**
  - The sub function that has been created by a user. 

+ **Default areas** 
  - The areas that have been created by the Sys Admin. The default areas can be updated/deleted only by the Sys Admin. 

+ **Default Function**
  - The function that has been created by the Sys Admin. The default function can be updated/deleted only by the Sys Admin. 

+ **Default Sub Function**
  - The Sub Function that has been created by the Sys Admin. The default Sub Function can be updated/deleted only by the Sys Admin. 

+ **User defined questions** 
  - The questions that were created by the SME of an organization. 

+ **Default questions** 
  - The questions that were created by the Sys Admin. The default questions can be updated / deleted only the Sys Admin. 

+ **User defined assessments** 
  - The assessments that were created by the SME of an organization. 

+ **Default assessments** 
  - The default assessments are the ones that were created by the Sys Admin. The default assessments can be updated / deleted only the Sys Admin. 


### <u>Key Features</u>
+  **Login and Logout**
    - Business decision makers, consultants, strategists, and specialists. 

+  **Profile Page**
    - Every role in the application has a profile page which can be accessed to reset the password and to view different notifications. 

+  **Change Password**
    - User can change the password by accessing the profile page (Icon located at top right of application).

**<u>Key features supported by Personas</u>**

|  |  |  |<u>**Personas**</u>|  |  |  |
|------------|:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|
| <u>**Features**</u> | **System Admin** |  **App Admin** | **Sponsor** |  **SME** |  **Assessor** | **Assessee** |
| **Add Project** |  **&#x2717;** |   **&#x2713;**   | **&#x2717;**   | **&#x2717;** |  **&#x2717;** |   **&#x2717;** |
| **Area Path**   | **&#x2713;** |   **&#x2717;**   | **&#x2717;**   | **&#x2713;**   | **&#x2717;**   | **&#x2717;** |  
| **Assessment List** | **&#x2713;** |  **&#x2717;** |  **&#x2717;** |  **&#x2713;** |  **&#x2717;** | **&#x2717;** |  
| **Assign Assessment** | **&#x2717;** |  **&#x2717;** |  **&#x2717;** | **&#x2717;** |  **&#x2713;** | **&#x2717;** | 
| **Assign Assessor** | **&#x2717;** |  **&#x2713;** |  **&#x2717;** |  **&#x2717;** |  **&#x2717;** | **&#x2717;** |
| **Audit Trail** | **&#x2717;** |  **&#x2713;** |  **&#x2717;** |  **&#x2717;** |  **&#x2717;** |  **&#x2717;** | 
| **Community** |   **&#x2713;** |   **&#x2717;** |   **&#x2717;** |   **&#x2713;** |  **&#x2717;** |   **&#x2717;** | 
| **CSAT** |  **&#x2713;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** | 
| **Customer** |   **&#x2713;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** | 
| **Dashboard** | **&#x2717;** |   **&#x2717;** |   **&#x2713;** |   **&#x2713;** |   **&#x2713;** |   **&#x2713;** |
| **Discussion Forum** |  **&#x2717;** |   **&#x2717;** |   **&#x2713;** |   **&#x2713;** | **&#x2713;** |   **&#x2713;** |
| **Goal Tracker** |   **&#x2717;** |   **&#x2717;** |   **&#x2713;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** |
| **My Assessment** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** |   **&#x2713;** |  
| **Published Assessment** |   **&#x2717;** | **&#x2717;**  | **&#x2713;** |  **&#x2717;** |  **&#x2713;** |   **&#x2717;** |  
| **Question Bank** |   **&#x2713;** |   **&#x2717;** |   **&#x2717;** |   **&#x2713;** |   **&#x2717;**   | **&#x2717;** | 
| **Recommendation** |   **&#x2713;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;**   | **&#x2717;** | 
| **Review Assessment** |    **&#x2717;**   | **&#x2717;** |   **&#x2717;** |   **&#x2717;**   | **&#x2713;** |   **&#x2717;** | 
| **Setting** |  **&#x2717;** |   **&#x2713;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** |   **&#x2717;** |  

### <u>Personas</u>
By default, there are Six types of User personas defined. Personas are a generalized way of talking about the ideal target we are aiming to communicate with and design for. Personas are people who use Sirius360. They may or may not be the person in the organization but working in a similar role with distinct job tiles.  
If a new user persona is needed, or an existing user defined persona has to be updated, see our guide on How to Create a User Persona. They help us not only define our messaging and marketing delivery, but also our product. Keeping personas in mind allows us to use the correct language and make the best decisions to address their specific problems and pain points.  
We describe the following personas in terms of the jobs they do, their motivations and challenges. Understanding our users through this lens helps us contribute to a product that supports their workflow. 
+ Sys Admin  
+ App Admin 
+ Sponsor 
+ SME 
+ Assessor 
+ Assessee


