# Get all requests 

**/api/user/requests**
----
  Returns all uer's requests.

* **URL**

  http://helpdezk_url/api/user/requests

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    token | Authentication token  | string

    **Optional:**

    Param | Description| Type
    ------------ | ------------- | --------
    token | Authentication token  | string
    idStatus | Request Status ["ALL" to all status] | string
    page | Page Number  | string
    sortName | Name to sort  | string
    sortOrder | Order to sort [ASC or DESC]  | string
    limit | Page limit  | int

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    Param | Description| Type
    ------------ | ------------- | --------
    token| Authorization token  | string
    id| User id  | int
    name | User name | string
    email | User email| string
    Status | Active or Inactive | String
    phone_number |  User phone number | string
    cel_phone| User cell phone | string
    company | User´s company | string
    city | City | string
    state | State | string
    state_abbr | State abbreviation | string
    country| Country  | string

    Example:

    ```json
    {
        "result": {
            "success": {
                "id": "1061",
                "name": "Demo Operator",
                "email": "demo@helpdezk.cc",
                "status": "A",
                "phone_number": "",
                "cel_phone": "239984014872",
                "company": "Demo Company",
                "city": "Tampa",
                "state": "Florida",
                "state_abbr": "FL",
                "country": "United States"
            }
        }
    }
    ```
    

* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** 
    ```json5
    {
        "result": {
            "error": "Error message."
        }
    }
    ```

    Example:

    ```json5
    {
        "result": {
            "error": "Invalid token, user not loged."
        }
    }
    ```
  