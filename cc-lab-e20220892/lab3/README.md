# Cloud Lab 3 Submission — AWS Storage Options

- **Student name:** Eng Mengheang
- **Student ID:** e20220892
- **Learner Lab user name:** `voclabs/user5619355=ENG_MENGHEANG`
- **Date completed:** 10/12/2026

---

## Part 2.1 — Amazon S3

### Bucket list

![S3 bucket list](images/01-s3-bucket-list.png)

### Uploaded files

![Objects in the bucket](images/02-s3-objects.png)

### Static website

![Static website in the browser](images/03-s3-website.png)

---

## Part 2.2 — Amazon EBS

### Volumes page

![Backup Volume in use](images/04-ebs-volumes.png)

### Attached volume (`lsblk`)

![lsblk output](images/05-ebs-lsblk.png)

**Which device name did your volume get?**

The volume appeared as `/dev/nvme1n1`.

### File read on instance-2

![testfile.txt on instance-2](images/06-ebs-second-instance.png)

---

## Part 2.3 — Amazon EFS

### File system and mount targets

![clab-efs and its mount targets](images/07-efs-file-system.png)

### File created on instance-1

![Writing the file on instance-1](images/08-efs-write.png)

### File listed on instance-3

![Reading the file on instance-3](images/09-efs-read.png)

---

## Questions

**1. After you turned on static website hosting, the endpoint first answered 403 Forbidden. Why, and what changed after you added the bucket policy?**

The bucket did not allow public access to its files. After I added the bucket policy, visitors could read the website files, so the website worked.

**2. `testfile.txt` was still there after you moved Backup Volume to `instance-2`. What would have happened to a file saved on `instance-1`'s root volume after terminating `instance-1`?**

The file remained because it was stored on the separate Backup Volume. A file on the root volume would normally be deleted when the instance was terminated because its root volume was configured to delete on termination.

**3. Why did you run `mkfs` on `instance-1` but not on `instance-2`?**

I ran `mkfs` on `instance-1` because the new EBS volume had no file system. I did not run it on `instance-2` because the volume already had a file system and contained my file.

**4. Why could `instance-1` and `instance-3` use the EFS file system at the same time, when an EBS volume had to be detached first? Why did they have to be in the subnets of the mount targets?**

EFS is a shared network file system, so multiple EC2 instances can access it at the same time. A normal EBS volume is attached to one instance at a time. EFS uses mount targets to provide network access from the VPC. The instances need network access to a mount target, preferably in their own Availability Zone.

**5. For each need, choose S3, EBS or EFS and give one reason.**

- (a) A website's images: **S3**, because it stores files and can provide public access.
- (b) The disk of a database server: **EBS**, because it provides block storage for an EC2 instance.
- (c) A folder shared by several web servers: **EFS**, because multiple instances can access the same files.

---

## Problems and how I solved them

- EC2 instances in a private subnet could not be accessed through EC2 Instance Connect. I created a public subnet and launched replacement instances there.
- The EFS tools installation needed more disk space. I increased the root volume size and expanded the file system.
- I installed the EFS tools and mounted the same EFS file system on two instances to test shared file access.

## AI note

AI suggested checking the disk space before installing EFS tools. I checked the result using `df -h` and confirmed that the root volume had enough free space.

## Clean up

- [x] EC2 instances `instance-1`, `instance-2`, `instance-3`, `instance-1-public`, and `instance-2-public` terminated.
- [x] `clab-efs` and **Backup Volume** deleted.
- [x] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [x] S3 bucket emptied and deleted.
- [x] Extra subnet `lab3-public-subnet-1a` deleted.
