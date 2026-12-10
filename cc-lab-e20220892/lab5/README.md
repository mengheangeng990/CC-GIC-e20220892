# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** Eng Mengheang
- **Student ID:** e20220892
- **Learner Lab user name:** ENG_MENGHEANG
- **Date completed:** 10 December 2026

## 1. Security Group Rules

Security group `aws-database-options-security-group` with inbound rules for SSH port 22 and Custom TCP ports 8000 and 5173, including its outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

S3 bucket `clab-imagestore-e20220892` with its public access settings and bucket policy visible.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

RDS instance `aws-dbo-sql` with the status **Available** and its endpoint visible.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

Aurora cluster `aws-dbo-aurora` with the status **Available** and its writer and reader endpoints visible.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

DynamoDB table `posts` with the status **Active** and partition key `post_id` visible.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

The EC2 terminal showing the frontend and backend application started successfully.

![Application started in the terminal](images/07-app-start.png)

The application running in the browser at `http://98.84.193.88:5173`.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

Collage showing the EC2 instance, security group, RDS, Aurora, DynamoDB, and S3 resources.

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

The application showing the test account and the sample post with its uploaded image.

![Signup and sample post](images/10-signup-post.png)

## Errors and Troubleshooting

### AWS Credentials Error

- **Problem:** AWS returned `InvalidAccessKeyId` and `UnrecognizedClientException`.
- **Cause:** The temporary AWS Academy credentials required an AWS session token.
- **Solution:** Added `SESSION_TOKEN` and passed it to the Boto3 session and S3 client.

### Missing Posts Error

- **Problem:** The `/get_posts` endpoint returned a 500 Internal Server Error because old post records in RDS could not be found in DynamoDB.
- **Solution:** Removed the four old records from the RDS `user_post` table. The latest post then loaded successfully.

---

## Questions

### 1. Signup writes to the Aurora writer endpoint and login reads from the reader endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?

The writer instance also answers requests from the reader endpoint because the cluster has no Aurora Replica. Therefore, both signup and login can still access the database.

### 2. A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?

The RDS `user_post` table stores the post ID and username. DynamoDB stores the post content, title, and media information. The `/get_posts` endpoint gets the post IDs and usernames from RDS, then uses each post ID to find the matching post in DynamoDB.

### 3. The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?

Both posts can have the same ID. This can cause a primary-key conflict in RDS or overwrite an existing item in DynamoDB. Posts made at the same time on different days can also have the same ID because the date is not included.

### 4. Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?

DynamoDB is a NoSQL database designed for fast access to data using keys. It can store flexible post information without requiring a fixed SQL table structure.

### 5. The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.

- **Plain-text passwords:** If someone accesses the database, they can read users' passwords directly.
- **Public S3 bucket:** Anyone can access uploaded images if they know or obtain the object URLs.

---

## Clean up

Complete these tasks after finishing the lab and saving all screenshots.

- [ Done ] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [ Done ] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [ Done ] S3 bucket emptied and deleted.
- [ Done ] DynamoDB table `posts` deleted.
