# Introduction

This project is meant to be used for comparing different tools. It describes the high level task for developer.

# Common prompt
I have a software development task, help me implement this. Provide directory structure and file contents. I want the files to be inside shell script that creates all those files for me. Use latest dependencies and best practices if not explicitly defined.

# Collecting user's feedback

## Project Overview
Our company recognizes the importance of timely and personalized customer engagement in building brand loyalty and trust. To elevate our customer service experience, we plan to develop a new customer feedback system.

**Technologies:**  
- Java (21)  
- Spring Boot  
- React.js with Typescript  
- PostgreSQL database running inside docker compose for development

**Code Architecture:**  
- Use ports and adapters for the backend code or MVC Layered
- Code is covered by unit tests and integration tests

**Out of scope:**  
- Authentication and authorization  
- Deployment and infrastructure  

## Project Objectives

### 1. Develop a Customer Feedback REST API
**Description:**  
Create a new backend REST API that enables customers to submit their feedback securely.

**Features:**  
- **Required:** User's email address.  
  - Validate the email format using regular expressions to ensure data accuracy and prevent spam.
- **Required:** The feedback as text.
  - The feedback is stored in an SQL database in UTF-8 encoding.

**Business Benefit:**  
Prepares backend for front end work with stable backend API that maintains data integrity.

---

### 2. Build a React Frontend for Submitting Feedback
**Description:**  
Design a user-friendly frontend component using React.js.

**Features:**  
- Responsive design for accessibility on various devices.  
- Simple and intuitive form for users to submit feedback.
- Use best practises for design and styles.
- Use Bootstrap

**Business Benefit:**  
Enhances user experience, encouraging more customers to provide valuable feedback.

---

### 3. Add Name field for the feedback form
**Description:**
Add new field "name" for the feedback form.

##Requirements:**
- Add this to all layers, frontend, rest-api and database.
- Don't forget to modify automated tests.


