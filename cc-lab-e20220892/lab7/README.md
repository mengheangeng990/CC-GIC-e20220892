# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** Eng Mengheang
- **Student ID:** e20220892
- **Learner Lab user name:** voclabs/user5619355=ENG_MENGHEANG
- **Date completed:** 17 December 2026

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

**Invoke URL:**

`https://jg6gnfx43e.execute-api.us-east-1.amazonaws.com/v1`

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

**1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?**

Because the table uses a partition key (`Name`) and a sort key (`Color`). Both values together make a unique primary key.

**2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.**

Because DynamoDB uses the HTTP POST method for its API operations, including `GetItem`. The API Gateway method is still GET for the user.

**3. What does a mapping template do? Use your GET template as the example: where does each value come from?**

A mapping template changes the request data into the format DynamoDB needs.

- `TableName`: A fixed value, `Fruits`.
- `Name`: Comes from the URL path parameter `{name}`.
- `Color`: Comes from the query string parameter `color`.
- `S`: Tells DynamoDB that the value is a string.

**4. What happened when you called `GET /fruit/Apple` without the `color` parameter? Why?**

The request should return a Bad Request error (HTTP 400) because the `color` query parameter is required in the method request settings.

**5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.**

- **Advantage:** It is simpler and can reduce cost because no Lambda function is needed.
- **Limit:** It is harder to handle complex business logic because the integration mainly uses mapping templates.

## Problems and how I solved them (optional)

I had a problem creating the AWS service integration because the execution role was missing. I solved it by using the `LabRole` ARN.

I also checked the API by running Python scripts in AWS CloudShell. Both GET and POST requests worked successfully.

## AI note (optional)

I used ChatGPT to guide me through the AWS setup and explain the API configuration. I checked the results by testing the API and verifying the items in DynamoDB.

## Clean up

- [ X ] `FruitsAPI` deleted.
- [ X ] `Fruits` table deleted.
