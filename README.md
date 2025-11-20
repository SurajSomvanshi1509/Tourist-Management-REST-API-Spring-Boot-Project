

BootRest-Proj-tourist
│
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── ss
│   │   │           ├── BootRestProjTouristMiniproject2Application.java
│   │   │           ├── ServletInitializer.java
│   │   │           │
│   │   │           ├── controller
│   │   │           │     └── TouristOperationsController.java
│   │   │           │
│   │   │           ├── entity
│   │   │           │     └── Tourist.java
│   │   │           │
│   │   │           ├── error
│   │   │           │     └── TouristNotFoundException.java
│   │   │           │
│   │   │           ├── repo
│   │   │           │     └── ITouristRepo.java
│   │   │           │
│   │   │           └── service
│   │   │                 ├── ITouristMgmtService.java
│   │   │                 └── TouristMgmtServiceImpl.java
│   │   │
│   │   ├── resources
│   │   │   ├── static
│   │   │   ├── t


➤ 1. Register New Tourist

POST /tourist/register

➤ 2. Get All Tourists

GET /tourist/findAll

➤ 3. Search Tourists by 3 Cities

GET /tourist/findAll/{city1}/{city2}/{city3}
Example:
/tourist/findAll/Pune/Mumbai/Delhi

➤ 4. Get Tourist by ID

GET /tourist/find/{id}

➤ 5. Update Tourist (Full Update)

PUT /tourist/modify

➤ 6. Search Tourist by Name

GET /tourist/findWithName/{name}

➤ 7. Update Tourist Budget (PATCH)

PATCH /tourist/update/{id}/{percentage}
Example:
/tourist/update/5/10 → Increases budget by +10%

➤ 8. Delete Tourist by ID

DELETE /tourist/delete/{id}

➤ 9. Delete Tourists by Budget Range

DELETE /tourist/delete/{start}/{end}
Example:
/tourist/delete/20000/50000