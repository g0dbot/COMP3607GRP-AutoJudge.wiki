_This page will explore the Design Patterns used in this project, how the applications conform to SOLID principles, and the class diagram illustrating the overview of our AutoJudge Application._

**1. JavaJudge and Judge - Template Method Pattern**
The Judge class serves as a base class, defining the overall process of judging an assignment as a series of steps represented by abstract methods:
prepareCriteria(): Sets up the criteria for evaluation.
prepareSubmission(): Prepares the submitted files or code for evaluation.
judgeSubmission(): Evaluates the submission against the criteria.
reportSubmissionResults(): Generates and delivers a report summarizing the evaluation.

The JavaJudge subclass provides the specific implementation of these abstract methods to handle Java assignments. This ensures that the general flow of judging is consistent while allowing customization for specific languages or criteria.


_This implementation follows the Template Method Pattern, where:_
The template (Judge class) provides a fixed structure for the judging process.
The subclasses (JavaJudge) override specific steps, allowing flexibility for different types of assignments without altering the main process.

**SOLID Principles Adhered for JavaJudge and Judge:**

_Single Responsibility Principle (SRP):_
The Judge class is responsible for defining the overall judging process, making it reusable and independent of specific assignment details.
The JavaJudge class handles the logic specific to Java assignments, keeping the responsibilities distinct and modular.

_Open/Closed Principle (OCP):_
The Judge class is open for extension but closed for modification. Adding a new type of judge (e.g., PythonJudge) involves creating a new subclass without changing the existing Judge class.

_Liskov Substitution Principle (LSP):_
Any subclass of Judge, such as JavaJudge, can be used in place of the base Judge class without breaking the system. This ensures compatibility through adherence to the abstract methods defined in Judge.

**Javadocs For JavaJudge and Judge**

_http://127.0.0.1:5500/kurohitsugi/target/site/apidocs/com/hado90/judge/JavaJudge.html_
_http://127.0.0.1:5500/kurohitsugi/target/site/apidocs/com/hado90/judge/Judge.html _


**2. Extractor and ExtractorZip - Strategy Pattern**
The Extractor interface defines a family of algorithms for extracting files from various archive formats.
The ExtractorZip class implements the specific strategy for extracting ZIP files.
By depending on the Extractor abstraction, the system can easily support new archive formats (e.g., RAR, TAR) by introducing new implementations of the Extractor interface.

This follows the Strategy Pattern, where:
The Extractor interface acts as a contract for different extraction strategies.
Concrete implementations (like ExtractorZip) define the specific extraction logic, making the system flexible and extensible.

**SOLID Principles Adhered for Extractor and ExtractorZip:**

_Single Responsibility Principle (SRP):_
The ExtractorZip class is solely responsible for extracting ZIP files.
Tasks like managing directories or file creation are delegated to other classes, such as FileUtility.

_Open/Closed Principle (OCP):_
The system is open to extensions, such as adding support for new archive formats, by implementing the Extractor interface. Existing code remains unchanged.

_Liskov Substitution Principle (LSP):_
Any implementation of the Extractor interface (e.g., ExtractorZip) can replace the Extractor abstraction in the system without causing errors.

_Interface Segregation Principle (ISP):_
The Extractor interface only exposes methods relevant to file extraction, ensuring that classes implementing it are not burdened with unnecessary methods.

_Dependency Inversion Principle (DIP):_
High-level modules like FileManager depend on the Extractor abstraction rather than concrete classes like ExtractorZip. This makes the system flexible and reduces coupling.

**JavaDocs For Extractor,ExtractorZip and File Utilities**

_http://127.0.0.1:5500/kurohitsugi/target/site/apidocs/com/hado90/fileMgt/extractor/Extractor.html_
_http://127.0.0.1:5500/kurohitsugi/target/site/apidocs/com/hado90/fileMgt/extractor/ExtractorZip.html_
_http://127.0.0.1:5500/kurohitsugi/target/site/apidocs/com/hado90/fileMgt/extractor/FileUtility.html_


**3. ProcessLogSubscriber and ProcessLogPublisher - Observer Pattern**
The ProcessLogPublisher class is responsible for generating logs and maintaining a list of subscribers. It serves as the Subject in the Observer Pattern.
The ProcessLogSubscriber class subscribes to updates from the publisher. Whenever new logs are generated, the publisher notifies all its subscribers in real time.
This pattern ensures that multiple subscribers stay updated with the latest log entries without tightly coupling them to the log generation process.
This implementation aligns with the Observer Pattern, where:
The ProcessLogPublisher (Subject) manages the state (logs) and notifies all dependent objects (Observers) when changes occur.
The ProcessLogSubscriber receives updates and performs actions accordingly, such as displaying or processing the logs.

**_Javadocs for ProcessLogSubscriber and ProcessLogPublisher_**

_http://127.0.0.1:5500/kurohitsugi/target/site/apidocs/com/hado90/processLogMgt/ProcessLogSubscriber.html_
_http://127.0.0.1:5500/kurohitsugi/target/site/apidocs/com/hado90/processLogMgt/ProcessLogPublisher.html _

**4. ProcessLogIterator, ProcessLogSubscriber and ProcessLogPublisher- Iterator Pattern**
The ProcessLogIterator provides a mechanism to traverse the logs stored in the ProcessLogPublisher class.
The ProcessLogSubscriber uses the iterator to access and navigate through logs sequentially, without needing to understand the underlying data structure of the logs.
This follows the Iterator Pattern, where:
The iterator encapsulates the logic for accessing elements in the collection (logs) and decouples the traversal mechanism from the log structure.
This allows flexibility in how logs are stored while providing a consistent interface for navigation.

**_Javadocs for ProcessLogIterator, ProcessLogSubscriber and ProcessLogPublisher_**

_http://127.0.0.1:5500/kurohitsugi/target/site/apidocs/com/hado90/processLogMgt/ProcessLogIterator.html_
_http://127.0.0.1:5500/kurohitsugi/target/site/apidocs/com/hado90/processLogMgt/ProcessLogSubscriber.html_
_http://127.0.0.1:5500/kurohitsugi/target/site/apidocs/com/hado90/processLogMgt/ProcessLogPublisher.html _



## Class Diagram Produced by Tiffany Panchum 


**_![Auto Judge Class Diagram](https://github.com/user-attachments/assets/2ec3545d-ea5d-4dba-9ae5-c6694b224e21)_**






