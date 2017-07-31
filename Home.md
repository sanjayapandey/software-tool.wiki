Requirement Engineering of Cyber-physical system tool support ​

Sanjaya Pandey
Department of Computer Science
University of North Dakota
sanjaya.pandey@und.edu
Subik Pokharel
Department of Computer Science
University of North Dakota
subik.pokharel@und.edu


Abstract— The current ongoing work of the OpenOrbiter CubeSat Development Initiative is to build a small spacecraft system using open source software and open hardware principles. The main objective of the development is to give access to space for little payloads, which can be planned and executed by researchers, designs and even understudies majoring in science, technology, engineering, and math (STEM) and different orders to play out a huge number of planned missions. To design and develop any system, requirement engineering plays a vital role as it describes the functional and non-functional requirements of the system. The work presented in this paper is focused on developing a requirement engineering tool that can be used to increase the requirement elicitation and specification of system-wide qualities based on the use of quality attribute scenarios. The model-based requirement engineering tool described in the paper allows to link non-functional requirements and functional requirements. It utilizes quality attribute scenarios (templates) which is proposed by  Carnegie Mellon Software Engineering Institute (SEI). 
Keywords— Requirement Engineering, Requirement Engineering Tool, Cyber-Physical System, CubeSat, Quality Attributes.
I. Introduction
 “Cyber-physical systems (CPS) are engineered systems that are built from and depend upon the synergy of computational and physical components” [1]. With cyber-physical systems, we “will be able to observe, change and even customize certain aspects of the physical environment that traditionally were beyond reach” [2]. While systems contained physical and computing (cyber) parts have existed for a considerable length of time, commonly the plan and investigation of the physical components have not considered computational and correspondence components and the other way around, but to guarantee the basic necessities forced by one can be met by the other (e.g., a physical vehicle must convey, control, and disperse warm from processing components) [3]. Here, "physical" infers components of the system involving physical space, while "cyber" alludes to the elusive "thinking" (computing) and "communicating" parts of the system. This makes CPSs undifferentiated from the mind–body worldview in organic creatures [3].
The development of cyber-physical systems requests the nearby joining and watchful coordination of various system parts including the locally available computing system, communications joins and ecological collaboration systems, for example, different observing and statistician devices [4]. Specifically, for a typical CubeSat, these components include a camera, other sensors and attitude control (and possibly propulsion) actuators. Notwithstanding established difficulties (e.g., security, dependability, reliability, robustness, effectiveness, and so forth.) applicable to the plan of requirements of real-time embedded systems, cyber-physical systems represent extra and more essential difficulties [4]. Difficulties confronting the engineering of cyber-physical systems incorporate requirement engineering, plan, and check and approval of both the cyber and physical elements. The specification and verification of CPS, thus, requires use of various and additionally half-breed modelling documentations to indicate and confirm both discrete and consistent progression parts of these system in the firmly coupled condition in which the components can be profoundly simultaneous as well as circulated [4]. In addition to these challenges, specification and verification of non-functional requirements (such as, security, usability, safety, deploy ability, configurability, and energy efficiency) are some of the other challenges.

The OpenOrbiter CubeSat Development Initiative (OOSDI) is attempting to assemble a little shuttle system utilizing open source programming and open hardware standards. Non-functional requirement is some of the important design thought for the development of the CubeSat. CubeSats are little spacecraft that give disentangled dispatch vehicle coordination abilities due to their institutionalized frame factor [5]. CubeSats normally extend in measure from the 1U frame factor (with measurements of around 10 cm x 10 cm x 10 cm and a mass of 1.33 kg) to bigger sizes, for example, the 2U (20 cm x 10 cm x 10 cm) and 6U (30 cm x 20 cm x 10 cm) variations. Bigger sizes have additionally been proposed [4]. CubeSat framework necessities portray what (benefits) the system should give, and how well these administrations must be conveyed keeping in mind the end goal to meet specialized, money related, instructive and different objectives [5]. The system necessities, in addition to other things, may incorporate mission goals, interface, functional and non-functional, and physical prerequisites.

