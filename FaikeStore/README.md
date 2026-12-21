### FakeStoreAPI
Document type: Functional Specification
Language: English
Scope: REST API — Products resource
Base URL: https://fakestoreapi.com

#### 1. Project Overview
##### 1.1. Purpose
FakeStoreAPI is a simulated e-commerce REST API that provides product-related data and operations.

The Products module allows API consumers to retrieve, filter, sort, create, update and delete product records.

##### 1.2. Module objectives
The purpose of this module is to provide the following functionality:
- Retrieve all products.
- Retrieve a single product by ID.
- Retrieve a limited number of products.
- Sort products.
- Create a new product.
- Update an existing product.
- Partially update a product.
- Delete a product.

##### 1.3. API conventions
Parameter	Value
Protocol	HTTPS
Data format	JSON
API base URL	https://fakestoreapi.com
Resource	/products
Authentication	Not required for Products endpoints in the documented examples
HTTP methods	GET, POST, PUT, PATCH, DELETE
Important testing note: FakeStoreAPI is a simulated API. Successful write responses do not necessarily mean that the underlying product database has been permanently modified. Treat persistence as a separate behavior to investigate.

#### 2. Product Data Model
##### 2.1. Product object
According to the repository documentation, a product has the following structure. The README also mentions rating information as an addition to the product object. 
GitHub+1

Field	Data type	Description	Required status
id	Number	Unique product identifier	System-generated / existing
title	String	Product name	Not specified
price	Number	Product price	Not specified
description	String	Product description	Not specified
category	String	Product category	Not specified
image	String	Product image URL	Not specified
rating	Object	Product rating information	Additional field
rating.rate	Number	Average product rating	Additional field
rating.count	Number	Number of ratings	Additional field
Example of a product object:
{
  "id": 1,
  "title": "Fjallraven Backpack",
  "price": 109.95,
  "description": "A lightweight backpack",
  "category": "men's clothing",
  "image": "https://fakestoreapi.com/img/example.jpg",
  "rating": {
    "rate": 3.9,
    "count": 120
  }
}


Important: The documentation does not define mandatory fields, minimum/maximum lengths, allowed price ranges or rating boundaries. Do not automatically treat these as established validation rules. They are questions to investigate.
##### 2.2. General response requirements
FR-PROD-GEN-001 — Response format

The API must return product data in JSON format.

FR-PROD-GEN-002 — Product identification

Each existing product must have an ID that identifies the product.

FR-PROD-GEN-003 — Product attributes

Product data should contain the documented product attributes.

FR-PROD-GEN-004 — Data types

The returned product attributes must follow their documented data types.

FR-PROD-GEN-005 — Error handling

The API should provide an appropriate response when a request cannot be processed.

The exact error response format and status codes are not fully specified in the repository documentation.
#### 3. Functional Requirements and User Stories
We'll use the following IDs throughout the project to make it easier to trace requirements to your future test cases.
Feature A — Retrieve All Products
GET
 GET /products

FR-PROD-001 — Retrieve all products

The API must allow consumers to retrieve the complete list of available products.

US-PROD-001

As an API consumer, I want to retrieve all available products so that I can display the product catalog in my application.

Acceptance Criteria
- AC1: The API must accept a GET request to /products.
- AC2: The API must return a JSON response.
- AC3: The response must contain an array of product objects.
- AC4: Each product must contain an id field.
- AC5: Each product must contain a title field.
- AC6: Each product must contain a price field.
- AC7: Each product must contain a description field.
- AC8: Each product must contain a category field.
- AC9: Each product must contain an image field.
- AC10: Product attributes must have the expected data types.
- AC11: If rating information is returned, it must have the documented structure (rate, count).
- AC12: The API must return the complete available product collection when no limit parameter is provided.
Business Rules
- BR-PROD-001: Products are returned as an array.
- BR-PROD-002: Each product is represented as an individual JSON object.
- BR-PROD-003: Product IDs must identify individual product records.
- BR-PROD-004: The API does not require authentication for the documented GET products request.
Feature B — Retrieve Product by ID
GET
 GET /products/{id}

