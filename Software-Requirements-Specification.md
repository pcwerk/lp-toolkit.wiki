
# Software Requirements Specification for Behavioral Cognition Project

Version 1.0 approved

Prepared by Deep Bhakta, Yizhang Cao, Iris Ha, Erick Agustin Herrera, Shant Hovagimian, Daniel Ontiveros, Jorge Pena, Arturo Rodriguez, David Santini, Izeth Torres

Behavioral Cognition

September 22, 2023


***


## Revision History
| Name | Date | Reason For Changes | Version |
| ---- | ---- | ------------------ | ------- |
| Iris Ha |  12/4/2023  |   Starting Documentation   | 1.0 |
|   |   |   |   |

> Add rows as necessary when the document is revised.  This document should be consistently updated and maintained throughout your project.  If ANY requirements are changed, added, removed, etc., immediately revise your document.



***


## 1.  Introduction
Computer science senior design project partnering with Behavioral Cognition to make a toolkit that makes creating language processing easier.  The language processing tool kit (lp toolkit) is made to be easy to use without needing the knowledge of how to build a web application and AI. At the current stage lp toolkit is a simple chat box that can answer simple questions using langchain openAI. 

### 1.1 Purpose
Behavioral Cognition documentation for the language processing toolkit(lp-toolkit) version 1.0. This document will go over everything there is about lp-toolkit from the usage to restrictions. 
> Identify the purpose of this document and the product whose software requirements are specified in this document.  Be sure to mention the version / revision / release number of the software and also mention if the document covers all aspects of the software or only a small part of the software.  Do not iterate over the table of contents here.  Give a general overview of what this document contains.

### 1.2 Intended Audience and Reading Suggestions
This document is intended for developers and those interested in AI. For developers using lp-toolkit for personal use it is recommended to go through sections 1-5. For developers using it for business related purposes it is recommended to go through sections 1-6. For those interested in AI and intend to use lp-toolkit to build your own chatbot it is recommended to go through sections 2,3 & 4.

> This section should mention what types of readers the document is intended for such as developers, project managers, marketing staff, users, testers, and documentation writers.
> Describe what this SRS contains and how it is organized.  If each type of reader should interpret this document differently, give a suggested reading sequence for the document that is relevant to that particular reader type.  Example: A tester might only be interested in the detailed requirements list, or the marketing staff may only be interested in the very high level descriptions of the project.

### 1.3  Product Scope
lp-toolkit simplifies AI development for developers, allowing them to create their own AI solutions without requiring a comprehensive understanding of AI principles. The goal of lp-toolkit is to be a toolkit with batteries included. Easy to grasp how to use in a short time. 

> In this section:   
>     • Identify the software product(s) the be produced by name.   
>     • Explain what the software will do.  If necessary mention what the software will not do.   
>     • Describe how the software will be used once released, include benefits of the software, objectives, goals, etc.   
> This section should give a high-level summary of the software.  Do not list all of the requirements here.

### 1.4 Definitions, Acronyms, and Abbreviations
* LLM (Large Language Model)
* AI (Artificial Intelligence) 
* language processing toolkit (lp-toolkit)
> Provide definitions for any relevant terms, acronyms, and abbreviations that are necessary to understand the SRS document.  This information may be listed here, in an appendix at the end of the document, or in a completely separate document.  If the information is not directly listed in this section provide a note that specifies where the information can be found.

### 1.5 References
This section should provide the following:

* A complete list of all documents referenced in the SRS.
* A complete list of any Web addresses referenced in the SRS.
* For each reference mention the title, author, version number, date, and the source or location of the reference.
* Generally you should provide enough information for each reference so the reader of the SRS can easily obtain copies of these references.

References may include items such as: user interface style guides, contracts, standards, other SRS documents, use case documents, supplemental documents that were researched while writing this SRS or while designing the software.



## 2. Overall Description
Computer science senior design project partnering with Behavioral Cognition to make a toolkit that makes creating language processing easier.  The language processing tool kit (lp toolkit) is made to be easy to use without needing the knowledge of how to build a web application and AI. At the current stage lp toolkit is a simple chat box that can answer simple questions using langchain openAI.
> This section explains the general facts that affect the software and its requirements.  You should not state any specific requirements in this section.  Here you will provide a background for the actual list of requirements that will be defined in section 4.  The point in this section, is to give a high level description of the requirements in plain English for the benefit of the customer / client.

### 2.1 System Analysis
lp-toolkit stands as a research-driven endeavor crafted specifically to cater to developers, offering them a streamlined avenue to construct their personalized AI systems. Designed with a "batteries included" approach, it provides developers the flexibility to integrate any Language Model they prefer into their AI projects. This approach liberates developers from model constraints, enabling them to harness the power of diverse Language Models to tailor AI solutions that precisely meet their unique requirements and objectives.
> This section should describe the overall problem the software is design to solve, and the general approach identified or selected to solve it. In particular, this section should:
> * Define and articulate the goals of the project.
> * Present an analysis which identifies all major technical hurdles associated with carrying the project through to completion.
> * Identify the solutions to overcome the technical hurdles.

