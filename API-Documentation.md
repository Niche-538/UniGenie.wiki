# UniGenie APIs

## User API List
- **/signup** - To sign up new user
- **/login** - For existing user log in
- **/getUsers** - To get all the registered users in the database
- **/getStudentDetails** - To getstudent details of a users
- **/addStudentDetails** - To add student details field for the user
- **/getUserPreferences** - To get user's country and education preferences
- **/addUserPreference** - To set up country and user preferences
- **/blogs** - To get blogs added by the users
- **/addblogs** - To add new blog for the user
- **/getTasks** - To get user's specific task
- **/addTasks** - To add task in the dashboard
- **/getUserUniversityApplications** - Get User University Applications logs 


## University API List
- **/addUniversity** - (Deprecated) Add new university to the database.
- **/getUniversities** - Get all univesities from the database.
- **/getCSUniversityByCountry/{country}** - Get Computer Science universities by country as a parameter.
- **/getMechUniversityByCountry/{country}** - Get Mechanical universities by country as a parameter.
- **/getMbaUniversityByCountry/{country}** - Get Mba universities by country as a parameter.
	
## API Specifications

### - `POST` /signup

- Request Body
             
             { 
               "first_name": "Patrick",
               "last_name": "Campbell",
               "email": "pcambell@ufl.edu",
               "password": "password123"
             }

### - `POST` /login

- Request Body
        
       {
           "email": "pcambell@ufl.edu",
           "password": "password123"
        }
       

### - `GET` /getUsers

- Response Body
    
        [
           {
             "ID": 0,
             "CreatedAt": "2022-03-04T01:47:06Z",
             "UpdatedAt": "2022-03-04T01:47:06Z",
             "DeletedAt": null,
             "user_id": 0,
             "first_name": "Patrick",
             "Last Name": "Campbell",
             "username": "pcambell@ufl.edu",
             "password": "password123"
           }
        ]
    

### - `GET` /getStudentDetails
 - Response Body
    
        [
           {
              "ID": 0,
              "CreatedAt": "2022-03-04T18:08:29.8739406-05:00",
              "UpdatedAt": "2022-03-04T18:08:29.8739406-05:00",
              "DeletedAt": null,
              "personal_details_id": 1,
              "first_name": "",
              "last_name": "",
              "email": "dgjknf",
              "address_line_1": "",
              "address_line_2": "",
              "city": "kjjnkjsef",
              "state": "kjnjdgf",
              "zip_code": 0,
              "country": "kjgbfnl",
              "institute_name": "",
              "institute_city": "",
              "institute_state": "",
              "degree": "opwk4r",
              "major": "jnbc",
              "cgpa": 8.7,
              "cgpa_scale": 0,
              "gre": 335,
              "gre_verbal": 0,
              "gre_quant": 0,
              "gre_awm": 0,
              "toefl": 120,
              "toefl_read": 0,
              "toefl_listen": 0,
              "toefl_speak": 0,
              "toefl_write": 0,
              "ielts": 9,
              "ielts_read": 0,
              "ielts_listen": 0,
              "ielts_speak": 0,
              "ielts_write": 0,
              "user_id": 0,
              "User": {
                    "ID": 0,
                    "CreatedAt": "0001-01-01T00:00:00Z",
                    "UpdatedAt": "0001-01-01T00:00:00Z",
                    "DeletedAt": null,
                    "user_id": 0,
                    "first_name": "",
                    "last_name": "",
                    "email": "",
                    "password": ""
              }
           }
        ]
   



### - `POST` /addStudentDetails