FR-PROD-002 — Retrieve a specific product

The API must allow consumers to retrieve a product using its unique ID.

US-PROD-002

As an API consumer, I want to retrieve a product by its ID so that I can access information about a specific product.

Acceptance Criteria
- AC1: The API must accept a GET request to /products/{id}.
- AC2: The API must return the product matching the provided ID.
- AC3: The response must contain a single product object.
- AC4: The returned product ID must match the requested ID.
- AC5: The returned product must contain the documented attributes.
- AC6: The API must handle a request containing an ID that does not correspond to an existing product.
- AC7: The API must handle an invalid ID value.
Business Rules
- BR-PROD-005: Product ID is used as the product identifier.
- BR-PROD-006: A single-product request must return one product object rather than a collection.
Feature C — Limit Product Results
GET
 GET /products?limit={number}

FR-PROD-003 — Limit the number of products

The API must allow consumers to specify the maximum number of products returned in a response.

US-PROD-003

As an API consumer, I want to limit the number of returned products so that I can retrieve only the amount of data required by my application.

Acceptance Criteria
- AC1: The API must support the limit query parameter.
- AC2: The API must accept a numeric limit value.
- AC3: The number of returned products must not exceed the requested limit.
- AC4: When the requested limit is lower than the total number of available products, the response must contain the requested number of products.
- AC5: When the requested limit is greater than the total number of available products, the response must not contain more products than are available.
- AC6: When the limit parameter is omitted, the API must return the complete product collection.
- AC7: The API must handle invalid limit values.
Business Rules
- BR-PROD-007: The limit parameter controls the maximum number of returned records.
- BR-PROD-008: The parameter is optional.
- BR-PROD-009: The API does not document a maximum allowed limit.
Feature D — Sort Products
GET
 GET /products?sort={order}

FR-PROD-004 — Sort products

The API must allow consumers to sort the product collection in ascending or descending order.

US-PROD-004

As an API consumer, I want to sort products in ascending or descending order so that I can display them in the required sequence.

Acceptance Criteria
- AC1: The API must support the sort query parameter.
- AC2: The API must support the value asc.
- AC3: The API must support the value desc.
- AC4: When sort=asc is provided, products must be returned in ascending order.
- AC5: When sort=desc is provided, products must be returned in descending order.
- AC6: When the sort parameter is omitted, the default sorting order must be ascending.
- AC7: The API must handle unsupported sorting values.
Business Rules
- BR-PROD-010: Supported sorting values are asc and desc.
- BR-PROD-011: The default sorting order is ascending.
- BR-PROD-012: According to the API documentation, sorting is based on product order/ID. The exact implementation should be verified against the live API.
Feature E — Retrieve Product Categories
GET
 GET /products/categories

FR-PROD-005 — Retrieve all product categories

The API must allow consumers to retrieve a list of available product categories.

US-PROD-005

As an API consumer, I want to retrieve all available product categories so that I can display category options in my application.

Acceptance Criteria
- AC1: The API must accept a GET request to /products/categories.
- AC2: The API must return a JSON array.
- AC3: Each category must be represented as a string.
- AC4: The response must contain the available categories.
- AC5: The response must not contain duplicate categories.
Business Rules
- BR-PROD-013: Categories are represented as strings.
- BR-PROD-014: Categories are used to group products.
- BR-PROD-015: The categories endpoint is separate from the individual product endpoint.
Feature F — Filter Products by Category
GET
 GET /products/category/{category}

FR-PROD-006 — Retrieve products by category

The API must allow consumers to retrieve products belonging to a specified category.

US-PROD-006

As an API consumer, I want to filter products by category so that I can retrieve only products belonging to a specific category.

