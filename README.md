
# HPCL Fire & Safety Inspection Management System
## 18. Application Screenshots

### Login Page
![Login Page](Login.png)

### My Tasks
![My Tasks](AllForms.png)

### Inspection Form
![Inspection Form](Inspection Form.png)

### Inspection Records
![Inspection Records](Inspection Records.png)


## Application Screenshots

<p align="center">
  <img src="Login.png" width="30%" alt="Login Page"/>
  <img src="AllForms.png" width="30%" alt="Task Page"/>
  <img src="Inspection Form.png" width="30%" alt="Inspection Form"/>
  <img src="Inspection Records.png" width="30%" alt="Inspection Records"/>
</p>

## 1. Project Overview
The **HPCL Fire & Safety Inspection Management System** is a web-based application developed to digitalize the Fire & Safety inspection process at Hindustan Petroleum Corporation Limited (HPCL). Traditionally, Fire & Safety inspections are recorded using physical forms and maintained as paper-based documents. Managing these records manually can make it difficult to store, search, retrieve, and maintain inspection history.This application replaces the manual inspection-recording process with a centralized digital platform. It allows employees to select inspection forms, enter inspection details, save incomplete inspections as drafts, submit completed inspections, and retrieve previously created inspection transactions.The application follows a **dynamic form-generation approach**, where form definitions, sections, fields, field types, and options are maintained in the database. Based on this configuration, the frontend automatically generates the corresponding inspection form.Each inspection activity is maintained as a separate transaction. Employees can use the same inspection form multiple times without overwriting previously created inspection records.

## 2. Project Objectives
The main objectives of this application are:
- To replace manual Fire & Safety inspection forms with a digital solution.
- To maintain inspection records in a centralized database.
- To reduce paper-based documentation and manual record maintenance.
- To make inspection transactions easier to search and retrieve.
- To allow employees to save incomplete inspections and continue them later.
- To provide a common and reusable approach for generating multiple inspection forms.
- To maintain inspection data in a structured and organized manner.
- To improve the accessibility and management of historical inspection records.
- 
## 3. Key Features

### 3.1. Employee Login
- Provides an entry point for authorized employees.
- Employees can access the application after successful authentication.
- Application pages and operations can be controlled based on configured permissions.

### 3.2. Home Page / My Tasks
- Displays the available Fire & Safety inspection forms.
- Allows employees to select the required inspection form.
- Provides easy navigation to inspection activities.
- Helps employees access the forms they need to complete.

### 3.3. Dynamic Inspection Forms
- Inspection forms are generated using database configurations.
- Form sections and fields are retrieved from the backend through REST APIs.
- Different field types are rendered dynamically in React.
- Supports configured controls such as text fields, date fields, dropdowns, checkboxes, and other supported input types.
- Field options and display sequences are maintained in the database.
- Expandable and collapsible sections provide a better user experience.

### 3.4. Save Inspection as Draft
- Employees can save inspection details without completing the entire form.
- Incomplete inspection records are stored as saved transactions.
- Previously entered answers are retrieved when the transaction is reopened.
- Employees can continue entering the remaining information.
- The same transaction is updated instead of creating a new transaction every time it is saved.

### 3.5. Submit Inspection
- Employees can submit completed inspection forms.
- Required field validations are performed before final submission.
- Submitted transactions are maintained separately from saved transactions.
- Submitted inspection records can be viewed later.
- Editing and deletion of submitted records depend on configured application permissions and business rules.

### 3.6. Inspection Transactions Dashboard
Provides a centralized view of inspection transactions. Main functionalities include:
- Display total inspection transactions.
- Display saved and submitted transaction counts.
- Show transaction ID and inspection form name.
- Display employee information.
- Show transaction creation and last-updated timestamps.
- Search for inspection transactions using supported details.
- Filter transactions based on their status.
- Reopen saved transactions and continue editing.
- View previously submitted inspection records.
- Delete records where permitted by the configured access rules.

### 3.7. Multiple Inspection Transactions
- The same inspection form can be used to create multiple transactions.
- Each transaction receives its own unique submission ID.
- Answers are stored separately for each transaction.
- Existing inspection records are not overwritten when a new transaction is created.
- Historical inspection information can be retrieved using the transaction reference.