The key contribution of this paper is to present the design of the requirement engineering tool. The tool discussed here can be utilized to accelerate the domain understanding and requirement elicitation and specification process for system wide qualities, for example, accessibility, execution, and security. To this end, it utilizes quality attribute scenarios. To help the spacecraft designers, a model programming application, using the idea of quality attribute scenarios, initially proposed via Carnegie Mellon's Software Engineering Institute (SEI), was planned and actualized. The quality attribute scenarios are what might as well be called UML scenarios and utilize cases. They are assembled particularly to archive non-functional requirement utilizing the quality scenario template.

II. Defining some terms
A. Requirement engineering
The accomplishment of a software system relies upon how well it fits the requirements of its users and its environment. A crucial component of system engineering, requirement engineering (also known as requirements analysis) is referred to as the cyclic process that involves definition, documentation and maintenance of the requirements for the system and the also involves the context in which the system is to be used [6]. The requirement engineering describes the process of how the requirements should be carried out and not how they are implemented [7]. To assure that the requirements use in the requirement engineering process are complete, consistent and are relevant, there are many techniques that are available. To avoid the cost of rework during the development of the system, requirement engineering helps us to understand what to build before one can start the system development process [6]. The above statement is in light of two significant suspicions [8]:
During the development of a system, if the mistakes are discovered in the later phase of the development, it becomes expensive to rectify the mistakes as the process carries on.
It is easier to determine a stable set of requirements before starting the design and the implementation of the system.
The process of requirement engineering revolves around five main activities [9]: Domain understanding and requirement elicitation, Evaluation and negotiation, Specification and documentation, Validation and verification, and Management. Domain understanding means getting a decent comprehension of the space in which the issue is established, and what the underlying foundations of the issue are. Requirement elicitation is the activity of finding competitor prerequisites and presumptions that will shape the framework to-be, founded on the shortcomings of the present framework as they rise up out of area understanding. Requirement evaluation and negotiation deals with making educated choices about issues raised during the elicitation procedure. Requirement specifications deals with the thorough displaying of prerequisites, to give formal definitions to different parts of the framework. Finally, verification and validation is concerned about checking the prerequisites record for consistency, culmination and precision.
B. Types of requirements
a. Functional requirements: A functional requirement of a system is defined as a function of a system or its components that specifies what the system should do. Functional requirement can be redefined as the behavior of the functions in the system the defines the working of the system when the conditions are met [10]. Some of the examples of the functional requirements are Business rules, authentication and authorization levels, External interfaces, Administrative functions, etc. These requirements depend on the type of software, the users expected to use the software and the type of system where the software is set to be deployed [11]. The functional system requirements of a software should be able to describe the system services in details.
b. Non-functional requirements: Non-functional requirement of a system can be defined as the requirement that specifies not what but how the system performs certain functionality under certain conditions [12]. A typical example of these requirement can be, “Modified data in the database should be accessed by all the users accessing the system within 7 seconds.” Non -functional requirements are referred to as the words ending with the string “-ility” or “-ity” or “-ness”	 [13]. Some of the examples of these are usability, understandability, modifiability, portability, adaptability, traceability, scalability, security, clarity, integrity, ubiquity, completeness, correctness, modularity, robustness, user-friendliness, and so on. There are also some of the non-functional requirements that do not end with either of the strings “-ility” or “-ity” or “-ness”, such as performance, coherence, efficiency, low coupling, accuracy, and so on [14]. In spite of the fact that this term has been being used for over two decades, there is still no accord about the idea of non-functional requirements and how to archive them in requirement specifications [15].
c. Constraints: Although functional and quality prerequisites indicate the objective, constraints restrict the (structural) arrangement space. Stakeholders ought to in this manner not just determine necessities, be that as it may, likewise constraints [16] [17]. Conceivable constraint classifications are given below:
Technical constraints, such as platform, reuse of existing systems and components, use of standards;
Financial constraints, such as budgets;
Organizational constraints, such as processes, availability of customer; 
Time constraints, such as deadlines.




Figure 1: General taxonomy for requirements [15].

