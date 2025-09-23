## Functional Requirements
- Freelancer should be able to create a portfolio and apply for jobs
- Employers should be able to post jobs, review freelancers applications
- Freelancers and Employees should be able to contact using realtime chat
- All Accepted job offers should be documented using contracts


## Additional Functional Requirements
- Employers should be able to search for freelancers and filter them by experience.
- Freelancers should be able to search for jobs and filter them by required skills.
- Employers and freelancers should be able to review each other after the job is done 


## Non-functional requirements
- Low Latency: Search results should appear in less than 4 seconds
- security: user passwords should be encrypted
- Availability: system should be available 99.999 of the time.


## Data Model 
For more details look at system.excalidraw
![](db.png)


## API 
API 

AUTHENTICATION 

POST   API/AUTH/LOGIN 
POST   API/AUTH/REGISTER 
POST   API/AUTH/REFRESH 


POST /api/auth/register

Body:
{
"username":"maybe",
"email":"maybe@gmail.clm",
"password":"12345",

}

Response :201 Created 

POST /api/auth/login

Body:
{
"email":"maybe@gmail.clm",
"password":"12345",

}

Response 
{
"token":"JWT_TOKEN",
"userId":"123"
}



PORTOFOLIO OF FREEANCER 


PUT API /users/CREATE 
PUT API/users/UPLOAD_IMAGES   //FOR UPLOADING PROJECTS 
GET API /users/UPDATE/FREELANCER_ID 

Get/api/users/{userId}
Response:
{
"id" :"123",
"username:"maybe",
"email":"maybe@gmail.com",
"phone":043435
"skills":"string",
"hourly rates":"string",

}
 ///user profile 

Get /api/users/{userId}
 Response 201:
{
"id" :"123",
"username:"maybe",
"email":"maybe@gmail.com",
"phone":043435
"skills":"string",
"hourly rates":"string",
"lists":[...],
"reviews":[...], 
}


///update profile 

PUT /api/users/{userId}

Body:
{
"username":"maybe",
"dkilld<': "dtring:,
"hourly rates":"string",
"lists":[...],
"reviews":[...], 
}

EMPLOYEE POSTS 

POST   API/POST 
PUT    API /UPDATE 
DELETE  API/POST/:ID 


RATIG AND REVIEW 

POST API /RATE 
PUT API /UPDATE /:ID 
DELETE API /RATE/:ID 

SEARCH& DISCOVERY 


FREELANCERS
GET  API /SEARCH /:KEYWORD_ID/:SKILLS_ID/:PAYRANGE_ID 
 

GET api/search?key=&KEYWORD_ID=&skills=&SKILLS_ID=1&payrange=PAYRANGE_ID

Response 201 :
{
"search":[
{
     "id":"123" ,
      "key":"string",
       "skills":"string",
        "payrange": "stirng",
}
   ],
"Pagination":{"string"}
}
EMPLOYEES
GET  API /SEARCH /:EXPERTISEIY_ID/:EXPERIENCE_ID/:REVIEWS_ID

GET api/search?EXPERTISEIY=&EXPERTISEIY_ID=&EXPERIENCE=&EXPERIENCE_ID=1&REVIEWS=REVIEWS_ID

Response 201 :
{
"search":[
{
     "id":"123" ,
      "EXPERTISEIY":"string",
       "EXPERIENCE":"string",
        "REVIEWS": "stirng",
}
   ],
"Pagination":{"string"}
}

NOTIFICATIONS 

GET API/EMAIL/NOTIFICATION/:FREELANCER_ID


CONSTRACTS & PAYMENTS 

POST API/PAYMENT/CREATE 
GET API/PAYMET:ID
NO DELETE OR UPDATE FOR LEGEL PURPOSES

api chat real time using websocket
REQUEST GET  API/CHAT/:ID 
POST API/CHAT /







## High-level Architecture 
For more details look at system.excalidraw
![](arch.png)




## Deep Dives
### When a specific job listing gets a hight number of applications?
- problem: one job might get high traffic of freelancers due to being easy or high paying. this will cause an issue when the employer views the requests. 
- solution: add an index on freelancer overall rating. so that sorting them will be less complex.

### How to handle searching in huge numbers of results with different parameters?
- using a cache for the search service makes the number of database queries less, espicially when some searches are frequent like searching for top freelancers in a specific domain.
![alt text](cache.png)
- also adding tags for skills and categories and making these keywords constant for optimized search.

### How to handle 3rd party payment service?
- problem: we don't have direct management over this service, we should use webhooks. 
for saving in db we could mark this job as paid then a failure happens within the 3rd party service.
- solution: use transactions so that updating the db and actually transfering the money becomes one atomic operation.

### Contracts storage
- Problem: how to prevent contract manipulation? normal signatures are easy to copy and therefore use illegally
- solution: use cryptographic signatures, for example RSA and use private key for signing and public key for verifying. 


