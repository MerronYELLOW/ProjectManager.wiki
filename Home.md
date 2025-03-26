# Project specification
### Header with project number and title
Project manager II, topic number 5.
### Project authors
Maksym Krzemiński and Błażej Majewski
### Section 1. Domain of application, motivation and goals of the Web Site (1 page)
The platform is designed for project management and task assignment within an organization. It enables employees to create, and track projects and tasks, ensuring efficientworkflow and accountability. The platform use a role-based access control, team projects are combined with two tipes of users - users and super-users both groups have different levels of authority over project and tasks.

In many organizations, project coordination is inefficient due to a lack of communication and task tracking. Email chains and scattered documentation make it difficult to monitor progress, causing delays. The platform aims to streamline project execution by providing a structured, transparent, and user-friendly system that aligns with real-world team hierarchies.

Main goals of our project are:
- Project creation and management. By enabeling all employees to create projects and allowing supervisors to manage project detalis, deadlines, tasks and team members.
- Task assignment and tracking. Assigning each task to specific employee or group of employees with deadlines and clear responsibilities. Also we want to add a use full feature to task submission like feedback and approval mechanisms.
- Scheduling and organization. Anabeling adding timetable to every project and tasks also adding an importance label to each task.
-Access control. Reflecting a real-world company hierarchy, feature ensuring proper supervision and accountability by adding super-users to manage assignments.
### Section 2. Description of the user roles (business roles and technical roles) (1 page)
Business roles:
1. Employee (User)
- Can create projects and invite colleagues (but cannot directly add them unless they are a direct supervisor).
- Can be assigned to projects and tasks.
- Can submit tasks upon completion with a short description.
- Can view schedules, assigned projects, and relevant deadlines.
2. Project Creator
- Any employee who initiates a project.
- Can invite colleagues to collaborate on the project (direct supervisor approval needed for adding employees).
- Assigns a Project Lead for the project.
3. Project Lead
- Assigned by the project creator.
- Manages the entire project lifecycle.
- Creates tasks and assigns them to specific members of the project.
- Creates project details (name, status, people assigned, description, due date, importance).
- Approves or rejects submitted tasks, providing feedback if needed.
- Completes and closes the project when all tasks are done.
4. Direct Supervisor (Manager)
- Can assign projects to employees.
- Can directly add employees to projects within their team.
- Oversees team members' projects and task progress.
5. Super-User
- A privileged user with administrative rights.
- Can manage team assignments for other users in the company.
Technical Roles:
1. Platform Administrator
- Maintains user accounts, including access management.
- Ensures data security and role-based access control implementation.
2. System Developer
- Develops and maintains platform functionalities, including UI and backend services.
- Implements access control mechanisms for different user roles.
- Develops analytics features such as reporting tools.
- Ensures smooth integration of task management, scheduling, and collaboration tools.

### Section 3. Functionalities of the project (2-4 pages), e.g.
### web pages, sections, special elements of the UI
### data analysis functionalities (e.g., analytics dashboard, charts etc)
### Access control: which role has access to given subset of functionality

## Section 3. Functionalities of the project (2-4 pages), e.g.
### General definitions:
### Projects assignment 
every employee with access to the platform can create projects. The creator of the project can invite colleagues to collaborate on the project. Direct supervisor can assign projects to workers. Creator of the project is assigning the project lead. Project lead is assigning due date for whole project, due dates for tasks, overall schedule for the whole project. Project has a name, status, people assigned, description with a goal, due date and importance, these can be changed by the creator or the project lead. Project is closed by project lead.
### Users 
users are gathered into two categories users and super-users. Users are gathered into teams by their position in the company and are assigned the direct supervisor (manager) (this division is the reflection of how the teams are operating in everyday life). User can be a super-user. Super-user is authorized to maintenance the assignment to teams of other users in the company.
### Task 
task is a smaller part of the project assigned only to few members of the project (but can be all of them). Project lead can set specific member of the project as the recipient and supervisor of given task. Task has a name, status, people assigned, description with a goal, due date and importance, these can be changed by the project lead. User can submit the task with short description of completion. The receiver can accept the submission or reject it, in both cases the feedback message can be added.
### Schedule 
is the plan for completion of the whole project, it contains of tasks, which together are creating the project. Also overall comments or meetings can be added to schedule, such as “follow-up on x”.
##  User interface:
### Login page – work email + password
### Home page –active projects, completed projects, create new project, calendar, pending
 
### User page – settings of the user, name, team display
### Project – tabs with tasks, employees assigned, schedule, overview of the project
### Task – time left, members assigned, overview of the tasks, steps to completion, submission option with possibility of attaching the file or just simple message (if the file cannot be attached)
### Schedule – calendar overview of tasks and option to add events
### Pending– tasks waiting for approval, place when recipient is discussing with the performer if the task was handled successfully
## Access control:
### Every user can create a project, but not every user can add employees to project, if the user is not a direct supervisor, then can only send the invitation to project, direct supervisor can add employees to projects. 
### Only project lead can create tasks, which later can be assigned to specific person accountable for it, this person can manage what other users should do, for example add small steps to the tasks, but cannot change anything about the task itself, this person can also submit the task when it is ready. 
### Only project lead can complete/close the project. 
