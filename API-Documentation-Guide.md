The [Mozilla Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP) are a very helpful addition resource

You can remove all unused fields from documentation

---

# API Documentation Example
## API Name: [Your API Name]
### [Method Name]
- **Route**: [API Route]
- **HTTP Method**: [HTTP Method (GET, POST, PUT, DELETE, etc.)]

Description

[Description of what this API endpoint does]

Request

[Specify request parameters, if any]

- [Parameter 1]: [Description and type]
- [Parameter 2]: [Description and type]
- ...

Response

[Specify the response format]

- **Success Response**:

  - **Status Code**: [HTTP status code]
  - **Data Returned**: [Description of the data returned on success]
  - **Example Response**:
  ```json
  {
    "status": "success",
    "message": "Resource retrieved successfully",
    "data": {
      "id": 123,
      "name": "John Doe",
      "email": "johndoe@example.com",
      "role": "user"
    }
  }
  ```
- **Error Response**:
  - **Status Code**: [HTTP status code]
  - **Data Returned**: [Description of the error response]
  - **Example Response**:
  ```json
  {
    "status": "error",
    "message": "Invalid input data",
    "errors": [
      {
        "field": "email",
        "message": "Email address is required"
      },
      {
        "field": "password",
        "message": "Password must be at least 8 characters long"
      }
    ]
  }
  ```

Data Storage/Modification

[Explain what data is stored or modified by this API]

Data Retrieval

[Explain what data can be retrieved using this API]

Data Deletion

[Explain what data can be deleted using this API]
