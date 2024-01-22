## Overview 

This project is conference planning and information hosting software. It will be used by the CS department to plan a mini-academic conference every semester and provide detailed information on meeting times, speaker details, and more.

This platform will need to: 
  * Allow students to submit proposals for a presentation 
  * Allow a review committee of students/faculty to review and approve these 
  * Allow a scheduling committee to assign these to available rooms/times during the conference. 
  * Provide a system for registering to attend the conference for K-State and high school communities 
  * Provide a way for these registered participants to build a personalized schedule of sessions they plan to attend. 
  * Provide a reporting mechanism for session attendance for CIS 015/018 participation requirements 
  

## Stakeholders 
  * General Attendees  
    * University Students
    * Professors
    * Alumni
    * High School Students
    * High School Staff
    * Presenter's Families
    * University Donors
  * Presenters
    * Professors
    * University Students
    * Hiring Companies
  * Hosts 
    * Professors
    * University Students
  * Building Staff
    * Janitors
    * Owners of the Building (Deans Office)
    * Campus Police
    * Parking Services
    * IT Staff 
  

## Tech Stack
For the tech stack, this group wanted to use tools they felt the average KSU CS student would be familiar with using on projects. However, some additional tools KSU CS students may not have worked with are included in this project. The group felt these tools would complement the education these students already hold and would not be too difficult to learn. The goal of this decision was to make this project easier for the group working on this project now and for future groups that might be assigned to work off of the project's repo.  

  * Backend
    * C# 6.0
    * ASP .NET Core  

C# was chosen because of the familiarity a KSU student would have with the language. ASP .NET Core was chosen as it is the standard to use it with C#.  
  * Frontend
    * React (Typescript)
    * NodeJS

React was chosen because it is well-documented and has many tutorials making it easier to pick up.

  * Database
    * PostgreSQL via Docker

PostgreSQL was chosen due to the software being open-source and free to use.

  * Authentication
    * CAS  

With the group designing this project with K-State in mind, a large amount of users will have a K-State account. This will make the sign-up process easier for the user. Since CAS is utilized by K-State, it will also be free for the group to use since other options cost money to use.

## Application Data Flow

The data flow in the Conference Planner application begins in the client. When the user takes an action that requires a request to made (loading a data table, submitting a form, etc.) the react component invokes the useEffect hook. Within the useEffect hook, the react app will reach out to the relevant service located in `Frontend/src/services`. 

These services contain functions for getting information about specific objects such as users, presentations, and locations. These functions utilize the Axios library to send a request to the proper location with the request body enclosed. When calling these service functions, along with the request body, a success and error function are passed. These functions follow a standard of having one parameter; response and error which are used when the request is successful or receives an error status respectively.

Requests from the service functions are sent to the asp.net backend. These are received using controller classes. These controller classes have their routes specified in parameters at the top of their class definitions. Within these class definitions are methods that have the same name as the HTTP method they accept. The routing for these controllers are enabled in the `Backend/src/Program.cs` file in the mapcontrollers call. 

Within these controller methods, data is parsed, manipulated and compared to prepare it for processing. While it is not necessary, this data is often sent to a service next. These services differ from the controllers, because their methods are not directly exposed to clients by the asp.net app and they contain a reference to the database connection. Services are used for both common methods needed to process the data as well as any database IO. 

Once any database/processing operations are finished in the service, the result of the operation is returned to the controller method. Finally, the data is sent back to the user, typically with a status code of 200 assuming a redirection or otherwise isn’t necessary. In the event of an error in either parsing, user input, permissions, etc a response with the proper HTTP error status will be returned.

When the response has been received by the client, if it was successful, it will be passed to the success function from the parameters of the original service function call. Otherwise, if it was not successful, the error function will be called with any potential data regarding the nature of the error.

## Context Diagram
This is a context diagram meant to give insight as to what will happen with the system at a top level of abstraction.  
[[https://github.com/SethBrittain/KSU-Conference-Planner/blob/dev-PhotoBranch/Wireframes/ContextDiagram.jpg|width=100 px]]

## Architecture Diagram
This is the architecture diagram for the project.  
![](https://github.com/SethBrittain/KSU-Conference-Planner/blob/dev-PhotoBranch/Wireframes/ArchitectureDiagram.svg)  

## Database Diagram
This is the database diagram for the project.  
The database follows the 3rd Normal Form to maintain data integrity and make queries easier. The database also utilizes bridge tables so that it avoids circular dependencies. The database was designed so that it only contains the data needed to have the application run and so that no information is stored that is not needed.
![](https://github.com/SethBrittain/KSU-Conference-Planner/blob/dev-PhotoBranch/Wireframes/ConferencePlannerDatabaseDiagram.svg)  

## UML 
This is the UML for the backend.
![](https://github.com/SethBrittain/KSU-Conference-Planner/blob/dev/Wireframes/ConferencePlanner.drawio.svg)