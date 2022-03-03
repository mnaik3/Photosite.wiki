Solution for Issue 1: “what happens when an instance stops running?" When an instance stops, there is a loss of data where we have to create instances again. To prevent re-setup, We can create the image and can be viewed under AMI.Next We can use the AWS Command Line Interface (AWS CLI) to run a VM Import/Export job. Then, a copy of server is created as an Amazon Machine Image (AMI) and uploaded to an Amazon Simple Storage Service (Amazon S3) bucket. You can launch the AMI as an EC2 instance.Before importing a VM, we need to prepare your AWS environment by creating a service account with appropriate permissions, and must prepare our locally hosted VM so that it will be accessible once it is imported into AWS.Install the AWS CLI on an on-premises client and configure it with the AWS credentials generated for the VM import user.Create a new S3 bucket in the same AWS Region of EC2 instance and create an IAM role with trust-policy.json. Replace disk-image-file-bucket with your S3 bucket name. Then Upload the image to the S3 bucket. Now run the AWS CLI command import-image. Finally the image will be imported as an AMI, then we should launch the instance from an AMI with choosing instance type and configuring it.

![15](https://user-images.githubusercontent.com/100692886/156548617-3686dd89-51cd-42e8-af7b-70ee01851bed.PNG)

![16](https://user-images.githubusercontent.com/100692886/156549115-7da272a2-0767-4b41-b030-016322423c08.PNG)

![17](https://user-images.githubusercontent.com/100692886/156549134-d9f17c3a-91f4-4101-9281-e98db01f4829.PNG)

![18](https://user-images.githubusercontent.com/100692886/156549166-cfc597a9-bab9-4cf2-a966-bd7bd637f850.PNG)

![19](https://user-images.githubusercontent.com/100692886/156549193-0487826d-8d37-4766-b16f-da4882bde5c9.PNG)

![20](https://user-images.githubusercontent.com/100692886/156549222-bdb5a551-d3d6-44f3-b62c-c62d2c156446.PNG)

![21](https://user-images.githubusercontent.com/100692886/156549243-2d82a47e-ed02-4d20-bc69-172d9adb5455.PNG)