### 2.2 Product Perspective
lp-toolkit operates within a Docker environment, leveraging containerization for its build and execution processes, while the user interface is accessed through standard web browsers. Conceptually akin to platforms like ChatGPT and Google Bard, lp-toolkit aligns itself with these AI-driven tools in offering a user-friendly interface for specific tasks. In a similar vein, ChatClient stands as another product in the realm of lp-toolkit's objectives, providing an online platform where users can construct personalized AI chatbots, reflecting a shared goal of empowering users in harnessing AI capabilities for their needs.
> This section should show how the software may relate to other products.  If the software is completely independent of any other products / systems, you should also mention that here.  
> If the SRS describes software that is a component of a larger system, this section should describe how the requirements of this software relate to the larger system.  Be sure to mention and identify interfaces between the larger system and the software that this SRS defines.
> This section should also mention how the software in this SRS compares to similar systems currently on the market (if any exist).  Mention similarities / differences / motivations for creating this software when compared to an existing product.  If the software is a completely new innovation, be sure to mention that as well.
> You may provide a block diagram here showing the major components of the larger system, external interfaces, and how your software fits in with the larger system.  This is NOT a design or architecture picture.  It is simply here to provide a context for the reader to understand where your software fits with the larger system.  Your software should be shown as a black box.  Remember, it is the purpose of the Software Design Document to present the internal workings of your product.

### 2.3 Product Functions
lp-toolkit has a chatbox where the user can enter a query and receive a response to the query.

> This section provides a summary of the major functions that the software will perform.  The functions should be organized in a way that makes them understandable to the customer / client or anyone who is reading this document.
> You can provide a bullet list summary of each function and / or provide simple diagrams to show the different functions and their relationships.  Again, these diagrams do not show the design of the product, just the relationships between the functions.
> Again, describe what the functions of the system need to do, not how you are going to implement them.

### 2.4 User Classes and Characteristics
In the lp-toolkit ecosystem, two distinct user levels define the access and functionalities available: regular users and admin users. Regular users are granted access to the browser-based chat user interface, providing them with the primary interaction platform for utilizing the toolkit's features. This interface offers a streamlined experience tailored to meet the specific needs and tasks of regular users, facilitating their engagement with the toolkit's functionalities.
In contrast, admin users enjoy elevated access privileges that encompass not only the regular user interface but also an additional admin user interface web page. This expanded access empowers admin users with enhanced functionalities, allowing them to oversee and manage various aspects of the toolkit. Through the admin interface, they gain control over administrative tasks, such as user management, system configurations, and potentially additional tools or settings exclusive to administrative roles.
By differentiating between regular and admin users, the lp-toolkit ensures a tailored experience for each user level, catering to their respective needs and responsibilities within the toolkit's environment. This hierarchical structure aims to optimize usability while providing necessary controls and capabilities to effectively manage the toolkit's operations.

> Identify the various user classes that you anticipate will use this product. User classes may be differentiated based on frequency of use, subset of product functions used, technical expertise, security or privilege levels, educational level, or experience. Describe the pertinent characteristics of each user class. Certain requirements may pertain only to certain user classes. Distinguish the most important user classes for this product from those who are less important.

### 2.5 Operating Environment
The lp-toolkit is a versatile web-based tool designed for seamless execution via standard web browsers. It harnesses the power of Docker, offering a robust environment for users to optimize workflows and streamline processes. While Docker isn't mandatory for lp-toolkit, its utilization is highly recommended to ensure optimal performance and compatibility across diverse systems. Users engage with the toolkit through simple yet powerful commands executed within their command line or terminal environment. These commands encompass building and running lp-toolkit, providing users with the flexibility and control to navigate the system effortlessly.
By leveraging Docker, lp-toolkit simplifies deployment while maintaining consistency across various platforms. This approach not only ensures a consistent operational environment but also simplifies the deployment process across different systems. By prioritizing accessibility and ease of use, lp-toolkit enables users, regardless of their technical expertise, to seamlessly integrate the toolkit into their workflows. This user-friendly approach fosters inclusivity, empowering a diverse range of users to benefit from lp-toolkit's resources and functionalities with minimal setup and maximum efficiency.

> Provide details on the environment in which the software will live.  This should include the hardware platform, operating system, and any other software components or applications that will affect your software and which have to coexist with your software.

### 2.6 Design and Implementation Constraints

