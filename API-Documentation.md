# Unigenie API's

## API List
- Add University
    - Admin can use this api to add new universities into database.
- Add User
    - Admin can use this api to add new user into database.

### University Api's
- `POST` /addUniversity
    - Body
        ```javascript
        {
           "name": "University of Florida",
           "website": "www.ufl.edu",
           "address": "4000 SW 37th Blvd",
           "city": "Gainesville",
           "state": "FL",
           "zip": 32608,
           "country": "USA"
         }
        ```
 - Response
    ```javascript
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
    ```


- `Get` /getUniversities
   
    - Response
    ```javascript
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
    ```
### User Api's
- `POST` /signup
    - Body
        ```javascript
        {
           "first_name": "Patrick",
           "last_name": "Campbell",
           "email": "pcambell@ufl.edu",
           "password": "password123"
        }
        ```
- `Get` /getUsers
   
    - Response
    ```javascript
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
    ```

## Api Postman Collection: 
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