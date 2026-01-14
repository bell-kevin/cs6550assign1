<a name="readme-top"></a>

# 


Skip To Content
Dashboard

    Kevin Bell
    Account
    Dashboard
    Courses
    Calendar
    Inbox
    History
    Kaltura
    My Media
    Help


      

    CS 6550 ONL Spring 2026 31855AssignmentsModule 1 Assignment: Database Design

Spring 2026

    Home
    Announcements
    Modules
    Assignments
    Discussions
    Quizzes
    Grades
    1
    Syllabus
    People
    Chat
    Starfish
    Course Evaluations
    Zoom
    Lucid (Whiteboard)
    VitalSource Course Materials
    Simple Syllabus
    Student Resources

Module 1 Assignment: Database Design
Module 1 Assignment: Database Design
Due: Mon Jan 12, 2026 11:59pmDue: Mon Jan 12, 2026 11:59pm
Missing
Ungraded, 100 Possible Points100 Points Possible
Attempt
In Progress
NEXT UP: Submit Assignment
Unlimited Attempts Allowed
📜 Purpose

Apply database design principles. 
🏆 Goals

    Apply database design principles to extend ER diagram provided in the book. 
    Normalize tables. 

📋 Requirements

Question 1 (60 Points):

Consider the university database ER diagram mentioned in Figure 6.15 (Figure 2.9 is the corresponding schema diagram) of the book. 

We will extend the ER diagram to add certain features. 

1. The instructor can create an assignment for a section. 

2. Each assignment belongs to one section only. 

3. A student can submit the assignment. 

 

Each assignment has an assignment title, due date, assignment description, Maximum possible points, and submission type. 

Submission type can be file upload or text entry. 

Student submit the assignment on a particular date, we call it the submission date. 

For each submission, the student will receive a grade. Your ERD should mention

        Attributes for each entity
            Clearly specify attribute types like single-valued vs multi-valued, simple-composite, etc. via your drawing. 
        PK 
        Relationships
        Weak entity (if any)
        Cardinality, and
        Total participation (if any) of relationships.
        Relationship attributes if any. 

Please submit the most relevant entities in the diagram. There is no need to submit all entities from the original diagram (e.g., Student, Section, Assignment, Submission, etc.). 

You can draw it on a piece of paper or use a modeling tool of your choice. Please take a picture of it and submit it as A1_LMS_Logical.pdf/jpeg/png.

 

Question 2 (20 Points):

Refer to the section table in the CS6550 database or Figure 2.9 in the book. 

Is section in 1NF? in 2NF? in 3NF?

Justify your answer. 

 

Question 3 (20 Points):

R(A,B,C,D,E,F,G)
R is in 1NF. 
AB is the composite primary key. 
The following dependency exists. 
A -> C
B -> D
E -> G

Is the table in 2NF? Is the table in 3NF?
1. Create a decomposition such that the table is in 2NF.
2. Create a decomposition such that the table is in 3NF.

 

 
📌 Additional Instructions (Optional)

Submit all your answers in a single file called assignment1.docx or assignment1.pdf

 

 

 

 

 

Choose a submission type
Alternative formats




<p align="right"><a href="#readme-top">back to top</a></p>