## 4. Supported Inspection Forms
The application is designed to support the following 11 Fire & Safety inspection forms:
1 DCP Tender Test 
2 Foam Line Testing 
3 Fire Vehicle Test 
4 FIR Format 
5 Fire Water Line Leak 
6 HVLR Testing 
7 FT-4 Testing 
8 Form Nurser Test 
9 Water Spray System 
10 Trailer Fire Pump Truck 
11 Sprinkler System (Unit Equipment) 
Each inspection form has its own configured sections, fields, options, and validation requirements.The application retrieves these configurations from the database and generates the corresponding user interface dynamically.

## 5. Application Workflow
The overall application workflow is explained below:

```text
              Employee Login
                    |
             Home Page / My Tasks
                    |
          Select Inspection Form
                    |
          Load Form Configuration
                    |
           Display Dynamic Form
                    |
         Enter Inspection Details
                    |
              +-----+-----+
              |           |
             Save       Submit
              |           |
          Saved/Draft  Submitted
              |           |
       Reopen and Edit  View Record
              |           |
              +-----+-----+
                    |
       Inspection Transactions
```

### Transaction Lifecycle
**Step 1: Select Inspection Form**
The employee opens the Home Page / My Tasks section and selects the required inspection form.

**Step 2: Load Form Configuration**
The frontend sends the selected form ID to the backend. Spring Boot retrieves the corresponding form information, sections, and field configurations from the database.

**Step 3: Display Dynamic Form**
The backend returns the form configuration through a REST API. React uses the returned information to generate the form dynamically.

**Step 4: Enter Inspection Details**
The employee enters the required inspection information, observations, and other configured details.

**Step 5: Save as Draft**
When the employee clicks Save, the application stores the transaction and its entered answers. The transaction remains available for future updates.

**Step 6: Reopen Saved Transaction**
The employee can select a saved transaction from the Inspection Transactions page. The application retrieves the existing transaction and its previously entered answers.

**Step 7: Submit Inspection**
After completing the inspection, the employee clicks Submit. The application validates mandatory fields and updates the transaction status to Submitted.

**Step 8: View Inspection History**
Saved and submitted transactions can be accessed through the Inspection Transactions dashboard, subject to application permissions.

---


## 6. Dynamic Form Generation Architecture
One of the important features of this project is its database-driven dynamic form architecture.Instead of developing 11 separate hardcoded React forms, the application uses a common form-rendering approach.
### How Dynamic Form Generation Works
       Form Master Configuration
                    |
        Field Configuration Table
                    |
            Spring Boot Backend
                    |
            REST API Response
                    |
              React Frontend
                    |
          Read Sections and Fields
                    |
         Identify Configured Field Type
                    |
          Generate Form Controls
                    |
          Employee Enters Answers
                    |
             Save / Submit
                    |
                Database
### Backend Processing
1. The frontend requests an inspection form using its unique Form ID.
2. Spring Boot retrieves the form details from the form master table.
3. The backend retrieves the corresponding field configurations.
4. Fields are organized based on their section and configured sequence.
5. The backend prepares a structured response containing form information, sections, and fields.
6. The response is returned to the React frontend through a REST API.
### Frontend Processing
1. React receives the form configuration from the backend.
2. It reads the section and field information.
3. Based on the configured field type, the appropriate input control is generated.
4. Field options are loaded dynamically where applicable.
5. Employee-entered values are maintained in frontend form state.
6. The entered answers are sent to the backend when the employee saves or submits the transaction.
### Advantages of Dynamic Form Generation
- Reuses common frontend rendering logic.
- Reduces the need for separate hardcoded forms.
- Makes form configuration easier to maintain.
- Allows supported new inspection forms to be introduced through database configuration.
- Maintains consistency across different inspection forms.
- Reduces repeated development work.

## 7. Database Design
The application uses four main database tables to separate inspection form configuration from inspection transaction data.

### 7.1. fsifforms – Form Master Table
This table stores the master information of each inspection form.
Example information:
- Form ID
- Form Name
- Form Title
- Issue Number
- Issue Date
- Revision Number
- Revision Date
- Document Number
**Purpose:** Maintains the basic information and document details of each inspection form.
  
