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

# Project Table
### Relationships 
* CreatedByUserId (FK) -> `ApplicationUser`
* 1 to many with `ProjectMaterial> project needs multiple type of materials
### Purpose
* Track lifecycle of a project
* Project managers can only edit their own projects, but can view all
* Budget must reflect the cost of assigned materials 

# Project Material Table
### What it is 
A join table connecting `Project` and `Stock`
* What material was used
* How much
* At what price 
### Relationships
* ProjectId (fk) -> `Project`
* StockId (fk) -> `Stock`
* 1 to many with `MaterialLocation`

### Purpose
* Record exactly how many units of what material were consumed per project
* Capture historical price per unit with `UnitCistSnapshot` for accurate budget tracking
* Supports budget calculations like `TotalCost = QuantityUsed * UnitCostSnapshot`
* Almost like a receipt 

# Material Location Table
### What it is
Tracks status updated for a material assigned to a project. Only inventory specialists can modify this
### Relationships
* ProjectMaterialId (fk) -> `ProjectMaterial`
* UpdatedByUserId (fk) -> `ApplicationUser` 









