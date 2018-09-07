## Product Functionality
The Software Project Cost Estimation tool is designed to replace the existing manual cost estimation for the software development. The proposed tool helps in calculating the cost of the project based on the functional point. It will automate the total cost of the project based on the inputs.
The proposed system will be web-based application, where user will interact with our proposed system with the help of a web browser. The following module will be available for user:
### a. Dashboard Module
In the dashboard, user will be able to view all the projects with details picture of functional requirement, non-functional requirements and estimated cost of project. User can navigate to different project through dashboard and this will be main way to interact with the application.
### b. Project Module
This module deals with the project related features. We can divide the project module
into the following functions:
* **Create Project**: User can easily create the project by clicking the create
project button and he will have allowed to add details of project. It is the
initial step towards the cost estimation.
* **Create Functional and non-functional requirements**: After creating the
project, user will be allowed to add what system supposed to do as a
functional requirement. We will allow the simple form to enter details of the
requirements. User can add non-functional requirements like Availability,
Reliability, Maintainability, Modifiability, Security etc. for the specific project
with details of it.
* **View project details**: This module will also provide the feature to view details
of project, where we will list out project description and requirements.
### c. Cost Estimation Module
In this module, we will provide Relative complexity adjustment factor (RCAF) form
to calculate functional point. In RCAF, there will be 14 aspects of processing
complexity. User can give the point on the basis of his/her project and can change and
view the impact on final point. We will use following formula(Equation-I) to
calculate the functional point.

**_Final functional point = UFP * CAF -------------------------- (I)_**

_where, UFP: Unadjusted function point_
_CAF: Complexity adjustment factor, which is calculated using 14 aspect_
_of processing complexity._

Using the provided RCAF form, user can easily provide the input to the system for
specific project, system use these values to calculate the final cost of that project.
System will have table of cost factors (14 factors), where user can give rating (very
low, low, nominal, high and very high) based on that project. Using these input,
system will calculate the effort.