The arrangement of all requirements of a system is divided into functional requirements, performance requirements, specific quality requirements, and constraints. The figure 1, that is shown above gives the arrangement of these requirements and also shows us the division of the requirements.

C. Different Quality Attributes
Computer systems are utilized as a part of numerous critical applications where a failure can have genuine consequences. Critical applications have the following characteristics [18]:
The applications have long life cycles (decades as opposed to years) and require transformative redesigns.
The applications require ceaseless or almost relentless operation.
The applications require association with equipment gadgets. 
The applications relegate central significance to quality attributes, for example, timeliness, reliability, safety, interoperability, and so on.

 Creating deliberate approaches to relate the software quality attributes of a system to the system's architecture gives a sound premise to settling on target choices about plan tradeoffs and empowers designers to make sensibly exact expectations about a system's attributes that are free from predisposition and shrouded presumptions [18]. Quality attributes give a strategy to examining a system’s architecture against various critical quality attributes, for example, availability, performance, testability, usability, security, scalability, and modifiability, that are gotten from mission or business objectives [19]. Quality attributes drives the design of a systems architecture. Below are some of the implications for a set of quality attributes in the context of Service-oriented Architectures (SOAs) [20] [21].
Availability is concerned about system failure and terms of system failures. System failure refers to the point when the system does not give the support of which it was planned.
Modifiability refers to the cost of making the changes in the system, in terms of both time as well as money. 
Performance is about opportuneness. Whenever an event occurs, the system should respond in a timely fashion as it was supposed to respond.  
Security is the capacity of the system to anticipate or oppose unapproved access while giving access to honest to goodness clients.
Testability alludes to the simplicity with which the product can be made to show its flaws or scarcity in that department. To be testable the system must control inputs and have the capacity to watch yields.
Usability is the means by which simple it is for the client to achieve errands and what bolster the system accommodates the client to fulfill this. The dimensions for usability are [21]:
Learning system features  
Using the system efficiently  
Minimizing the impact of errors  
Adapting the system to the user’s needs  
Increasing confidence and satisfaction 
Scalability is the capacity of a SOA to work well when the system is changed in measure or in volume keeping in mind the end goal to address clients' issues.

III. Background and Related Works
Several solutions exist in the field of requirements engineering to handle functional requirement issues. Visure Requirements S.L. launched the Visure quality analyser, a tool that is self-described to “[aid] quality assessment and improvement, allowing you to define, measure, improve, and manage the quality of individual requirements, as well as complete requirement specifications” [22]. Visure utilizes a user-customized “process-meta model” in order to compose a diagram relating the process required in order to successfully generate project requirements. This relates requirements, tests, and other components of the design process to each other. The diagram is accessible by the entire team, and a discussion board is available for review.
 
Another such company is inteGREAT, whose model strives to “provide all stakeholders with a common view of requirements, leading to more accurate, consistent, and unified completion of projects over time.” [23] inteGREAT’s solution provides definability of requirements through “various requirements dimensions” as well as traceability of requirement attribute history, modelling of use cases, and reusability of previous inputs. inteGREAT works mostly through Microsoft Office products, allowing users to generate requirements and transfer them to the inteGREAT platform. Many such companies exist, with various tools that centre around vastly different preferences and product design details. Some such companies are Bright Green Projects, Leap SE, PACE, and more [24].  

Requirements engineering generally lends itself not only to the production of a working model, but also a structurally and stylistically sound system architecture. Quality attributes discussed in planning stages will, if successfully met, bolster software development by providing requirements designed to improve code readability, reliability, and more. Non-functional requirements include modularity (the appropriate sectioning out of various code files to ease further changes), security (the self-protective measures a system might have), fault-tolerance, and more. These parameters do not necessarily provide functionality to the system, but thoroughness in their development can dictate the way the system might be modified, or even how it might react in the event of a failure or attack.
 
