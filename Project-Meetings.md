# Demo March 27th, 2023

## Live Notes

- make sure to follow specs

### General

- no titles 
- missing values for a bunch of fields in the inbox
- ** source and origin very crucial -- needs to be added; really important!!!**
- ** need to add all fields for create post (ie. inbox)**
- ** need requests to be remote; crucial for the presentations **
- ** need image posts from other nodes**
- ** !!! image posts**
- ** !!! followers **
- ** !!! likes, comments, posts, follows (accepting and following requests)**

- love that connected to ourselves through heroku
- lot of works the coming week
- change dns to 8888 if blocked by firewall

- keep everything going first before dms 

### UI (frontend)
- toggle for markdown
- use a plugin for react for markdown
- inside stream.jsx define another property like the one in props 
call it filterfunction pass a javascript filter function  as a propoerty 
- alternatively make parent component to call the axios call 

### Backend
- backend is good

### QnA
- 

### Presentations
- presentation 5 mins (video backup) 
- wants to see the real stuff (sending posts, interaction with people, have demo content ready)
- nodes are already created
- start thinking about how to configure in the podium

---
# Demo March 6th, 2023. 

## Live Notes

### General 
- make sure to follow proper branching procedures (feature branch names -> <- dev -> main) 
- consider sub views? if worried about merge conflicts. 
- admin approval -> django admin activate user can make users deactivated by default
- work on promises and make promise wrappers 
- can do multiple promises at once (e.g. GET author data and GET posts)
- wrapper for the APIs
- create dummy authors in the memory and say that its your authors too.

in the useeffect make axios call wrap

### UI 
- look for color schemes in coolors.co
- make logic that inner post do not render (we do proper embedding of posts).
- wrap axios requests

### contributions
- finish stuff early, not at the end

### backend
- API documentation swagger good work! (TA) 
- follow schema in the requirements.org for the APIs.
- make sure data names is consistent throughout the APIs 
- Test coverage in backend good job! (TA)
- Think of some edge cases for tests

create an api.js <-- wrapper 




# Meeting Minutes - February 20, 2023
 Attendance
- [x] Revanth
- [x] Grace
- [x] Nevil
- [x] Sihan
- [x] James

## Live Notes

- ask clarification with what the inbox is 
- ask TA how data is stored in the data schema for the inbox

backend
- [ ] models
- [ ] serializers 
- [ ] APIs

frontend
- [ ] login page
- [ ] home page with feed 
- [ ] creating post element (card)
- [ ] profile 

# Meeting Minutes - February 9, 2023

 Attendance
- [x] Revanth
- [x] Grace
- [x] Nevil
- [x] Sihan
- [x] James

## TODOS

### Today
- [x] Revanth/Nevil explain UML diagram 
- [x] Push project starter code
   - [x] django project
   - [x] react frontend 
- [x] Delegate role (backend/frontend) for each member
   - Nevil - backend
   - Revanth - backend
   - Grace - frontend
   - Sihan - frontend
   - James - frontend

### Backend (Nevil, Revanth) - February 20, 2023
   - [ ] create models from UML (Django)
   - [ ] initialize database (SQLite3)

### Frontend (Sihan, Grace, James) - February 20, 2023
   - [ ] start figma design
     - [ ] low prototype 
     - [ ] moodboard? 
   - [ ] learn react 

## Live notes
- Before working on the user story points, we would need to finish setting up all the necessary functions.
   - Starting up the django starter code
   - Create necessary models 
   - Web server 
   - UI 
   - APIs (views.py)
   - Deploy the web app

# Meeting Minutes - February 3, 2023

   Attendance
- [x] Revanth
- [x] Grace
- [x] Nevil
- [x] Sihan
- [x] James

## TODOS
- [x] Read project documentation
- [x] Add user stories to GitHub
- [x] [Created Figma Team](https://www.figma.com/files/team/1203486290929845243)

To Do for Week of Feb 10
- [ ] Fix on framework: Django or Flask 
- [ ] Fix database to use: PostgreSQL or SQLite3 
- [ ] UML diagram - 
- [ ] Push project starter code
- [ ] Start on Figma design

To Do for Week of Feb 10
- [x] Fix on framework: Django or Flask - Django
- [x] Fix database to use: PostgreSQL or SQLite3 - SQLite3
- [x] UML diagram - 
- [ ] Push project starter code
- [ ] Start on Figma design

To ask TA
- PostgreSQL or SQLite3 which one would you recommend
- Django or Flask which one would you recommend

 