> Give a general description of any items that will influence the ability of the software developers to implement the product. These can include things such as:   
> * Regulatory policies within the organization that may affect development the software.   
> * Hardware limitations   
> * Interfaces with other applications   
> * Parallel operation   
> * Higher-order language requirements   
> * Reliability requirements   
> * Safety and security considerations.   
> * Memory Constraints   
> Be sure to list any constraints that will affect the software.  Generally this is to give an overview of any non-functional requirements that will be detailed in a later section.

### 2.7 User Documentation
Instructions for building and running lp-toolkit will be provided in the README.md files in main directory. Build and run instructions for sub directories(frontend, backend, langchain, etc.) are also provided in README.md file in respective sub directories. 
  
> List any user documentation (user manuals, online guides, tutorials, etc) that will be delivered along with the software.  Specify in what format each document will given.

### 2.8 Assumptions and Dependencies
List any other factors that may affect the requirements stated in this document.  These are not design constraints (as mentioned above) but are factors that if changed will affect the requirements.  
For example, you might assume that a specific operating system is available on the hardware allocated for this product.  If this operating system were not available, then the SRS would have to be changed accordingly.
List any third-party or commercial components that you plan to use.  List any software component dependencies that you might want to reuse from another project.
This section is a catch-all for anything that will affect your software design that did not fit into any of the previous sections.  If anything will affect your requirements, mention it here.

### 2.9 Apportioning of Requirements
List any requirements that might be delayed until future versions of the system.



## 3. External Interface Requirements
Again, this section is a high level description for the non-technical people who may be reading this document.  Everything in this section is to detail how your software interacts with any external interfaces, whether these are other software or even hardware interfaces.

### 3.1 User Interfaces
Describe the logical characteristics of each interface between the software product and the users. This may include sample screen images, any GUI standards or product family style guides that are to be followed, screen layout constraints, standard buttons and functions (e.g., help) that will appear on every screen, keyboard shortcuts, error message display standards, and so on. Define the software components for which a user interface is needed. Details of the user interface design should be documented in a separate user interface specification.
Be sure to mention any requirements that must conform to the Americans with Disabilities Act.

### 3.2 Hardware Interfaces
Describe the logical and physical characteristics of each interface between the software product and the hardware components of the system. This may include the supported device types, the nature of the data and control interactions between the software and the hardware, and communication protocols to be used.
This is not a description of hardware requirements such as "This program will run on a PC with 16 gigabytes of RAM."  This section details the actual hardware devices that your application will interact with.  Items such as robotics components, lighting, audio / video equipment, etc.  If your software does not have an hardware interface requirements, then state this instead.

### 3.3 Software Interfaces
List any other software products and interfaces that your requirements must utilize.  For each required product, list the name, version number, and source.
Document any APIs that your software will have to access in order to interact with other software products.  Also document how your software will communicate / pass information to the external software.
Example, your customer uses MySQL version 1 and you are required to use that in your design, then you must specify this here.
This section is NOT for specifying software that you think would be good to use.  This is for customer-specific requirements that you HAVE to interact with.

### 3.4 Communications Interfaces
Describe the requirements associated with any communications functions required by this product, including e-mail, web browser, network server communications protocols, electronic forms, and so on. Define any pertinent message formatting. Identify any communication standards that will be used, such as FTP or HTTP. Specify any communication security or encryption issues, data transfer rates, and synchronization mechanisms.



## 4. Requirements Specification
This section contains all of the necessary software requirements with enough detail to allow designers to accurately  design the software to satisfy those requirements, and to allow testers of the software to verify that all requirements have been satisfied.  The requirements should include a description of every input to the system, every output, and all functions performed by the system in response to an input or output.
The biggest thing to remember is that this section is for the software developers (technical people) while the previous sections were for the customers / non-technical people.
Also remember that this is not HOW things will be implemented, but WHAT will be implemented.
Requirements should be written according to the following:
* Specific requirements should be correct, unambiguous, complete, consistent, ranked for importance and / or stability, verifiable, modifiable, and traceable.
* Specific requirements should be cross-referenced to earlier documents that are relevant.
* All requirements should be uniquely identifiable using a consistent numbering system, i.e. 1.1, 1.2, 1.1.2, and so on.
* Requirements should be organized in a logical manner to provide the most readability.  

Use the following format for each requirement:  
The system shall... (this means this requirement is mandatory).  
The system should... (this means a desired feature, but may be delayed until later).  
This system may... (A optional, nice-to-have feature that might not be implemented).  
Remember to number each requirement for traceability.  Use a system such as 1.1, 1.1.1, 1.1.2.1, and so on.  Each requirement need to be testable.  Avoid statements that are general and vague such as "The system shall be easy to use."  or "The system shall be developed using good software engineering practices."