The importance of non-functional requirements and the criticality of the strength of their solutions multiplies when considering various systems-- particularly mission critical systems and safety critical systems. Failure to successfully implement software that is both highly available and fault tolerant cannot be allowed in these scenarios; these mistakes result in the loss of a mission or or even the loss of life. Failure to implement security measures in software governing flying vessels can leave it open to attack or outside manipulation. A lack of accuracy in code can in this way affect the precision of software designed to navigate aircraft or spacecraft, causing the flight trajectory of the vessel to be changed unexpectedly, as with the Ariane 5 launcher in 1996 [25].

Gregoriades and Sutclie [26] depicted a technique and a tool called SRA with which to approve non-functional requirement in complex sociotechnical system. This device can improve system dependability and operational execution prerequisites utilizing scenario-based testing. The author in [27] displayed the inspirations for and issues with extensive scale situations, and a technique called LSS, which utilizes robotized and semi-robotized strategies for depiction, support and correspondence, with the utilization of expansive scale situations in requirement engineering. Two application areas are utilized to represent the approach: live military preparing instrumentation and electronic mail servers.
 
For this reason, ambiguity can have no place in the discussion of system non-functional requirements. All parties involved in a team effort to build a project must be fully aware of the desired functionalities and qualities of that product; they must be able to communicate the specific degrees to which the product will meet those requirements, the situations in which those requirements might fail, and the protocols for those situations.

IV. Development of BalloonSat
The University of North Dakota (UND) CubeSat program is focused on developing a satellite that can be used in a wide assortment of utilizations to serve educational, scientific, government/military and business targets. The main objective of the development is to give access to space for little payloads, which can be planned and executed by researchers, designs and even understudies majoring in science, technology, engineering, and math (STEM) and different orders to play out a huge number of planned missions [4]. In spite of their little size, the product components of small spacecraft can be extremely intricate because of their circulated nature, simultaneousness and synchronization necessities, and system non-determinism. To improve constancy and augment the likelihood of mission achievement and venture return, mission critical systems require the efficient utilization of current engineering approaches keeping in mind the end goal to indicate and examine the capacity and nature of these system in a cost-effective manner. The plan and execution of CubeSats presents extra complexities originating from the close incorporation and coordination of computational and communication subsystems and the constrained assets (e.g. power) accessible for their utilization.

The University of North Dakota (UND) is currently improving its BalloonSat (i.e. a 3D printed CubeSat like structure), which has a cut-down mechanism for terminating its flight. The main aim of the development is to reduce the cost of developing a small spacecraft for educational use. The project is using the open source software and hardware concept that allows the developers to build the satellite at minimal cost. The BalloonSat measures 10cm * 10cm *10cm, with weight about 1lbs and uses a power source as battery of 12 volt. The major components used in development of these satellite are a Raspberry Pi v3, a Raspberry Pi camera board v1.3, an Arduino Uno, 6AA lithium battery pack to provide a power source of 12v, a single-pole, single-throw (SPST) switch, a single-pole, double-throw switch (SPDT) switch, two analog SunFounder temperature sensors, a 16 feet * 16 feet tetrahedral envelope for the balloon. The hardware components for the balloon are developed using a 3D printer. Also, it uses a SD card where it stores the data captured during its flight. The satellite captures images looking straight into the ground with the help of the camera attached in the Raspberry Pi camera board. The project is a student-run effort.

V. Quality Tool and its Capabilities

The implementation of requirement engineering is complex because to create a single requirement, multiple party should be involved (user, developer and author). The user understands the problem to be solved but don't have idea about how to develop a system. The developer understands techniques and tools to develop a system but not the problem. To fulfill that gap between user and developer, the author should create a statement which can communicate clearly. Requirement communicability, both of functional and nonfunctional requirement plays a key role for successful development of a system using model-based engineering approaches. 

To facilitate the effective communications among the different stakeholders, we need a tool which can keep track of all non-functional and functional requirements with their relation to each other. Requirement are changing, continuously affecting all development process and centralized application to maintain those changes will help to reduce requirement ambiguity. Toward model-based requirement engineering tool support [5] paper describes about prototype design and which utilizes the concept of quality attribute scenarios. The tool discussed in the paper is to document the non-functional requirements and uses a quality scenario template. The limitation of that tool [5] were: limited categories, less flexible and less user friendly. The major thing that we are introducing on our tool is a feature to add functional requirements and create a relationship to other functional/non-functional requirements.

