# Unigenie API's

## API List
- Add University
    - Admin can use this api to add new universities into database.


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
          "name": "University of Texas at Dallas",
          "website": "www.td.edu",
          "address": "4000 SW 37th Blvd",
          "city": "Dallas",
          "state": "TX",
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