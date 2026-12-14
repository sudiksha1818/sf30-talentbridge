Day 3 – Candidate and Application Management System

1. Introduction

Today, I learned how to create a Candidate and Application Management System using Salesforce. This system helps store candidate details and manage their job applications.

2. Candidate Object

A Candidate object stores information about people who apply for jobs.

Fields created:

- Candidate Name – Stores the candidate's name.
- Email – Stores the candidate's email address.
- Phone – Stores the candidate's phone number.
- Total Experience – Stores the candidate's work experience.

3. Application Object

An Application object stores information about a candidate's application for a job.

It connects the Candidate object with the Job Opening object.

4. Junction Object

A Junction Object connects two objects and creates a many-to-many relationship.

In this project, the Application object acts as a junction object between Candidate and Job Opening.

Example:

- One candidate can apply for multiple jobs.
- One job can receive applications from multiple candidates.

5. Master-Detail Relationship

A Master-Detail Relationship connects two objects.

In this challenge, two Master-Detail relationships were created:

1. Application – Candidate
2. Application – Job Opening

The Application object is the detail object, and Candidate and Job Opening are the master objects.

6. Stage Picklist

A Picklist allows users to select a value from a predefined list.

The Application Stage field contains:

- Applied
- Screening
- Interview
- Offered
- Hired
- Rejected

The default value is Applied.

7. Roll-Up Summary Field

A Roll-Up Summary field calculates information from related detail records.

In this challenge, an Applicant Count field was created on the Job Opening object.

The COUNT operation automatically counts the applications related to each job opening.

Example:

If two candidates apply for QA Engineer, Applicant Count displays 2.

8. Bonus Challenge

Question: Why can't we create a Roll-Up Summary field on Account to count Job Openings?

Answer: A Roll-Up Summary field works with a Master-Detail relationship. If Job Opening is connected to Account using a Lookup relationship, a Roll-Up Summary cannot be created directly on Account.

9. What I Learned Today

- How to create custom objects.
- How to create custom fields.
- How to create a junction object.
- How to establish Master-Detail relationships.
- How to create Picklist fields.
- How to create Roll-Up Summary fields.
- How to count related records automatically.

10. Final Result

Successfully created a Candidate and Application Management System in Salesforce.

The QA Engineer job opening displayed an Applicant Count of 2.

Key Learning: Salesforce relationships help connect objects and manage related records efficiently.