### 7.2. fsiffields – Field Configuration Table
This table stores the configuration of individual fields belonging to different inspection forms.
Example information:
- Field ID
- Form ID
- Field Name
- Field Type
- Field Section
- Field Sequence
- Section Sequence
- Field Options
- Required Status
- Field Group
- Access Information

**Purpose:** Defines which fields should appear in an inspection form, how they should be displayed, and what type of input they should accept.

### 7.3. fsifsubmission – Inspection Transaction Table
This table stores the main information of each inspection transaction.
Example information:
- Submission ID
- Form ID
- Employee Information
- Submission Status
- Created Date and Time
- Last Updated Date and Time
**Purpose:** Maintains the transaction-level information of each inspection activity.
Every new inspection activity creates a separate transaction.

### 7.4. fsifsubmissiondetails – Inspection Answer Details Table
This table stores the answers entered by employees for individual configured fields.
Example information:
- Detail ID
- Submission ID
- Field ID
- Field Value

**Purpose:** Stores the actual inspection answers associated with a particular transaction and its configured fields.
### Database Relationship

**1. fsifforms to fsiffields**
One inspection form can contain multiple configured fields.
For example, the DCP Tender Test form may contain fields for inspection date, shift, vehicle checks, equipment operation, and remarks.

**2. fsifforms to fsifsubmission**
One inspection form can be used to create multiple inspection transactions.
For example, employees can perform the DCP Tender Test multiple times. Each activity is stored as a separate transaction.

**3. fsifsubmission to fsifsubmissiondetails**
One inspection transaction can contain multiple answer records.
Each answer is associated with its corresponding field ID and submission ID.

## 8. Technology Stack
The application uses the following technologies:
| Layer | Technology |
|-------|------------|
| Frontend | React.js |
| Programming Language | Java |
| Backend Framework | Spring Boot |
| Database | MySQL / MariaDB |
| ORM Framework | Hibernate |
| Persistence Layer | Spring Data JPA |
| API Communication | REST APIs |
| HTTP Client | Axios |
| API Testing | Postman |
| Development Tools | Visual Studio Code / Spring Tool Suite |
| Database Management | HeidiSQL |

## 9. Advantages of the Application
### Reduced Paperwork
The application replaces physical inspection forms with digital forms, reducing dependence on paper-based documentation.
### Centralized Record Management
All inspection transactions are maintained in a centralized database, making records easier to manage.
### Easy Retrieval
Employees can search and retrieve saved and submitted inspection transactions without manually searching through physical files.
### Reusable Architecture
A common dynamic form-generation mechanism supports multiple inspection forms and reduces repeated frontend development.
### Better Data Organization
Separating form configuration, transaction information, and inspection answers helps maintain structured records.
### Draft Management
Employees can save incomplete inspections and continue working on them later.
### Transaction History
Each inspection activity is stored separately, helping preserve previous inspection records.
### Maintainability
Changes to supported form fields and options can be managed through database configuration, reducing the need for repeated code changes.

## 10. Future Enhancements
The application can be extended with additional features based on organizational requirements.
- Role-based access control for different employee responsibilities.
- Inspection reports and PDF generation.
- Export inspection records to Excel.
- Digital signatures for inspection approvals.
- Email notifications for submitted inspections.
- Inspection history and audit tracking.
- Dashboard reports and analytics.
- Improved validation and data integrity.

## 11. Conclusion
The HPCL Fire & Safety Inspection Management System provides a digital approach to managing industrial Fire & Safety inspection activities.By replacing manual inspection forms with a centralized web application, it helps organize inspection records, simplify data entry, support draft management, and improve the retrieval of historical transactions.The database-driven dynamic form architecture provides a reusable foundation for managing multiple inspection types without developing a completely separate frontend form for each one.The application is designed to make the inspection-recording process more organized, accessible, and maintainable.

## 12. Author / Project Information

**Project Name:** HPCL Fire & Safety Inspection Management System
**Domain:** Fire & Safety / Industrial Inspection Management
**Frontend:** React.js
**Backend:** Java, Spring Boot
**Database:** MySQL / MariaDB
**Architecture:** Frontend – Backend – Database
**Purpose:** Digitalization of manual Fire & Safety inspection forms and transaction management.
