# Study Planner

**Idea:** In this part we are giving users (students) the ability to make timetable in to plan what they will do in their day, week and month.

---

### Endpoints

Endpoints explanation is provided in here with examples: https://bump.sh/abdo865/doc/mujedd-backend/operation/operation-studyplannercontroller_gettasks

it contains all the needed information to work with the all the endpoints properly.

Also, to use this feature you must be logged in.

---

### Used Packages
- Swagger: for documentation

All other packages are common in the whole project.

---
### Challenges
- **Making good use of start and due date of each task:** Handled by making start and end date of each task to be standalone which means there can't be a task inside the interval of other task.
  
  - Start date can be at some other task due date which makes some tasks starts immediately after others.

- **Making the access of this feature only available to logged in users:** handled by the user object with the request.

- **Returning the tasks that are only related to some user:** handled in the database by separating each user task by his id.
---
### How to use it
run the script: `npm run start:dev` and send request to `http://{baseUrl}/api/study-planner/`
