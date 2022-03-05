# Unigenie API's

## User Scenarios (covered)
- Add University
    - Admin can use this api to add new universities into database.


### Event
- `POST` /event
    - Body
        ```javascript
        {
            "date": "2022-03-03",
            "event_id": "622185e36c753b4321123c9a",
            "event_name": "Evenus",
            "location": "hshja",
            "organizer": "hasmne",
        }
        ```
    - Response
    ```javascript
        {
            "InsertedID": "61fdccf4a3d1ffd7dabe1d33"
        }
    ```
- `Get` /event
    - Header
        ```javascript
        {
            "token":"valid_token",
        }
        ```
    - Response
    ```javascript
        {
            "total_count": 1,
            "user_items": [
            {
                "_id": "620456d3c1a2300e50c27443",
                "created_at": "2022-02-09T19:05:39-05:00",
                "date": "02.23.1998",
                "event_name": "gatornights",
                "location": "reitz union",
                "organizer": "navigators",
                "time": "10:10pm",
                "updated_at": "2022-02-09T19:05:39-05:00"
            },]
        }
    ```
