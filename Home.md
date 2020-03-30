**Title**
  Students Tutoring service Apllication facilitates students to register for the service, enroll for the class and schedule the classes.

* **URL**

  http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/

* **Method: printAllStudents**

    GET
    
*  **URL Params**

   <_None_> `
* **Data Params**

  <None_>
* **Success Response:**
    * **Code:** 200 <br />
    **Record Added succesfully** `{ # rows Added }`
 
 * **Error Response:**
	 <None>

* **Sample Call:**

  <curl http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/printAllStudents> 
  
* **Sample Output:**
<List of all Students:>
<1, Sam, Samuel, sam@sam.com, 4085551212
2, Pam, Jones, pam@jones.com, 4085552222
3, Tommy, Ubando, tommy@ubando.com, 6505551212
4, Tommy, Scott, tommy@scott.com, 6505551232
5, Pemmy, Scott, Pemmy@scott.com, 6505551232
7, Tommy1, Scott, tommy1@scott.com, 408-555-4444
8, Tommy21, Scott, tommy1@scott.com, null>

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 
  
  <BR>
* **Method: printStudentsByLastName**
  
  GET 

    
*  **URL Params**

   **Required:**
   
  "lastName":"[String]" 


* **Data Params**
	<None>

* **Success Response:**
  
    * **Code:** 200 <br />
    **List Of All the Students** `{ Student Record }`
 
* **Error Response:**

    * **Code:** 404 UNAUTHORIZED <br />
    **Content:** `{ error : "Record Not Found" }`

  
* **Sample Call:**

  <_curl  http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/printAllStudens /getStudentsByLastname?lastName=Ubando_> 

* **Sample Output **
	<  **List Of All the Students** `{ 3, Tommy, Ubando, tommy@ubando.com, 650-555-1212,  }`>
* **Notes:**

  * **Method: Register Student**
  
  POST 

    
*  **URL Params**
   
   NNone
    

* **Data Params**

Body raw JSON
 
 "firstName":"[String]",
	"lastName":"[String]",
	"email":"[String]",
	"phoneNumber":"[Integer]-[Integer]-[Integer]" ("408-555-1212")

* **Success Response:**
    * **Code:** 200 <br />
    ** "Rows updated:"** `{ number of Rows }`
 
* **Error Response:**
    * **Code:** 409 <br />
**Content:** `{ error : " You are already registered, Please enroll for the class " }`


  <_NoneMost endpoints will have many ways they can fail. From unauthorized access, to wrongful parameters etc. All of those should be liste d here. It might seem repetitive, but it helps prevent assumptions from being made where they should be._>

  * **Code:** 409 Conflict <br />
    **Content:** `{ error : "You are already registered, Please enroll for the class" }`

* **Sample Call:**

  <curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"firstName\": \"Jack\", \"lastName\": \"Smith\", \"email\":\"jacksmith@gmail.com\", \"phoneNumber\":\"408-555-2323\"}" " http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/registerStudent "> 

* **Notes:**

* **Method: resgisterForClass**
  
 POST 
  
*  **URL Params**
* **Data Params**


  “studentId”:"[Integer]"
  “subjectId”:"[Integer]"

  <_If making a post request, what should the body payload look like? URL Params rules apply here too._>

* **Success Response:**
  
  <_What should the status code be on success and is there any returned data? This is useful when people need to to know what their callbacks should expect!_>

  * **Code:** 200 <br />
    **Record Added succesfully** `{ Rows updated: 1}`
 * **Error Response:**
  * **Code:** 409 Conflict <br />
    **Content:** `{ error : "You have enrolled for this class" }`
* **Code:** 424Failed Dependency <br />
    **Content:** `{ error : " Student is not registered Please Register" }`
* **Code:** 424Failed Dependency <br />
    **Content:** `{ error : " Subject is not offered  (prints list of all subjects)
		1, Math , 2, Science, 3, Language, ….." }`


* **Sample Call:**
  < curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"studentId\": \"1\", \"subjectId\": \"1\"}"  http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/enrollInClass_> 

* **Notes:**


* **Method: scheduleMeeting**
  
 POST 
  
*  **URL Params**

* **Data Params**<br />

	"studentId":"[integer]",
	"subjectId":"[Integer]",
	"date":"[integer/integer/integer]" (mm/dd/yyyy),
	"time":"[Integer]:[Integer]" ("4:30")

   

* **Success Response:**
 
  * **Code:** 200 <br />
    **Record Added succesfully** `{ Meeting scheduled : 03/23/2000 at  5:30}`
 
* **Error Response:**

* **Code:** 409 CONFLICT <br />
    **Content:** `{ error : " You have scheduled this Meeting choose different time" }`
* **Code:** 424 Failed Dependency <br />
    **Content:** `{ error : "You are not enrolled in theis class" }`
* **Code:** 400 Bad Request <br />
    **Content:** `{ error : Please enter date as mm/dd/yyyy")
* **Code:** 400 Bad Request <br />
    **Content:** `{ error : Please enter Time in 24 hour Format HH:MM")
* **Code:** 400 Bad Request <br />
**Content:** `{ error : cannot schedule Meeting for past month")
* **Code:** 400 Bad Request <br />
**Content:** `{ error : cannot schedule Meeting for past year")
* **Code:** 400 Bad Request <br />
**Content:** `{ error : cannot schedule Meeting Invalid leao year date")




  
* **Sample Call:**

  < curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"studentId\": \"1\", \"subjectId\": \"1\", \"date\":\"23/03/2020\", \"time\":\"14:30\"}" " http://ec2-52-42-165-6.us-west-2.compute.amazonaws.com:8080/My-spring-proj-template/scheduleMeeting "

* **Notes:**