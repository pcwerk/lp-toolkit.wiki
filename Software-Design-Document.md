
# Software Design Document for Behavioral Cognition Project

Version 1.0 approved

Prepared by Deep Bhakta, Yizhang Cao, Iris Ha, Erick Agustin Herrera, Shant Hovagimian, Daniel Ontiveros, Jorge Pena, Arturo Rodriguez, David Santini, Izeth Torres

Behavioral Cognition

September 22, 2023


***

## Revision History
| Name | Date | Reason For Changes | Version |
| ---- | ---- | ------------------ | ------- |
| Iris Ha |   12/5/2023   |    Starting Documentation     |  1.0  |
|  |         |              |       |
 
> <Add rows as necessary when the document is revised.  This document should be consistently updated and maintained throughout your project.  If ANY requirements are changed, added, removed, etc., immediately revise your document.>  

***

## 1. Introduction

### 1.1 Purpose
This software design document is for lp-toolkit version 1.0. This document will go over the thought process of developing lp-toolkit and the architecture.
> Identify the product whose software requirements are specified in this document, including the revision or release number. Describe the scope of the product that is covered by this SRS, particularly if this SRS describes only part of the system or a single subsystem.

### 1.2 Document Conventions
Describe any standards or typographical conventions that were followed when writing this SRS, such as fonts or highlighting that have special significance. For example, state whether priorities for higher-level requirements are assumed to be inherited by detailed requirements, or whether every requirement statement is to have its own priority.

### 1.3 Intended Audience and Reading Suggestions
Document’s audience is for developers, users and testers for this software. This document will give a more detailed overview of the project, giving information about its goal, overall architecture and technical information.

> Describe the different types of reader that the document is intended for, such as developers, project managers, marketing staff, users, testers, and documentation writers. Describe what the rest of this SRS contains and how it is organized. Suggest a sequence for reading the document, beginning with the overview sections and proceeding through the sections that are most pertinent to each reader type.

### 1.4 System Overview
There will be a frontend, backend, and langchain containers. Frontend displays chat box on the browser. Backend connects to the frontend, MongoDB, and langchain. langchain container will have the vectorizer, langchain and other mirco-services.