Do not include examples.  Remember that this is a specification and the designer should be able to read this and build the system without having to bother the customer again.  Every minute detail must be documented here.

EVERYTHING in section 4 must be written following the above guidelines.

### 4.1 Functional Requirements
Functional requirements define the fundamental actions that must take place in the software in accepting and processing the inputs and in processing and generating the outputs.  These are generally listed as “shall” statements starting with "The system shall…”  

These include:
* Validity checks on the inputs
* Exact sequence of operations
* Responses to abnormal situation, including
    - Overflow
    - Communication facilities
    - Error handling and recovery
* Effect of parameters
* Relationship of outputs to inputs, including
    - Input/Output sequences
    - Formulas for input to output conversion

It may be appropriate to partition the functional requirements into sub-functions or sub-processes.  This does not imply that the software design will also be partitioned that way.
This section should be as detailed as possible, again, listing WHAT your software is going to do, not HOW you are going to accomplish it.

### 4.2 External Interface Requirements
This contains a detailed description of all inputs into and outputs from the software system.  It complements the interface descriptions in section 3 but does not repeat information there. Remember section 3 presents information oriented to the customer/user while section 4 is oriented to the developer.

It contains both content and format as follows:  
* Name of item
* Description of purpose
* Source of input or destination of output
* Valid range, accuracy and/or tolerance
* Units of measure
* Timing
* Relationships to other inputs/outputs
* Screen formats/organization
* Window formats/organization
* Data formats
* Command formats
* End messages

### 4.3 Logical Database Requirements
This section specifies the logical requirements for any information that is to be placed into a database.  

This may include:
* Types of information used by various functions
* Frequency of use
* Accessing capabilities
* Data entities and their relationships
* Integrity constraints
* Data retention requirements

If the customer provided you with data models, those can be presented here.  ER diagrams (or static class diagrams) can be useful here to show complex data relationships.  Remember a diagram is worth a thousand words of confusing text.

### 4.4 Design Constraints
Specify design constraints that can be imposed by other standards, hardware limitations, etc.  This should be a more technical description of the overview given in section 2.5.


## 5. Other Nonfunctional Requirements
### 5.1 Performance Requirements
This section specifies any numerical / statistical requirements imposed on the software such as:

* The number of terminals to be supported
* The number of simultaneous users to be supported
* Amount and type of information to be handled

Dynamic numerical requirements may include, for example, the numbers of transactions and tasks and the amount of data to be processed within certain time periods for both normal and peak workload conditions.
All of these requirements should be stated in measurable terms. For example, "95% of the transactions shall be processed in less than 1 second" rather than, "An operator shall not have to wait for the transaction to complete."
> (Note:  Numerical limits applied to one specific functional requirement are normally specified as part of that requirement and should be listed in section 4.  This part is more for performance / statistical requirements imposed on the entire system as a whole.)

### 5.2 Safety Requirements
Specify those requirements that are concerned with possible loss, damage, or harm that could result from the use of the product. Define any safeguards or actions that must be taken, as well as actions that must be prevented. Refer to any external policies or regulations that state safety issues that affect the product’s design or use. Define any safety certifications that must be satisfied.

### 5.3 Security Requirements
Specify any requirements regarding security or privacy issues surrounding use of the product or protection of the data used or created by the product. Define any user identity authentication requirements. Refer to any external policies or regulations containing security issues that affect the product. Define any security or privacy certifications that must be satisfied.

### 5.4 Software Quality Attributes
Specify any additional quality characteristics for the product that will be important to either the customers or the developers. Some to consider are: adaptability, availability, correctness, flexibility, interoperability, maintainability, portability, reliability, re-usability, robustness, test-ability, and usability. Write these to be specific, quantitative, and verifiable when possible. At the least, clarify the relative preferences for various attributes, such as ease of use over ease of learning.

### 5.5 Business Rules
List any operating principles about the product, such as which individuals or roles can perform which functions under specific circumstances. These are not functional requirements in themselves, but they may imply certain functional requirements to enforce the rules.



## 6. Legal and Ethical Considerations
Discuss any legal and/or ethical issues involved in the project. Justify the decisions made based on legal and/or ethical principles.

## Appendix A: Glossary
Define all the terms necessary to properly interpret the SRS, including acronyms and abbreviations. You may wish to build a separate glossary that spans multiple projects or the entire organization, and just include terms specific to a single project in each SRS.
If this section is very short you may include it in section 1.4.  If your list is very long you may include it here and put a reference to this Appendix in section 1.4.


## Appendix B: Analysis Models
Optionally, include any pertinent analysis models, such as data flow diagrams, class diagrams, state-transition diagrams, or entity-relationship diagrams.


## Appendix C: To Be Determined List
Collect a numbered list of the TBD (to be determined) references that remain in the SRS so they can be tracked to closure.