About software requirement tool:
The software requirement tool allows to create non-functional requirements, functional requirements and system constraint. It utilizes quality attribute scenarios(templates) to create non-functional requirements. For the functional requirements, it utilizing the template which was originally proposed by Carnegie Mellon Software Engineering Institute (SEI). User can link non-functional requirement with functional requirement and also functional to functional requirement, which creates a tree structure of requirements with hierarchy. System constraint consists of software, hardware and network requirement for that project. The tool provides feature to list the project, search project and print the whole project. 
User can create project using simple window as shown in figure 2. While creating the project, it provides an option to enter start date, end date and details of that project.



Figure 2: Template for project creation.

After creating the project, we can view the project as shown in figure 3. In the left navigation of page, user can add non-functional requirements, functional requirements and system requirements for this project.



Figure 3: Create project success view.

It utilizes quality attribute scenarios(templates) to create non-functional requirements. Once a project has been created, user can add specific quality attributes using the template as shown in figure 4. In the quality attribute dropdown, user can select one among availability, security, performance, modifiability, testability and usability. These are default quality attribute, user also can add more quality attribute as per need. In the source section, user can select ‘Internal to system’ or ‘external to the system’ option. Stimula, Environment, Artifacts, Response and Response measure are appeared based on selected quality attribute type as defined on quality attribute scenarios [21]. The right section of the screen will have a list of non-functional requirements as shown in figure 4.


Figure 4: Template for non-functional requirement.

There are multiple availability scenarios in figure 5, AVI-1 and AVI-2. And also, it has one performance and two security scenarios. The naming convention of quality attribute is unique for every project so that user can easily distinguish those attributes (i.e. the second performance attribute will have code “PER-2”). 	



Figure 5: Complete view of non-functional requirement.

Quality attribute can be edit or delete at any time. To edit non-functional requirement, user should click that specific quality attribute and can make changes as per need. To delete that requirement, user is prompted to confirm removal. It can’t be remove if it is related to other functional/non-functional requirements because it breaks the integrity of data. To remove that requirement, user should remove its relation to another requirement. 

For the functional requirements, it will provide the template which was originally proposed by Carnegie Mellon Software Engineering Institute (SEI). User should provide name of functional requirement, description of it, any references that are related to this specific requirement, prerequisite if any. It provides feature to link functional requirement to non-functional requirement as shown in figure 6, where user can choose existing non-functional requirement of that project, for now it is only one-to-one relation. In this case, one functional requirement can be related to another functional requirement and vice-versa. Let’s took an example of balloon sat:

Functional requirement (FR-1):  Balloon sat should be able to take pictures of the ground below at ~1.5 seconds and save on SD card so that they are saved even if power is lost.

Related non-functional requirement (AVI-1): 
Source: External to system: Ground station
Stimulus: Transmission of data interrupted
Environment: Normal operation
Response: Recover from failed transmission
Response measure: Time to recover from fail. 
	
Related functional requirement (FR-2): Balloon sat should be able to save image on JPG format.

In this scenario, functional requirement FR-1 is related to another functional requirement FR-2 and it is also related to one of the non-functional requirement AVI-1. FR-1 related with FR-2 and AVI-1 and it is common in any project. To make it easier, our tool provides feature to maintain relation to functional and non-functional requirement. figure 6 shows the snapshot functional requirement.



Figure 6: Template and layout for functional requirement.

The figure 7 below, shows how user can link one functional requirement to another functional requirement. Similar to the non-functional requirement, list of existing functional requirement of that project will be seen. User can edit or remove these requirement by selecting one.  



Figure 7: Maintaining relationship with other requirements.

In any project, along with functional and non-functional requirements, system constraints are also important aspect. In this tool, we have provided a template to add these constraints as well figure 8. This figure describes the snapshot of system constraints for Balloon Sat project.



Figure 8: Template for system constraints.

