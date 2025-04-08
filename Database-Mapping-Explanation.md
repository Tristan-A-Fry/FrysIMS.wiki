# Application User Table 
### Relationships: 
* 1 to many with `Stock`
* 1 to many with `Project`
* 1 to many with `Material Location`

# Stock Table 
### Relationships
* CreatedByUserOd (FK) -> Application User
* 1 to many with `ProjectMateral` a stock item can be used in many projects
### Purpose 
* Track what materials exist and in what quantity
* Only Admins / DB managers can add / edit stock 
* Materials are consumed by project needs
* This is the warehouse