_Here on our Analysis page we will discuss topics such as Major requirements and usecases along with the target students for the AutoJudge application._

#### **Major Requirements**   

_**1. Functional Requirements:**_

_-File Acceptance and Extraction:_ Project must accept and extract a zipped file containing zero or more student submissions as zipped files.

_-Evaluation:_ Analyze Java classes based on assignment specifications such as class/method/attribute naming conventions and types, behaviour and functionality of methods, expected abstractions and inheritance hierarchies.

_-Report Genertion:_ A PDF file should be produced which contains all of the Java classes along with their status (Pass/Fail) with corrective feedback.

_-Grade Calculation:_ A score should be generated using a assigned rubric with a breakdown of the marks per test for each class.

_-System Perfomance:_ A Test suite to evaluate the system's performance.

_-Storage:_ Use the Github platform to store the project



_**2. Non-Functional Requirements:**_

_-Compatability:_ Ensure compatibility with multiple operating systems through proper file path handling.  

_-Submission Handling:_Handle multiple submissions efficiently, with robust error handling for edge cases like missing files, incomplete submissions or wrong file types.  

_-Code Quality:_ Follow SOLID principles and design patterns with little to no code smells to provide maintainable, extensible, and clean code.  


#### **Use Cases**
Use Case: Automated Judge
Actors:Lecturer,Students 
Purpose: 
Type:Primary 
Description: A lecturer uploads a zipped file containing zipped student submissions.The system unzips and extracts these files placing them in a destination folder. The Java files are then evaluated and a detailed PDF report is generated for each student to view.

1.Lecturer accesses Automated Judge System 
2.Lecturer uploads a zipped file containing the students zipped submissions.
3.The system extracts the contents and places the Java file into a destination folder.
4.The system evaluates the submissions based on the rubric supplied by the lecturer. 
5.PDF Feedback report with the student information is generated and also placed in a folder containing students' reports.


#### **Target Students**  
The AutoJudge application's target group are students and lecturers who are currently studying Object Oriented Programming I at The University of the West Indies, St.Augustin providing them with prompt and personalized feedback. 