This tool allows to browse project as shown in figure 9 and figure 10. In this page, user can find details about project and it’s functional, non-functional & system constraints. As seen in figure, non-functional requirements are listed with its related functional requirement. In figure 9, availability attribute related to FR-1 (functional requirement-1) and FR-3(functional requirement-3) but in case of performance, it has only one relation with FR-2(functional requirement-2).



Figure 9: View project details (part-I).

Figure 10 shows the relation of individual functional requirement with non-functional and another functional requirement. Feature to take picture and save to SD card(FR-1) is related to availability, another functional requirement “Feature to download all image” is related to performance and FR-1. Hence, user can find all relation of functional and nonfunctional requirement from single page. The related system constraint is also available on project detail page.



Figure 10: View project page(part-II).

To get more information about specific non-functional requirement, user can simply click on quality attribute. In this BalloonSat project, when user clicks on ‘availability’ scenario, the screen is shown in figure 11, where related functional requirement are listed.

Figure 11: Details of quality attribute with related functional requirements.

User can remove entire project by clicking “delete” button on view page, where user is prompted to confirm delete as shown in figure 12.

Figure 12: Deleting the project.

Dashboard of tool consists of list of projects with view/edit feature as shown in figure 13 below. User also can create project directly from here by clicking “create project” button.


Figure 13: Dashboard for software requirement tool.

As described above, this tool helps different stakeholders to collaborate on every step of project. Maintaining relationship between quality attributes and function requirement is tedious job for author. In this software tool, user can establish the link with functional to function and functional to non-functional requirements, which gives clear picture of requirements. It is helpful to keep track of all type of requirement.
VI. Conclusion and Future Work
The development of CubeSat is still going on in the University of North Dakota (UND). They are currently working on improving the prototype of the current built model and are focused on how to provide the people with cost-effective satellites for their educational use. Quality attributes is an important part of system requirements, as it can be used for testing the appropriateness of the design of the system related to the requirement. We believe that the work presented in this paper is relevant for researchers working in the requirement engineering tool, as they will have the insight into the requirement engineering tool and also, it will help them be aware of the features provided by the current works on the requirement tools that are being developed. 

Software requirements are changing, continuously affecting all development process and centralized application to maintain those changes will help to reduce requirement ambiguity. To create and validate requirement of any project, effective communications among the different stakeholders is necessary. In this paper, we presented model-based requirement engineering tool which gives flexibility to link functional requirements and non-functional requirements. It is new approach for requirement engineering and it provides feature to maintain one-to-one relationship between requirements. In future, if we can maintain different stages of project, it will be helpful for different stakeholders to collaborate on requirement. We can apply artificial intelligence to generate automatic suggestion on requirement change, so that it can suggest effect of change with failure detection mechanism.

References

