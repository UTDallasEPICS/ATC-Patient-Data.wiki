# Relations in Prisma Schema

## User
- A user can either be an employee(Tech/BCBA), a client(child or the parent), and has multiple properties which are stored in fields.
- One-to-one relationship with EmployeeProfile(User can be an employee)
- One-to-one relationship with StudentProfile(User can be a student)
- One-to-many relationship with StudentProfile (Parents can have dependents and must be able to access their child's records)
- One-to-many relationship with Session (One user can have multiple sessions)
- One-to-one relationship with Image (User has one Image)
```mermaid
classDiagram
    class User {
        +Integer id
        +String first_name 
        +String last_name
        +String? email
        +String? phone_number
        +DateTime birthday
        +EmployeeProfile? EmployeeProfile
        +StudentProfile?  StudentProfile
        +StudentProfile[] Dependents
        +Image? image
    }
```
<br/><br/>


## EmployeeProfile
- One-to-one relationship with User (An employee is also a user and shares the properties of a user)
- One-to-many relationship with StudentProfile (An employee can have many Students(clients))
- One-to-many relationship with Session (An employee can have multiple Sessions)

## StudentProfile
- Many-to-many relationship with User (StudentProfile can have multiple parents. This allows the parents to be associated with  students)
- One-to-many relationship with Session (A StudentProfile can have many Sessions)
- One-to-many relationship with Program (A StudentProfile can have many Programs)
- One-to-one relationship with EmployeeProfile (A student has one tech/BCBA)*

## Behavior
- Note: At a high level, behavior, program, and session are interlated models. Essentially, each session needs data from past sessions for us to be able to track the goals and progress of every client. Every new session needs access to past data which is provided by the data model and transferred to Sessions by the program model at the backend. Thus, the need for a Behavior model is necessary for every new session to have access to data from the past sessions.

## Session
- Many-to-one relationship with StudentProfile (Each session belongs to one student profile)
- Many-to-one relationship with EmployeeProfile (Each session belongs to one employee profile, linking sessions to the employee conducting the session.)
- One-to-one relationship with User.(Each session may have at most one user associated with it)*

## Program
- Many-to-one relationship with StudentProfile (Every program belongs to one student ).

## Image
- One-to-one relationship with User (A User has one Image)