Acceptance Criteria
- AC1: The API must accept a GET request to /products/category/{category}.
- AC2: The API must return products belonging to the requested category.
- AC3: Every returned product must belong to the requested category.
- AC4: The response must contain an array of product objects.
- AC5: The API must handle an unknown category.
- AC6: The API must handle an empty category parameter if the request reaches the endpoint.
- AC7: The API must support the optional sort parameter.
- AC8: When sort=asc is provided, the filtered products must be sorted in ascending order.
- AC9: When sort=desc is provided, the filtered products must be sorted in descending order.
- AC10: When the sort parameter is omitted, the default sorting order must be ascending.
Business Rules
- BR-PROD-016: Products must be filtered according to their category.
- BR-PROD-017: Category filtering must not return products belonging to other categories.
- BR-PROD-018: Category filtering supports ascending and descending sorting.
Feature G — Create a Product
POST
 POST /products

FR-PROD-007 — Create a new product

The API must allow consumers to submit a new product object and receive a response containing the submitted product information and an assigned ID.

US-PROD-007

As an API consumer, I want to create a new product so that I can add product information to the store through the API.

Request body example
{
  "title": "QA Test Product",
  "price": 25.99,
  "description": "Product created for API testing",
  "image": "https://example.com/image.jpg",
  "category": "electronics"
}


Acceptance Criteria
- AC1: The API must accept a POST request to /products.
- AC2: The request body must be sent in JSON format.
- AC3: The API must process the submitted product data.
- AC4: The response must contain a product object.
- AC5: The response must contain an assigned product ID.
- AC6: The response must contain the submitted product attributes.
- AC7: The API must handle an empty request body.
- AC8: The API must handle an incorrectly formatted JSON body.
- AC9: The API must handle requests containing unexpected product attributes.
Business Rules
- BR-PROD-019: The product ID is generated by the API in the documented example.
- BR-PROD-020: The POST operation returns a simulated creation result.
- BR-PROD-021: The created product is not permanently inserted into the database.
- BR-PROD-022: The documentation does not define mandatory fields or validation constraints for the POST request.
Feature H — Update an Existing Product
PUT
 PUT /products/{id}

FR-PROD-008 — Update product information

The API must allow consumers to submit updated product information for an existing product ID.

US-PROD-008

As an API consumer, I want to update an existing product so that I can modify its product information.

Request body example
{
  "title": "Updated QA Product",
  "price": 49.99,
  "description": "Updated product description",
  "image": "https://example.com/updated-image.jpg",
  "category": "electronics"
}


Acceptance Criteria
- AC1: The API must accept a PUT request to /products/{id}.
- AC2: The API must accept a product ID in the URL.
- AC3: The API must accept product information in the request body.
- AC4: The response must contain a product object.
- AC5: The response must contain the product ID specified in the URL.
- AC6: The response must reflect the submitted product attributes.
- AC7: The API must handle an invalid product ID.
- AC8: The API must handle an empty request body.
- AC9: The API must handle an incorrectly formatted JSON body.
Business Rules
- BR-PROD-023: PUT is used for product update operations.
- BR-PROD-024: The product ID is specified in the URL.
- BR-PROD-025: Updated data is not permanently saved to the database.
Specification limitation: The documentation does not explicitly define whether PUT requires all product fields or how omitted fields should be handled.

This should be investigated rather than assumed.
Feature I — Partially Update an Existing Product
PATCH
 PATCH /products/{id}

FR-PROD-009 — Partially update product information

The API must allow consumers to submit product information for a PATCH operation.

US-PROD-009

As an API consumer, I want to partially update a product so that I can modify product information without necessarily submitting every product attribute.

Request body example
{
  "title": "Partially Updated Product",
  "price": 35.50
}


Acceptance Criteria
- AC1: The API must accept a PATCH request to /products/{id}.
- AC2: The API must accept a product ID in the URL.
- AC3: The API must accept product attributes in the request body.
- AC4: The response must contain a product object.
- AC5: The response must contain the product ID specified in the URL.
- AC6: The response must reflect the submitted attributes.
- AC7: The API must handle an invalid product ID.
- AC8: The API must handle an empty request body.
- AC9: The API must handle an incorrectly formatted JSON body.
Business Rules
- BR-PROD-026: PATCH is available for product update operations.
- BR-PROD-027: PATCH accepts product information through the request body.
- BR-PROD-028: Updated data is not permanently saved to the database.
Specification limitation: The exact PATCH behavior, including how omitted fields are handled, is not fully described.
Feature J — Delete a Product
DELETE
 DELETE /products/{id}

