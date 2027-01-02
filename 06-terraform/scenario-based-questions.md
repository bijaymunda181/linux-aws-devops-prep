## 1. A DevOps Engineer manually created infrastructure on AWS, and now there is a requirement to use Terraform to manage it. How would you import these resources in Terraform code?
To import existing AWS resources into Terraform, you can follow  these steps:

1. Write Terraform configuration for the resources you want to manage.
2. Run `terraform import` command for each resource, specifying the resource type and its unique identifier in AWS.

For example:
```
terraform import aws_instance.example i-1234567890abcdef0
```
Repeat this process for each resource you want to manage with Terraform.
![img.png](img.png)