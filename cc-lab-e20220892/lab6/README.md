# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** Eng Mengheang
- **Student ID:** e20220892
- **Learner Lab user name:** voclabs/user5619355=ENG_MENGHEANG
- **Bucket name:** my-bucket-696089349495
- **Date completed:** 10/12/2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

I uploaded one JPG image. The Lambda function automatically created the `jpg/` folder and moved the image into it.

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

CloudWatch showed this message:

`We have 1 jpg file(s).`

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

**1. Describe, step by step, what happens from the moment you click Upload until the log line appears in CloudWatch. Name each AWS service involved.**

1. I upload a JPG file to the S3 bucket.
2. Amazon S3 sends a PUT event to AWS Lambda.
3. Lambda runs the Python function.
4. The function copies the file into the `jpg/` folder and deletes the original file.
5. The function counts the files and prints the result.
6. Amazon CloudWatch Logs stores the output.

**2. Why was the trigger limited to PUT events? What would happen with All object create events?**

The trigger uses PUT events to avoid repeated Lambda execution. If we use All object create events, copying the file can trigger Lambda again and cause repeated executions.

**3. The function uses `LabRole`. Which two permissions does this role need for the function to work?**

1. Amazon S3 permissions to read, list, copy, and delete objects.
2. CloudWatch Logs permissions to create log streams and write log events.

**4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?**

AWS Lambda runs my code automatically. I pay based on the number of requests and the time my function runs. I may also pay for S3 storage and CloudWatch Logs usage.

## Problems and how I solved them (optional)

I checked the CloudWatch log stream to confirm that the Lambda function worked correctly.

## AI note (optional)

AI suggested using PUT events to avoid repeated Lambda execution. I checked this by uploading a JPG file and confirming that it moved into the `jpg/` folder and that CloudWatch showed the correct file count.

## Clean up

- [ Done ] Lambda function deleted.
- [ Done ] S3 bucket emptied and deleted.