FR-PROD-010 — Delete a product

The API must allow consumers to submit a delete request for a product identified by its ID.

US-PROD-010

As an API consumer, I want to delete a product by its ID so that I can test product deletion functionality.

Acceptance Criteria
- AC1: The API must accept a DELETE request to /products/{id}.
- AC2: The API must accept a product ID in the URL.
- AC3: The API must process the delete request.
- AC4: The API must return a response indicating the result of the operation.
- AC5: The API must handle an invalid product ID.
- AC6: The API must handle a request containing a non-existing product ID.
Business Rules
- BR-PROD-029: DELETE is used to request product deletion.
- BR-PROD-030: The operation does not permanently delete the product from the database.
- BR-PROD-031: The documentation does not specify the exact response body or HTTP status code for DELETE.
#### 4. API Endpoint Summary
This table is your main reference when creating test coverage.
ID	Method	Endpoint	Functionality
EP-01	GET	/products	Retrieve all products
EP-02	GET	/products/{id}	Retrieve product by ID
EP-03	GET	/products?limit=N	Limit results
EP-04	GET	/products?sort=asc	Ascending sort
EP-05	GET	/products?sort=desc	Descending sort
EP-06	GET	/products/categories	Retrieve categories
EP-07	GET	/products/category/{category}	Filter by category
EP-08	POST	/products	Create product
EP-09	PUT	/products/{id}	Update product
EP-10	PATCH	/products/{id}	Partially update product
EP-11	DELETE	/products/{id}	Delete product
Source: Official GitHub repository. 
GitHub

#### 5. Non-Functional Requirements
These requirements concern API quality rather than individual business operations.
ID	Requirement	Description
NFR-PROD-001	Performance	API responses should be returned within a reasonable response time.
NFR-PROD-002	Reliability	The API should handle repeated requests without unexpected failures.
NFR-PROD-003	Data format	Responses should use valid JSON.
NFR-PROD-004	HTTP protocol	Responses should use appropriate HTTP status codes.
NFR-PROD-005	Availability	The API should be accessible through its documented HTTPS base URL.
NFR-PROD-006	Consistency	The same request should return a consistent response structure under unchanged conditions.
Note: These are proposed quality requirements for the learning project, not measured service-level guarantees published by FakeStoreAPI.
#### 6. Test Data Specification
Use these data groups when designing your tests.
##### 6.1. Existing product data
The documented API provides a predefined product collection. The repository examples use product IDs such as 1, 7 and 8. 
GitHub

Data ID	Description	Example
TD-001	Existing product ID	1
TD-002	Another existing product ID	7
TD-003	Non-existing product ID	999999
TD-004	Zero ID	0
TD-005	Negative ID	-1
TD-006	String ID	abc
TD-007	Decimal ID	1.5
##### 6.2. Product creation/update data
Data ID	Field	Example
TD-008	Valid title	QA Test Product
TD-009	Empty title	""""""
TD-010	Valid price	25.99
TD-011	Zero price	0
TD-012	Negative price	-10
TD-013	String price	"""twenty"""
TD-014	Valid description	Product description
TD-015	Empty description	""""""
TD-016	Valid image URL	https://example.com/image.jpg
TD-017	Invalid image URL	not-a-url
TD-018	Valid category	electronics
TD-019	Unknown category	unknown_category
##### 6.3. Query parameter data
Data ID	Parameter	Example
TD-020	Positive limit	5
TD-021	Limit = 1	1
TD-022	Limit = 0	0
TD-023	Negative limit	-5
TD-024	Decimal limit	2.5
TD-025	String limit	abc
TD-026	Valid ascending sort	asc
TD-027	Valid descending sort	desc
TD-028	Invalid sort	random
TD-029	Empty sort	""""""
These are candidate test inputs, not assertions about which values the API must accept.
#### 7. Requirements Ambiguities — BA Questions
Important for Middle QA
This section is particularly important. A QA Engineer should not blindly turn every requirement into a test case.

There are areas where the documentation does not provide enough information to define expected results.

