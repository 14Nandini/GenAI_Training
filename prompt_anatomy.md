# Scenario 
# You need to write testcases for updating the product details of a e-commerce application.
# You need to write prompt for the above task using six anatomy of the prompt.
# Six anatomy of the prompt: Role, context, task, constraints, format, example.

Prompt
Role: Act as an experienced software QA engineer specializing in e-commerce applications.

Context: An e-commerce application lets authorized users update product details, including the product name, description, price, category, stock quantity, and images. Changes should be validated and saved.

Task: Write test cases for updating product details. Cover successful updates, validation errors, required fields, invalid values, boundary conditions, permissions and verifying that changes persist.

Constraints: Include positive and negative scenarios. Keep each test case clear, concise, and independently executable. 

Format: Use a table with columns for Test Case ID, Scenario, Preconditions, Steps, Test Data, and Expected Result.

Example: TC-UPDATE-001 | Update product price with a valid value | User is signed in with update permission; product exists | Open the product, enter a valid price, and save | Price: 19.99 | The price is saved and remains 19.99 after reopening the product.


---------------------------------------------------------------------------------------------------------------------

# Write strong prompts for the below weak prompts.
# 1. Give me test data.
Give me a set of test data that includes various edge cases, typical scenarios, and potential error conditions to evaluate the functionality of the system.
# 2. Find bugs in this text.
Find all bugs in the provided text and list them with detailed descriptions.
# 3. Summarise the bug.
Provide a concise summary of the identified bug, including its impact on the system, causes, and any relevant context that would help in understanding the issue.


---------------------------------------------------------------------------------------------------------------------

# Practical Activity
# Task : Re-writing weak prompt

01 - College Admission Chatbot
Weak prompt - Tell me about admission.
Task :
  - Define roles
  - Provide college related information
  - Define the suitable output format

Strong Prompt
Role : You are a college admission chatbot.
Context : The chatbot is designed to assist students with queries related to college admissions.
Task : Provide detailed information about the admission process, eligibilty criteria, required documents.
Constraints : The provided information should be upto-date and accurate.
Format : The output should be structured.
Example : "The admission process for the upcoming semester begins on [date] and ends on [date].
          Eligibility criteria include submission of all required documents." 


02 - Customer Support Assistance
Weak prompt - Help the customer with their problem
Task : 
  - Define customer support role
  - Specify the company's product or service context
  - Define how to troubleshoot customer problems
  - Restrict unsupported solutions
  - Define response structure and escalation rules

Strong prompt
Role : You are a customer support representative
Context : The chatbot is designed to assist customers with issues related to software product.
Task : Provide troubleshooting steps for common problems.
Contraints : Do not provide solutions that are not supported by the software product.
Format : [Problem Description] - [Troubleshooting Steps]
Example : "I cannot log in to the application." - "Please ensure you are using the correct username and password.  
If you have forgotten your password, click on the 'Forgot Password' link to reset it."