[1] National Science Foundation (NSF), "Cyber-Physical Systems," NSF, [Online]. Available: http://www.nsf.gov/pubs/2012/nsf12520/nsf12520.htm. [Accessed July 2017]. 
[2] Tabuada, Paulo. "Cyber-physical systems: Position paper." In NSF Workshop on Cyber-Physical Systems. 2006.
[3] Bradley, Justin M., and Ella M. Atkins. "Coupled Cyber–Physical System Modeling and Coregulation of a CubeSat." IEEE Transactions on Robotics31, no. 2 (2015): 443-456.
[4] Reza, Hassan, Christoffer Korvald, Jeremy Straub, Justin Hubber, Nicholas Alexander, and Abhinav Chawla. "Toward requirements engineering of cyber-physical systems: Modeling CubeSat." In Aerospace Conference, 2016 IEEE, pp. 1-13. IEEE, 2016.
[5] Reza, Hassan, Rashmi Sehgal, Jeremy Straub, and Nicholas Alexander. "Toward model-based requirement engineering tool support." In Aerospace Conference, 2017 IEEE, pp. 1-10. IEEE, 2017. 
[6] Paetsch, Frauke, Armin Eberlein, and Frank Maurer. "Requirements engineering and agile software development." In Enabling Technologies: Infrastructure for Collaborative Enterprises, 2003. WET ICE 2003. Proceedings. Twelfth IEEE International Workshops on, pp. 308-313. IEEE, 2003.
[7] Davis, Alan M. Software requirements: objects, functions, and states. Prentice-Hall, Inc., 1993.
[8] BeckExtreme, Kent. "Programming explained." (1999).
[9] Ward, John, and Elizabeth Daniel. Benefits management: Delivering value from IS & IT investments. Chichester: John Wiley & Sons, 2006.
[10] Kotonya, Gerald, and Ian Sommerville. Requirements engineering: processes and techniques. Wiley Publishing, 1998.
[11] Van Lamsweerde, Axel. Requirements engineering: From system goals to UML models to software. Vol. 10. Chichester, UK: John Wiley & Sons, 2009.
[12] Chung, Lawrence, Brian A. Nixon, Eric Yu, and John Mylopoulos. Non-functional requirements in software engineering. Vol. 5. Springer Science & Business Media, 2012.
[13] Chung, Lawrence, and Julio Cesar Sampaio do Prado Leite. "On non-functional requirements in software engineering." In Conceptual modeling: Foundations and applications, pp. 363-379. Springer Berlin Heidelberg, 2009.
[14] Chung, Lawrence, Brian A. Nixon, Eric Yu, and John Mylopoulos. Non-functional requirements in software engineering. Vol. 5. Springer Science & Business Media, 2012.
[15] Glinz, Martin. "On non-functional requirements." In Requirements Engineering Conference, 2007. RE'07. 15th IEEE International, pp. 21-26. IEEE, 2007.
[16] Tang, Antony, and Hans Van Vliet. "Modeling constraints improves software architecture design reasoning." In Software Architecture, 2009 & European Conference on Software Architecture. WICSA/ECSA 2009. Joint Working IEEE/IFIP Conference on, pp. 253-256. IEEE, 2009.
[17] Koes, Mary, Illah Nourbakhsh, and Katia Sycara. "Constraint optimization coordination architecture for search and rescue robotics." In Robotics and Automation, 2006. ICRA 2006. Proceedings 2006 IEEE International Conference on, pp. 3977-3982. IEEE, 2006.
[18] Barbacci, Mario, Mark H. Klein, Thomas A. Longstaff, and Charles B. Weinstock. Quality Attributes. No. CMU/SEI-95-TR-021. CARNEGIE-MELLON UNIV PITTSBURGH PA SOFTWARE ENGINEERING INST, 1995.
[19] Barbacci, Mario R., Robert J. Ellison, Anthony Lattanze, Judith Stafford, Charles B. Weinstock, and William Wood. "Quality attribute workshops." (2002).
[20] O'Brien, Liam, Paulo Merson, and Len Bass. "Quality attributes for service-oriented architectures." In Proceedings of the international Workshop on Systems Development in SOA Environments, p. 3. IEEE Computer Society, 2007.
[21] Len, Bass, Clements Paul, and Kazman Rick. "Software architecture in practice." Boston, Massachusetts Addison (2003).
[22] “Requirements Management Software,” Your Requirements Engineering Tool. [Online]. Available: http://www.visuresolutions.com/requirements-engineering. [Accessed: Jul-2017].
[23] “Requirements Definition and Management,” Modern Requirements. [Online]. Available: http://www.modernrequirements.com/integreat/. [Accessed: Jul-2017].
[24] De Gea, Juan M. Carrillo, Joaquín Nicolás, José L. Fernández Alemán, Ambrosio Toval, Christof Ebert, and Aurora Vizcaíno. "Requirements engineering tools: Capabilities, survey and assessment." Information and Software Technology 54, no. 10 (2012): 1142-1157.
[25] Romani, Marcos Alécio dos Santos, Carlos Henrique Netto Lahoz, and Edgar Toshiro Yano. "Identifying dependability requirements for space software systems." Journal of Aerospace Technology and Management 2, no. 3 (2010): 287-300.
[26] Gregoriades, Andreas, and Alistair Sutcliffe. "Scenario-based assessment of nonfunctional requirements." IEEE Transactions on Software Engineering 31, no. 5 (2005): 392-409.
[27] Hall, Robert J. "A method and tools for large scale scenarios." Automated Software Engineering 15, no. 2 (2008): 113-148.