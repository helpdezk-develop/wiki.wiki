## Get token based in user credentials

**/api/auth/login**
----
  Returns Autentication Token.

* **URL**

  http://helpdezk_url/api/auth/login

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    login | User login  | string
    password | User password  | string

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    ```json
    {
	    "result": {
		           "success": {
			                   "token": “6df6a97be78f652bbfde838fba1f2d811bf3554ba637a",
			                   "name": "Cláudio Pereira da Silva",
			                   "license": 200701006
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
            "error": "Username and password must be informed."
        }
    }
    ```
  