- Request Body

           {
                "first_name": "Test",
                "last_name": "User",
                "email": "tu@ufl.edu",
                "address_line_1": "Alachua",
                "address_line_2": "County",
                "city": "Gainesville",
                "state": "Florida",
                "zip_code": 32608,
                "country": "USA",
                "institute_name": "UF",
                "institute_city": "Gainesville",
                "institute_state": "Florida",
                "degree": "MS",
                "major": "CS",
                "cgpa": 4.0,
                "cgpa_scale": 4.0,
                "gre": 335,
                "gre_verbal": 165,
                "gre_quant": 170,
                "gre_awm": 5.5,
                "toefl": 120,
                "toefl_read": 30,
                "toefl_listen": 30,
                "toefl_speak": 30,
                "toefl_write": 30,
                "ielts": 9,
                "ielts_read": 9,
                "ielts_listen": 9,
                "ielts_speak": 9,
                "ielts_write": 9
            }
        

 - Response Body
    
       {
         "data": {
                   "ID": 0,
                   "CreatedAt": "2022-03-04T23:10:26.8896623-05:00",
                   "UpdatedAt": "2022-03-04T23:10:26.8896623-05:00",
                   "DeletedAt": null,
                   "personal_details_id": 4,
                   "first_name": "Test",
                   "last_name": "User",
                   "email": "tu@ufl.edu",
                   "address_line_1": "Alachua",
                   "address_line_2": "County",
                   "city": "Gainesville",
                   "state": "Florida",
                   "zip_code": 32608,
                   "country": "USA",
                   "institute_name": "UF",
                   "institute_city": "Gainesville",
                   "institute_state": "Florida",
                   "degree": "MS",
                   "major": "CS",
                   "cgpa": 4,
                   "cgpa_scale": 4,
                   "gre": 335,
                   "gre_verbal": 165,
                   "gre_quant": 170,
                   "gre_awm": 5.5,
                   "toefl": 120,
                   "toefl_read": 30,
                   "toefl_listen": 30,
                   "toefl_speak": 30,
                   "toefl_write": 30,
                   "ielts": 9,
                   "ielts_read": 9,
                   "ielts_listen": 9,
                   "ielts_speak": 9,
                   "ielts_write": 9
          }
        }
    

### - `GET` /getUserPreferences
- Response Body
      
      [
        {
           "ID": 0,
           "CreatedAt": "2022-04-20T16:07:59.774163-04:00",
           "UpdatedAt": "2022-04-20T16:07:59.774163-04:00",
           "DeletedAt": null,
           "user_preference_id": 1,
           "user_id": 1,
           "User": {
              "ID": 0,
              "CreatedAt": "0001-01-01T00:00:00Z",
              "UpdatedAt": "0001-01-01T00:00:00Z",
              "DeletedAt": null,
              "user_id": 0,
              "first_name": "",
              "last_name": "",
              "email": "",
              "password": ""
          },
          "course_preference": "Computer Science",
          "country_preference": ""
        } 
      ]


### - `POST` /addUserPreference
- Request Body
         
        {
          "user_id": 1,
          "course_preference": "Computer Science",
          "country": "Germany"
         }

- Response Body
      
       [
        {
           "ID": 0,
           "CreatedAt": "2022-04-20T16:07:59.774163-04:00",
           "UpdatedAt": "2022-04-20T16:07:59.774163-04:00",
           "DeletedAt": null,
           "user_preference_id": 1,
           "user_id": 1,
           "User": {
              "ID": 0,
              "CreatedAt": "0001-01-01T00:00:00Z",
              "UpdatedAt": "0001-01-01T00:00:00Z",
              "DeletedAt": null,
              "user_id": 0,
              "first_name": "",
              "last_name": "",
              "email": "",
              "password": ""
          },
          "course_preference": "Computer Science",
          "country_preference": ""
        } 
      ]



### - `GET` /blogs

- Response Body
          
          [
            {
              "ID": 0,
              "CreatedAt": "0001-01-01T00:00:00Z",
              "UpdatedAt": "0001-01-01T00:00:00Z",
              "DeletedAt": null,
              "blog_id": 1,
              "blog_head": "How to do Siiiiiuuuuu?",
              "blog_content": "Run on the field, take one-legged hop, arms up while hopping, turn around, throw your arms down, and... 
               \"SSSIIIIIIIIIUUUUUUUUU\" ",
              "User": {
                  "ID": 0,
                  "CreatedAt": "0001-01-01T00:00:00Z",
                  "UpdatedAt": "0001-01-01T00:00:00Z",
                  "DeletedAt": null,
                  "user_id": 0,
                  "first_name": "",
                  "last_name": "",
                  "email": "",
                  "password": ""
                },
                "user_id": 3
              }
           ]
 

### - `POST` /addblogs

-  Request Body
          
          {
             "user_id": 2,
             "blog_head": "UF is best school",
             "blog_content": "UF ranks 5 in public school"
          }

- Response Body
          
          [
            {
              "ID": 0,
              "CreatedAt": "0001-01-01T00:00:00Z",
              "UpdatedAt": "0001-01-01T00:00:00Z",
              "DeletedAt": null,
              "blog_id": 1,
              "blog_head": "How to do Siiiiiuuuuu?",
              "blog_content": "Run on the field, take one legged hop, arms up while hopping, turn around, throw your arms down, and... 
               \"SSSIIIIIIIIIUUUUUUUUU\" ",
              "User": {
                  "ID": 0,
                  "CreatedAt": "0001-01-01T00:00:00Z",
                  "UpdatedAt": "0001-01-01T00:00:00Z",
                  "DeletedAt": null,
                  "user_id": 0,
                  "first_name": "",
                  "last_name": "",
                  "email": "",
                  "password": ""
                },
                "user_id": 3
              }
           ]
 