> Provide a general description of the software system including its functionality and matters related to the overall system and its design (perhaps including a discussion of the basic design approach or organization

## 2. Design Considerations
This section describes many of the issues which need to be addressed or resolved before attempting to devise a complete design solution.
### 2.1 Assumptions and Dependencies
Describe any assumptions or dependencies regarding the software and its use. 
These may concern such issues as:
* Related software or hardware
* Operating systems
* End-user characteristics
* Possible and/or probable changes in functionality

### 2.2 General Constraints


> Describe any global limitations or constraints that have a significant impact on the design of the system's software (and describe the associated impact). Such constraints may be imposed by any of the following (the list is not exhaustive):
> * Hardware or software environment
> * End-user environment
> * Availability or volatility of resources
> * Standards compliance
> * Interoperability requirements
> * Interface/protocol requirements
> * Data repository and distribution requirements
> * Security requirements (or other such regulations)
> * Memory and other capacity limitations
> * Performance requirements
> * Network communications
> * Verification and validation requirements (testing)
> * Other means of addressing quality goals
> * Other requirements described in the requirements specification   
> You will not need to include all of these. Only the ones that will influence the design of your software

### 2.3 Goals and Guidelines
lp-toolkit's overarching ambition is to embody accessibility, expedited learning curves, and comprehensive inclusivity—focusing on being effortlessly navigable, swiftly adoptable, and encompassing all necessary components for users. Striving to be user-friendly, it aims to minimize complexities, ensuring a seamless onboarding experience. Embracing the "batteries included" ethos, it aspires to offer a holistic package, minimizing external dependencies, and empowering users with the necessary tools and resources readily available within the toolkit environment.
#### Batteries included
Any LLM(langchain, llama, openAI, etc.) can be used by using a simple API call. This allows users to easily use the software with minimal LLM knowledge.
> Describe any goals, guidelines, principles, or priorities which dominate or embody the design of the system's software. For each such goal or guideline, unless it is implicitly obvious, describe the reason for its desirability. Feel free to state and describe each goal in its own subsubsection if you wish. Such goals might be:
> * The KISS principle ("Keep it simple stupid!")
> * The Software has a mandatory delivery date that must be met (end of the cd3337 class)
> * Emphasis on speed versus memory use
> * The product should work, look, or "feel" like an existing product

### 2.4 Development Methods
Dynamic development in a research project signifies an iterative and adaptable approach, embracing flexibility and evolution as foundational principles. It involves an agile methodology, allowing for continuous refinement, exploration, and adaptation of project components as new insights, technologies, or findings emerge. This approach enables the project to respond swiftly to changing requirements, novel discoveries, or user feedback, fostering innovation and ensuring that the project stays at the forefront of advancements in its field.
> Briefly describe the method or approach used for this software design. If one or more formal/published methods were adopted or adapted, then include a reference to a more detailed description of these methods. If several methods were seriously considered, then each such method should be mentioned, along with a brief explanation of why all or part of it was used or not used.   
> These would be things such as the ‘Water Fall Development’ methods, ‘Agile Development’, ‘Unplanned Mad Scramble Development’, or other development models and variations. Describe how these were applied in the case of your project.


## 3. Architectural Strategies
Docker is used to separate the frontend, backend, and langchain onto their own containers. This allows the use of JavaScript for the front and backend while using python in langchain. MongoDB is used for its noSQL database which makes the data flexible and easy to work with and allows for scalability.
> Describe any design decisions and/or strategies that affect the overall organization of the system and its higher-level structures. These strategies should provide insight into the key abstractions and mechanisms used in the system architecture. Describe the reasoning employed for each decision and/or strategy (possibly referring to previously stated design goals and principles) and how any design goals or priorities were balanced or traded-off. Such decisions might concern (but are not limited to) things like the following:
> * Use of a particular type of product (programming language, database, library, etc. ...)
> * Reuse of existing software components to implement various parts/features of the system
> * Future plans for extending or enhancing the software
> * User interface paradigms (or system input and output models)
> * Hardware and/or software interface paradigms
> * Error detection and recovery
> * Memory management policies
> * External databases and/or data storage management and persistence
> * Distributed data or control over a network
> * Generalized approaches to control
> * Concurrency and synchronization
> * Communication mechanisms
> * Management of other resources   
> Each significant strategy employed should probably be discussed in its own subsection. Make sure that when describing a design decision that you also discuss any other significant alternatives that were considered, and your reasons for rejecting them (as well as your reasons for accepting the alternative you finally chose).

## 4. System Architecture
When the user inputs a query into the chat box it is sent over from the cloud to proxy which directs it to the frontend, backend, or langchain. The frontend is what the user sees in their browser and it is written in html, CSS, and JavaScript. The backend is connected to the frontend, MongoDB, and connects to langchain through an API call. The langchain container has the vectorizer and langchain. The vectorizer rates user queries on a scale of 0-1 based on the importance of the word. Langchain digests the information and returns generative text.

> This section should provide a high-level overview of how the functionality and responsibilities of the system were partitioned and then assigned to subsystems or components. Don't go into too much detail about the individual components themselves (there is a subsequent section for detailed component descriptions). The main purpose here is to gain a general understanding of how and why the system was decomposed, and how the individual parts work together to provide the desired functionality.   
> ![Level 0 DFD](https://github.com/pcwerk/lp-toolkit/assets/64550798/c7fc4624-0101-4d58-a392-8ebd74fa8f5e)   
> This is where the level 0 DFD will probably work best.   
> At the top-most level, describe the major responsibilities that the software must undertake and the various roles that the system (or portions of the system) must play. Describe how the system was broken down into its modules/components/subsystems (identifying each top-level modules/component/subsystem and the roles/responsibilities assigned to it).
> Each subsection (i.e. “4.1.3 The ABC Module”) of this section will refer to or contain a detailed description of a system software component.    
> ![Level 1 Data Flow Diagrams (DFD) and Control Flow Diagrams (CFD) should probably go here](https://github.com/pcwerk/lp-toolkit/assets/64550798/01b3db5d-231b-451f-89f6-705348926fe2)   
> Level 1 Data Flow Diagrams (DFD) and Control Flow Diagrams (CFD) should probably go here.   
> Describe how the higher-level components collaborate with each other in order to achieve the required results. Don't forget to provide some sort of rationale for choosing this particular decomposition of the system (perhaps discussing other proposed decompositions and why they were rejected). Feel free to make use of design patterns, either in describing parts of the architecture (in pattern format), or for referring to elements of the architecture that employ them. Diagrams that describe a particular component or subsystem in detail should be included within the particular subsection that describes that component or subsystem.


## 5. Policies and Tactics
Describe any design policies and/or tactics that do not have sweeping architectural implications (meaning they would not significantly affect the overall organization of the system and its high-level structures), but which nonetheless affect the details of the interface and/or implementation of various aspects of the system. Make sure that when describing a design decision that you also discuss any other significant alternatives that were considered, and your reasons for rejecting them (as well as your reasons for accepting the alternative you finally chose). Such decisions might concern (but are not limited to) things like the following (Must include 5.1, 5.2, and 5.3. The rest of these categories or custom ones can be added as needed.):

### 5.1 Choice of which specific products used
Visual Studio Code. MongoDB. Docker. JavaScript. LangChain. Tailwind.
> (IDE, compiler, interpreter, database, library, etc. ...)
### 5.2 Plans for ensuring requirements traceability
...Describe...

### 5.3 Plans for testing the software
Using Jest to unit test critical functions and modules. Playwright for end-to-end testing to ensure user facing functions are working. CD/CI to automatically test and push the repository, pull requests, etc..

5.# Engineering trade-offs  
	…Describe…

5.# Coding guidelines and conventions  
	…Describe…

5.# The protocol of one or more subsystems, modules, or subroutines  
	…Describe…

5.# The choice of a particular algorithm or programming idiom (or design pattern) to implement portions of the system's functionality  
	…Describe…

5.# Plans for maintaining the software  
		…Describe…

5.# Interfaces for end-users, software, hardware, and communications  
	…Describe…

5.# Hierarchical organization of the source code into its physical components (files and directories).  
	…Describe…

5.# How to build and/or generate the system's deliverables (how to compile, link, load, etc.)  
	…Describe…

5.# Describe tactics such as abstracting out a generic DatabaseInterface class, so that changing the database from MySQL to Oracle or PostGreSQL is simply a matter of rewriting the DatabaseInterface class.

For this particular section, it may become difficult to decide whether a particular policy or set of tactics should be discussed in this section, or in the System Architecture section, or in the Detailed System Design section for the appropriate component. You will have to use your own "best" judgement to decide this. There will usually be some global policies and tactics that should be discussed here, but decisions about interfaces, algorithms, and/or data structures might be more appropriately discussed in the same (sub) section as its corresponding software component in one of these other sections.


## 6. Detailed System Design
Most components described in the System Architecture section will require a more detailed discussion. Each subsection of this section will refer to or contain a detailed description of a system software component. The discussion provided should cover the following software component attributes:
This is where Level 2 (or lower) DFD’s will go. If there are any additional detailed component diagrams, models, user flow diagrams or flowcharts they may be included here.
### 6.x  Name of Component (Module)
#### 6.x.1	Responsibilities
The primary responsibilities and/or behavior of this component. What does this component accomplish? What roles does it play? What kinds of services does it provide to its clients? For some components, this may need to refer back to the requirements specification.
#### 6.x.2	Constraints
Any relevant assumptions, limitations, or constraints for this component. This should include constraints on timing, storage, or component state, and might include rules for interacting with this component (encompassing preconditions, post conditions, invariants, other constraints on input or output values and local or global values, data formats and data access, synchronization, exceptions, etc.)
#### 6.x.3	Composition
A description of the use and meaning of the subcomponents that are a part of this component.
#### 6.x.4	Uses/Interactions
A description of this components collaborations with other components. What other components is this entity used by? What other components does this entity use (this would include any side-effects this entity might have on other parts of the system)? This concerns the method of interaction as well as the interaction itself. Object-oriented designs should include a description of any known or anticipated subclasses, superclass’s, and metaclasses.
#### 6.x.5	Resources
A description of any and all resources that are managed, affected, or needed by this entity. Resources are entities external to the design such as memory, processors, printers, databases, or a software library. This should include a discussion of any possible race conditions and/or deadlock situations, and how they might be resolved.
#### 6.x.6	Interface/Exports
The set of services (classes, resources, data, types, constants, subroutines, and exceptions) that are provided by this component. The precise definition or declaration of each such element should be present, along with comments or annotations describing the meanings of values, parameters, etc. For each service element described, include (or provide a reference) in its discussion a description of its important software component attributes (Classification, Definition, Responsibilities, Constraints, Composition, Uses, Resources, Processing, and Interface).

Much of the information that appears in this section is not necessarily expected to be kept separate from the source code. In fact, much of the information can be gleaned from the source itself (especially if it is adequately commented). This section should not copy or reproduce information that can be easily obtained from reading the source code (this would be an unwanted and unnecessary duplication of effort and would be very difficult to keep up-to-date). It is recommended that most of this information be contained in the source (with appropriate comments for each component, subsystem, module, and subroutine). Hence, it is expected that this section will largely consist of references to or excerpts of annotated diagrams and source code. 


## 7. Detailed Lower level Component Design
Other lower-level Classes, components, subcomponents, and assorted support files are to be described here. You should cover the reason that each class exists (i.e. its role in its package; for complex cases, refer to a detailed component view.)  Use numbered subsections below (i.e. “7.1.3 The ABC Package”.)  Note that there isn't necessarily a one-to-one correspondence between packages and components.

### 7.x  Name of Class or File

#### 7.x.1  Classification
The kind of component, such as a subsystem, class, package, function, file, etc.

#### 7.x.2  Processing Narrative (PSPEC)
A process specification (PSPEC) can be used to specify the processing details

#### 7.x.3  Interface Description

#### 7.x.4  Processing Detail

#### 7.x.4.1 Design Class Hierarchy
Class inheritance: parent or child classes.

#### 7.x.4.2 Restrictions/Limitations

#### 7.x.4.3 Performance Issues

#### 7.x.4.4 Design Constraints

#### 7.x.4.5 Processing Detail For Each Operation


## 8. Database Design
The database used in this project is MongoDB, a NoSQL database that offers high flexibility and scalability. Below are the details of the database design, including the structure of collections and documents, key fields, indexing strategies, and relationships between different data entities.
This database design aims to support the project's current needs while allowing for flexibility and scalability as the project grows and evolves.

## 9. User Interface
The user interface is the application, from the point of view of the users.  Do your classes and their interactions (the logical and process views) impose restrictions on the user interface?  Would removing some of these restrictions improve the user interface?  Use some form of user interface flow model to provide an overview of the UI steps and flows. Don't go into too much refinement. You should include screen shots or wireframe layouts of significant pages or dialog elements. Make sure to indicate which of the system level modules or components that each of these user interface elements is interacting with.

### 9.1  Overview of User Interface

Describe the functionality of the system from the user’s perspective. Explain how the user 
will be  able to use  your system to complete all the  expected  features and the  feedback 
Information that will be displayed for the user. This is an overview of the UI and its use. The user manual will contain extensive detail about the actual use of the software.


### 9.2  Screen Frameworks or Images
These can be mockups or actual screenshots of the various UI screens and popups.


### 9.3  User Interface Flow Model
A discussion of screen objects and actions associated with those objects. This should include a flow diagram of the navigation between different pages.




## 10. Requirements Validation and Verification

Create a table that lists each of the requirements that were specified in the SRS document for this software.
For each entry in the table list which of the Component Modules and if appropriate which UI elements and/or low level components satisfies that requirement.
For each entry describe the method for testing that the requirement has been met. 




## 11.  Glossary
An ordered list of defined terms and concepts used throughout the document. Provide definitions for any relevant terms, acronyms, and abbreviations that are necessary to understand the SDD document.  This information may be listed here or in a completely separate document.  If the information is not directly listed in this section provide a note that specifies where the information can be found.

## 12. References
< List any other documents or Web addresses to which this SDD refers. These may include other SDD or SRS  documents, user interface style guides, contracts, standards, system requirements specifications, use case documents, or a vision and scope document. Provide enough information so that the reader could access a copy of each reference, including title, author, version number, date, and source or location. >  
Brad Appleton <brad@bradapp.net>  http://www.bradapp.net  
https://www.cs.purdue.edu/homes/cs307/ExampleDocs/DesignTemplate_Fall08.doc  


