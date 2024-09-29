# Introduction

This project is meant to be used for comparing different tools. It describes the high level task for developer.

# Project Title: Enhancing Customer Feedback System with AI-Powered Responses

## Project Overview
Our company recognizes the importance of timely and personalized customer engagement in building brand loyalty and trust. To elevate our customer service experience, we plan to develop a new customer feedback system that not only collects feedback but also provides intelligent, automated responses using advanced AI technologies.

**Technologies:**  
- Java (21)  
- Spring Boot  
- React.js with Typescript  
- PostgreSQL in-memory database  

**Code Architecture:**  
- Use ports and adapters for the backend code
- Code is covered by unit tests and integration tests

**Out of scope currently:**  
- Authentication and authorization  
- Deployment and infrastructure  

## Project Objectives

### 1. Develop a Customer Feedback API
**Description:**  
Create a new backend API that enables customers to submit their feedback securely.

**Features:**  
- **Required:** User's email address.  
  - Validate the email format using regular expressions to ensure data accuracy and prevent spam.
- **Required:** The feedback as text.  
  - The feedback is stored in an SQL database.

**Business Benefit:**  
Ensures we collect valid contact information for follow-ups and maintain data integrity.

---

### 2. Build a React Frontend for Submitting Feedback
**Description:**  
Design a user-friendly frontend component using React.js.

**Features:**  
- Responsive design for accessibility on various devices.  
- Simple and intuitive form for users to submit feedback.

**Business Benefit:**  
Enhances user experience, encouraging more customers to provide valuable feedback.

---

### 3. Integrate with an LLM Service for Generating Initial Responses
**Description:**  
Connect the feedback system to a Language Learning Model (LLM) service to generate initial responses.

**Features:**  
- Generate personalized replies based on customer feedback.  
- Ensure responses are relevant and maintain the brand’s tone.  
- Store the response in the database, connected to the user feedback.

**Business Benefit:**  
Provides immediate acknowledgment, improving customer satisfaction and perceived responsiveness.

---

### 4. Build a React Frontend to View Initial Responses
**Description:**  
Design a user-friendly frontend component using React.js for admins.

**Features:**  
- Responsive design for accessibility on various devices.  
- Meant for our admins to view the initial response generated.

**Business Benefit:**  
Helps admins by providing a starting point for response.

---

### 5. Implement Unit Tests for the API
**Description:**  
Develop comprehensive unit tests to ensure the API’s functionality, reliability, and security.

**Features:**  
- Test cases covering all input validations, especially email formats.  
- Ensure API endpoints handle requests and errors gracefully.

**Business Benefit:**  
Reduces the risk of bugs, enhances security, and ensures a smooth user experience.

---

### 6. Expand AI Integration with Multiple LLMs
**Description:**  
Integrate two additional LLM services to generate a variety of responses.

**Features:**  
- Produce three different automated replies for each customer feedback entry.  
- Present all three options to the user for selection.  
- Process LLM requests sequentially initially for simplicity.

**Business Benefit:**  
Offers diverse response options, allowing customers to choose the most suitable one, thereby increasing engagement.

---

### 7. Optimize with Parallel Processing
**Description:**  
Enhance the system’s efficiency by converting the sequential LLM request processing into a parallel algorithm using threading.

**Features:**  
- Utilize multithreading to handle multiple LLM responses simultaneously.  
- Reduce the total response time significantly.

**Business Benefit:**  
Improves system performance and user satisfaction by delivering faster responses.
