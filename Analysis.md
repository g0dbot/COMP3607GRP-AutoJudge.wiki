Here on our Analysis page we will discuss topics such as Major requirements and usecases along with the target students for the AutoJudge application.

#### **Major Requirements**  

functional requirements define the specific behavior or functions of a system—what the system should do to meet user needs. These include features like data processing, authentication, and user interactions 


non-functional requirements specify how the system performs its tasks, focusing on attributes like performance, security, [scalability](https://www.geeksforgeeks.org/what-is-scalability/), and usability

The AutoJudge system is designed to automate the grading process for programming assignments. Key requirements are categorized into functional and non-functional requirements:  

**1. Functional Requirements:**  
- **Submission Handling:**  
   - Accept zipped files containing zero or more student submissions.  
   - Extract and process Java files while preserving folder hierarchy.  
- **Code Analysis:**  
   - Evaluate Java classes based on assignment specifications, including naming conventions, methods, constructors, inheritance hierarchies, and relationships.  
   - Detect errors and inconsistencies, such as missing files or incorrect implementations.  
- **Feedback Generation:**  
   - Produce a neatly formatted PDF report for each submission, containing a detailed list of passed and failed tests, corrective feedback, and scores.  
   - Include personalized details (e.g., student ID, filename) in the PDF.  
- **Scoring and Rubric Evaluation:**  
   - Calculate scores based on a predefined rubric and provide a breakdown of marks for each test or class.  
- **Testing Framework:**  
   - Provide a comprehensive test suite for evaluating the performance of submitted Java code.  
- **GitHub Integration:**  
   - Store solution code in a GitHub repository, organized into well-named folders and modules.  

**2. Non-Functional Requirements:**  
- **Platform Independence:** Ensure compatibility with multiple operating systems through proper file path handling.  
- **Performance:** Handle multiple submissions efficiently, with robust error handling for edge cases like missing files or incomplete submissions.  
- **Code Quality:** Follow SOLID principles and employ design patterns to create maintainable, extensible, and clean code.  

---

#### **Use Cases**  
**Primary Use Cases:**  
1. **Lecturer Submits Assignments:**  
   - Lecturers upload zipped files of student submissions for processing.  
   - The system extracts and evaluates the Java files and generates feedback.  

2. **Student Receives Feedback:**  
   - Students download the generated PDF reports to view their grades, test results, and feedback.  

3. **System Administrator Monitors Workflow:**  
   - Maintains the system, ensures file handling is error-free, and updates test cases and grading rubrics as needed.  

**Secondary Use Cases:**  
- **Rubric Customization:** Lecturers update the grading rubric to accommodate assignment-specific requirements.  
- **Performance Testing:** The system administrator runs tests to validate the system’s accuracy and efficiency.

---

#### **Target Students**  
The AutoJudge application targets the following groups of students:  
1. **Undergraduate Programming Students:**  
   - Particularly those studying object-oriented programming or advanced Java concepts, as assignments will involve proper use of classes, methods, and inheritance hierarchies.  

2. **Students Learning Best Practices:**  
   - The system reinforces coding standards by checking adherence to naming conventions, access modifiers, and relationships.  

3. **Students Requiring Prompt Feedback:**  
   - The automated feedback ensures timely corrections, helping students learn from their mistakes before moving on to new topics.  

4. **Final-Year or Advanced Project Students:**  
   - Students who need an automated system for large-scale evaluations of their code submissions.  

By catering to these groups, the AutoJudge system aims to streamline grading processes while enhancing the student learning experience through consistent and constructive feedback.
