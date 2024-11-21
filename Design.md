This page will explore the Design Patterns used in this project, how the applications conform to SOLID principles, and the class diagram illustrating the overview of our AutoJudge Application.

**_1.JavaJudge and Judge Template Method Pattern:_ **

The Judge class defines a template that defines the overall flow of judging a submission in the form of abstract methods such as (prepareCriteria, prepareSubmission, judgeSubmission, reportSubmissionResults) that are customized in the JavaJudge subclass.This follows the Template Method Pattern as the base template, Judge, is a skeleton and the subclass, JavaJudge, defines the specifics.

**_SOLID Principles Adhered for JavaJudge and Judge:_**

_Single Responsibility Principle (SRP): _
JavaJudge: Implements the specific logic for judging Java assignments.
Judge: Abstracts the general flow of judging assignments.

_Open/Closed Principle (OCP) for Judge_
The Judge class is open for extension but closed for modification. For example, extending the Judge class with JavaJudge allows new behavior without altering the base class.

_Liskov Substitution Principle (LSP) for JavaJudge_
The JavaJudge class can replace the base Judge class without affecting functionality, as it adheres to the contract defined by the abstract methods in Judge.


_**2.Extractor and ExtractorZip Strategy Pattern **_
The Extractor interface defines a family of algorithms with the purpose of extracting files from different types of archives. The implementation via the ExtractorZip class uses a specific strategy for extracting ZIP files independent of the clients who use it. This code can be extended to allow other compressed file formats to be extracted via the Extractor interface.

**_SOLID Principles Adhered for JavaJudge and Judge:_**
_Single Responsibility Principle Adhered for File Utility and ExtractorZip_ 
The ExtractorZip class solely handles ZIP file extraction. Other functionality such as folder creation is passed to other classes such as  the FileUtility class.

_Open/Closed Principle Adhered for File Extractor_
The system is open for extension but closed for modification. New extractors can be added by implementing the Extractor interface and registering them without modifying existing code.The filtering logic in filterDirectoryContentByTypes allows for dynamic extensions via parameters (e.g., new file types).

_Liskov Substitution Principle Adhered for ExtractorZip 
The Extractor interface ensures that any implementation (ExtractorZip or others) can be substituted without altering the behavior of the FileManager.

_Interface Segregation Principle Adhered for Extractor_
The Extractor interface ensures that only relevant methods for extraction are exposed to its implementations.
Clients (e.g., FileManager) depend on abstractions like Extractor and FileUtility rather than concrete implementations.

_Dependency Inversion Principle Adhered for FileManager_
High-level modules (FileManager) depend on abstractions (Extractor, FileUtility) rather than concrete implementations.
The FileManager does not directly create or manage the details of file extraction but delegates this to the Extractor interface and its implementations.


3.ProcessLogSubscriber and ProcessLogPublisher Observer Pattern
ProcessLogSubscriber subscribes to updates from the ProcessLogPublisher which notifies the subscriber in real-time when new logs are generated. From this, the ProcessLogPublisher acts as the subject which the ProcessLogSubscriber is the Observer to receive updates based on the state of ProcessLogPublisher.

4.ProcessLogIterator and ProcessLogSubscriber Iterator Pattern
The ProcessLogSubsciber traverses logs via the ProcessLogIterator in the ProcessLogPublisher. This aligned with the Iterator pattern's goal of decoupling data structures from iteration mechanisms.



## Class Diagram Produced by Tiffany Panchum 


**_![Auto Judge Class Diagram](https://github.com/user-attachments/assets/2ec3545d-ea5d-4dba-9ae5-c6694b224e21)_**