### - `GET` /getTasks

-  Response Body
          
           [
             {
           "ID": 0,
           "CreatedAt": "2022-04-19T02:29:48Z",
           "UpdatedAt": "2022-04-19T02:29:48Z",
           "DeletedAt": null,
           "task_id": 0,
           "task": "Mail Kristina at UF for i20",
           "user_id": 1,
           "User": {
               "ID": 0,
               "CreatedAt": "0001-01-01T00:00:00Z",
               "UpdatedAt": "0001-01-01T00:00:00Z",
               "DeletedAt": null,
               "user_id": 0,
               "first_name": "",
               "last_name": "",
               "email": "",
               "password": ""
              }
            }
          ]


### - `POST` /addTasks

-  Request Body
          
          {
              "user_id": 2,
              "task": "Remind GF to apply to UF"
          }

-  Response Body
          
           [
             {
           "ID": 0,
           "CreatedAt": "2022-04-19T02:29:48Z",
           "UpdatedAt": "2022-04-19T02:29:48Z",
           "DeletedAt": null,
           "task_id": 0,
           "task": "Mail Kristina at UF for i20",
           "user_id": 1,
           "User": {
               "ID": 0,
               "CreatedAt": "0001-01-01T00:00:00Z",
               "UpdatedAt": "0001-01-01T00:00:00Z",
               "DeletedAt": null,
               "user_id": 0,
               "first_name": "",
               "last_name": "",
               "email": "",
               "password": ""
              }
            }
          ]

### - `POST` /addUniversity

    - Body
        
        {
           "name": "University of Florida",
           "website": "www.ufl.edu",
           "address": "4000 SW 37th Blvd",
           "city": "Gainesville",
           "state": "FL",
           "zip": 32608,
           "country": "USA"
         }
        
 - Response
    
       {
          "data": {
          "ID": 0,
          "CreatedAt": "2022-03-04T21:31:10.633944-05:00",
          "UpdatedAt": "2022-03-04T21:31:10.633944-05:00",
          "DeletedAt": null,
          "university_id": 2,
          "name": "University of Florida",
          "website": "www.ufl.edu",
          "address": "4000 SW 37th Blvd",
          "city": "Gainesvile",
          "state": "FL",
          "zip": 32608,
          "country": "USA"
        }
      }
    

### - `Get` /getUniversities

    - Response
    
        [
           {
             "ID": 0,
             "CreatedAt": "2022-03-04T01:47:06Z",
             "UpdatedAt": "2022-03-04T01:47:06Z",
             "DeletedAt": null,
             "user_id": 0,
             "first_name": "Patrick",
             "Last Name": "Campbell",
             "username": "pcambell@ufl.edu",
             "password": "password123"
           }
        ]
    



## API Postman Collection: 
  ```javascript
{
	"info": {
		"_postman_id": "c30f6519-630b-4de5-93ac-c65924868a7b",
		"name": "Unigenie Api",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": "http://localhost:8080/getUsers",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://localhost:8080/getUsers",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"getUsers"
					]
				}
			},
			"response": []
		},
		{
			"name": "http://localhost:8080/getUniversities",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://localhost:8080/getUniversities",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"getUniversities"
					]
				}
			},
			"response": []
		},
		{
			"name": "http://localhost:8080/addUniversity",
			"request": {
				"method": "POST",
				"header": [
					{
						"key": "Content-Type",
						"value": "application/json",
						"type": "text"
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{\n    \"name\": \"University of Texas at Dallas\",\n    \"website\": \"www.td.edu\",\n    \"address\": \"4000 SW 37th Blvd\",\n    \"city\": \"Dallas\",\n    \"state\": \"TX\",\n    \"zip\": \"32608\",\n    \"country\": \"USA\"\n}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "http://localhost:8080/addUniversity",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"addUniversity"
					]
				}
			},
			"response": []
		},
		{
			"name": "http://localhost:8080/signup",
			"request": {
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\n    \"first_name\": \"Anuhrag\",\n    \"last_name\": \"Pathrefrefril\",\n    \"email\": \"ap@uhf.edu\",\n    \"password\": \"phassword\"\n}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "http://localhost:8080/signup",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"signup"
					]
				}
			},
			"response": []
		}
	]
}


