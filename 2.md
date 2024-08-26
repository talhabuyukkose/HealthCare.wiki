# SolutionCollectionApp - RestApi

## Overview

&nbsp; This section of the **SolutionCollectionApp** project focuses on the REST API layer, which is responsible for exposing the application's functionality through HTTP endpoints. It includes controllers, request/response models, and API configurations. This API is designed to effectively manage the payment reminder process and optimize the bank's collection procedures. As a core component of the project, it supports the frontend by managing communication processes through a comprehensive REST API. Each endpoint requires specific parameters to perform its designated function and returns appropriate responses. Proper utilization of the API encourages customers to make timely payments, enhancing the bank's operational efficiency and strengthening customer relationships.

## Installation

To get started with the REST API layer, follow these steps:

1. **Clone the repository:**

    ```bash

    git clone https://github.com/sadeyazilim/SolutionCollectionApp.git
    cd SolutionCollectionApp/CollectionApp.RestApi

    ```

2. **Install dependencies:**
    Ensure you have all necessary dependencies installed. You can use the following command if you're using .NET:

    ```bash

    dotnet restore

    ```

## Usage

Here's how you can use the REST API layer in your project:

  1. **Run the API:**
    Use the following command to run the API:

      ```bash

      dotnet run

      ```

      **Run with Docker:**

      ```bash
      #IMPORTANT: Remove out folder
      rm out
      dotnet publish  -o out -c Release -r linux-x64 
      
      docker image remove collection_restapi:testv1
      
      docker build -t collection_restapi:testv1 .
      docker build -f .\Dockerfile-prd  -t collection_restapi:testv1 . 
      docker build -f .\Dockerfile_restapi  -t collection_restapi:testv1 .
      
      docker network create collectionNetwork
      docker run -it -d --network=collectionNetwork -e ASPNETCORE_ENVIRONMENT=Staging -p 7080:7080  collection_restapi:testv1

      ```

  2. **Access the API:**
    Once the API is running, you can access it at `http://localhost:7080` (or the configured port).

  3. **Example Endpoints:**
    - **GET /api/examples:** Retrieves a list of examples.
    - **POST /api/examples:** Creates a new example.
    - **PUT /api/examples/{id}:** Updates an existing example.
    - **DELETE /api/examples/{id}:** Deletes an example.

## Configuration

To configure the REST API layer, you might need to set up some environment variables or configuration files. For example, you can use a `appsettings.json` file to store your API settings:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Server=your_server;Database=your_database;User Id=your_user;Password=your_password;"
  }
}
```

## CORS Support

&nbsp; The API provides comprehensive support for Cross-Origin Resource Sharing (CORS), allowing requests from any origin.

## JSON Response Format

&nbsp; The API provides responses in JSON format. Below are examples of typical successful and error responses to help you understand the structure and content of the API responses.

## Successful Responses

<details>
<summary><h4>1. Return Object Model</h4></summary>
  
```json
{
    "statusCode": 200,
    "message": "Successfully called ....",
    "dateTime": "2024-07-23T08:01:59.513444Z",
    "data": {}
}
```

</details>
<details>
<summary><h4>2. Return Objects in Array Model</h4></summary>
  
```json
{
    "statusCode": 200,
    "message": "Successfully called ....",
    "dateTime": "2024-07-23T08:01:59.513444Z",
    "data": [
      {},
      {}
    ]
}
```

</details>
<details>
<summary><h4>3. Return Objects In Array Model With Pagination</h4></summary>

```json
{
  "totalRowCount": 109,
  "totalPageCount": 55,
  "offset": 0,
  "limit": 2,
  "statusCode": 200,
  "message": "Successfully called by ...",
  "dateTime": "2024-07-24T14:21:36.0666289Z",
  "data": [
      {},
      {}
    ]
}
```  

</details>

## Error Responses

<details>
<summary><h4>1. Not Valid Input Response</h4></summary>

```json
{
  "statusCode": 400,
  "message": "Validation errors occurred",
  "dateTime": "2024-07-23T08:02:24.2885392Z",
  "data": null,
  "errors": {
    "guid": [
      "The value 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx' is not valid."
    ]
  }
}
```

</details>
<details>
<summary><h4>2. Not Found Response</h4></summary>

```json
{
  "statusCode": 400,
  "message": "Entity with guid xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx not found.",
  "dateTime": "2024-07-23T08:04:07.2424163Z",
  "data": null
}
```  

</details>
<details>
<summary><h4>3. Required Parameter Response</h4></summary>

```json
{
  "statusCode": 400,
  "message": "Validation errors occurred",
  "dateTime": "2024-07-23T08:04:30.2292636Z",
  "data": null,
  "errors": {
    "guid": [
      "The xxxx field is required."
    ]
  }
}
```  

</details>
<details>
<summary><h4>4. Invalid JSON Response</h4></summary>

```json
{
  "statusCode": 400,
  "message": "Validation errors occurred",
  "dateTime": "2024-07-23T09:19:28.5888657Z",
  "data": null,
  "errors": {
    "$": [
      "Expected depth to be zero at the end of the JSON payload. There is an open JSON object or array that should be closed. Path: $ | LineNumber: 7 | BytePositionInLine: 0."
    ],
    "createWorklist": [
      "The createWorklist field is required."
    ]
  }
}
```

</details>

<details>
<summary><h4>5. Invalid Foregin Key Response</h4></summary>

```json
{
  "statusCode": 400,
  "message": "XXXX couldn't create. Message : An error occurred: Foreign Key Violation: Invalid foreign key reference. Constraint name: FK_XXXX_YYYYY_YYYYYId.",
  "dateTime": "2024-07-24T14:42:53.1400892Z",
  "data": null
}
```

</details>

# [Endpoints Documentation](https://github.com/sadeyazilim/SolutionCollectionApp/blob/Dev-Talha/CollectionApp.RestApi/ReadmeEndpoints.md)