Task is to identify these gaps and formulate clarification questions.
ID	Question	Related functionality
Q-001	What is the minimum allowed product price?	POST, PUT, PATCH
Q-002	Can a product have a price of zero?	POST, PUT, PATCH
Q-003	Are negative prices allowed?	POST, PUT, PATCH
Q-004	Is the title mandatory?	POST, PUT, PATCH
Q-005	What is the maximum title length?	POST, PUT, PATCH
Q-006	What happens when a product ID does not exist?	GET, PUT, PATCH, DELETE
Q-007	What HTTP status code should be returned for an unsuccessful request?	All
Q-008	Does PUT require all product attributes?	PUT
Q-009	Does PATCH preserve attributes omitted from the request?	PATCH
Q-010	What happens when an unsupported category is requested?	Category filtering
Q-011	What is the maximum allowed limit value?	GET products
Q-012	What happens when an invalid sorting value is provided?	Sorting
Q-013	Are category names case-sensitive?	Category filtering
Q-014	Are additional product attributes accepted?	POST, PUT, PATCH
Q-015	Does a DELETE request return the deleted product or an empty response?	DELETE
There is also a documentation inconsistency worth investigating: the README lists /products/products/categories in one route list, whereas the intended categories endpoint is documented as /products/categories elsewhere. You should verify the actual behavior. 
GitHub+1


Do not invent answers to these questions. Mark them as TBD (To Be Defined) until verified.
##### 8. Expected QA Deliverables

For MOD-01, I expect you to prepare the following documentation.
Deliverable	Expected content
Test Scenarios	High-level scenarios for each feature
Test Cases	Detailed test steps and expected results
Positive Testing	Valid requests and expected responses
Negative Testing	Invalid inputs and error handling
Boundary Value Analysis	Limits, IDs, prices and other numeric values
Equivalence Partitioning	Valid and invalid input groups
API Schema Validation	JSON structure and data types
CRUD Testing	Create, retrieve, update and delete operations
Exploratory Testing	Behavior not explicitly defined in requirements
Suggested Test Case format
Use this structure in Excel, Google Sheets, TestRail or Jira:
Field	Description
TC ID	Unique test case identifier
Requirement ID	Related FR or AC
Test Case Title	Short test description
Preconditions	Initial conditions
Test Data	Request parameters/body
Steps	Execution steps
Expected Result	Expected API behavior
Actual Result	Actual API behavior
Status	Pass / Fail / Blocked / Not Run
Priority	High / Medium / Low
Example of an ID structure:
- TC-PROD-001
- TC-PROD-002
- TC-PROD-003
I am intentionally not writing the actual test cases for you. That is your assignment.
#### 9. Your First Assignment
Let's work through this like a real project.
Assignment 01 — Retrieve All Products
Starting task
Related requirements: FR-PROD-001

Endpoint: GET https://fakestoreapi.com/products

Your tasks:
1. Analyze all acceptance criteria for FR-PROD-001.
2. Create a list of Test Scenarios.
3. Write positive and negative Test Cases.
4. Include API response validation.
5. Think about possible edge cases.
6. Identify any missing requirements.
Rules:
- Don't skip negative scenarios.
- Don't assume that HTTP 200 is the only possible response.
- Validate both response structure and data types.
- Don't confuse an empty array with an unsuccessful HTTP request.
- Don't write duplicate test cases.

#### 10. How I will review your work
When you send me your test scenarios and test cases, I will evaluate them in five areas:
Evaluation criteria	What I will check
Requirements coverage	Did you cover all ACs?
Test design	Did you use appropriate test design techniques?
Negative testing	Did you consider invalid inputs?
Expected results	Are they clear and verifiable?
QA thinking	Did you identify gaps and ask relevant questions?
I will also point out missed scenarios and explain why they matter.

One important recommendation: Don't rush through all 11 endpoints. Start with GET /products, complete the test documentation, and get feedback before moving on. The goal is to learn to think like a QA Engineer, not simply produce a large number of test cases.

Your first deliverable is Test Scenarios for FR-PROD-001. Let's see how you approach it.
