Detailed steps are explained in YouTube video as below:
https://youtu.be/aVERF7vZlq8

Login to AWS login console:

<img width="1400" alt="Screen Shot 2022-03-01 at 8 46 55 PM" src="https://user-images.githubusercontent.com/100692886/156543932-12eaec17-5fdf-4258-8318-0089ab0fd135.png">


Launching EC2 Instance:

<img width="1427" alt="Screen Shot 2022-03-01 at 8 49 00 PM" src="https://user-images.githubusercontent.com/100692886/156297142-5b52e2b6-c914-4de7-bb39-92fd73cf27e5.png">

Select Amazon linux machine option as below:

<img width="1428" alt="Screen Shot 2022-03-03 at 12 37 53 AM" src="https://user-images.githubusercontent.com/100692886/156527836-25d1c84f-5e23-4a09-96a0-143a17cffb01.png">


Select Next Step:

<img width="1429" alt="Screen Shot 2022-03-03 at 12 45 53 AM" src="https://user-images.githubusercontent.com/100692886/156529509-c2e77574-e1a6-4b35-9bed-0f0becb90fd7.png">

Select Next Step:

<img width="1436" alt="Screen Shot 2022-03-03 at 12 50 28 AM" src="https://user-images.githubusercontent.com/100692886/156530159-2eb8fa4a-c0ed-460f-b871-7fa4b2506c37.png">

Select Next Step:

<img width="1429" alt="Screen Shot 2022-03-03 at 12 54 19 AM" src="https://user-images.githubusercontent.com/100692886/156530665-201d9e1f-dde6-46b2-9f4c-d79b3d86aba2.png">

Select Next Step:

<img width="1434" alt="Screen Shot 2022-03-03 at 12 56 17 AM" src="https://user-images.githubusercontent.com/100692886/156543475-ff3beebf-aeb7-4956-9088-7493b728d2c3.png">


Select Next Step:

<img width="1438" alt="Screen Shot 2022-03-03 at 12 57 11 AM" src="https://user-images.githubusercontent.com/100692886/156531190-2e84c395-0d27-4d50-9fbf-f3b38ecec72b.png">

Configure Security Group:

<img width="1433" alt="Screen Shot 2022-03-03 at 12 59 17 AM" src="https://user-images.githubusercontent.com/100692886/156531550-6bd23606-dde9-4b60-859d-e5d0fff99add.png">

Launch Instance:

<img width="1435" alt="Screen Shot 2022-03-03 at 1 01 28 AM" src="https://user-images.githubusercontent.com/100692886/156531809-b7651f70-68de-4d32-88b7-39b80b5ebc6e.png">

Download Public Key:

<img width="1434" alt="Screen Shot 2022-03-03 at 1 03 23 AM" src="https://user-images.githubusercontent.com/100692886/156532103-1807bb5a-6033-49cc-b522-4aac6dd7e44d.png">

Launch EC2 instance:

<img width="1423" alt="Screen Shot 2022-03-03 at 1 05 12 AM" src="https://user-images.githubusercontent.com/100692886/156544487-9dd61433-beb7-4eff-8d19-78c90c0caeae.png">


View Launched Instance:

<img width="1436" alt="Screen Shot 2022-03-03 at 1 06 29 AM" src="https://user-images.githubusercontent.com/100692886/156532684-6a30cc21-1280-4df4-8969-1cb043f978c0.png">

Instance is up and running successfully:

<img width="1438" alt="Screen Shot 2022-03-03 at 1 08 30 AM" src="https://user-images.githubusercontent.com/100692886/156532948-4bd635e6-bf9f-4429-a54f-b3267bf920ee.png">

Now we need to generate private key by loading public key in Puttygen application:

<img width="1432" alt="Screen Shot 2022-03-03 at 1 10 48 AM" src="https://user-images.githubusercontent.com/100692886/156533472-850a6f76-ce15-408f-995d-c5c59f03a7f8.png">

Download Private key in a ppk file by clicking on save private key button:

<img width="1425" alt="Screen Shot 2022-03-03 at 1 15 03 AM" src="https://user-images.githubusercontent.com/100692886/156544983-44b69f4b-932e-46e7-b0e2-58c9d0741b92.png">


Now go to Elastic IP section, click on allocate elastic IP address and click on allocate without changing any details:

<img width="1427" alt="Screen Shot 2022-03-03 at 1 17 13 AM" src="https://user-images.githubusercontent.com/100692886/156534433-78035eb5-78d2-4552-b69e-7bf6426009b3.png">

Elastic IP allocated successfully:

<img width="1429" alt="Screen Shot 2022-03-03 at 1 19 15 AM" src="https://user-images.githubusercontent.com/100692886/156545617-866d4ab6-1b3a-4e9b-a504-80ec4c111d4c.png">


Associate IP address by clicking on associate Elastic IP Address:

<img width="1435" alt="Screen Shot 2022-03-03 at 1 20 46 AM" src="https://user-images.githubusercontent.com/100692886/156535039-83ba5668-3262-45df-abc2-231cd8fd9b14.png">

Add running Instance and click associate:

<img width="1433" alt="Screen Shot 2022-03-03 at 1 23 45 AM" src="https://user-images.githubusercontent.com/100692886/156535932-45e3bae6-fa40-4f77-b755-aa304cabb250.png">

IP associated successfully:

<img width="1437" alt="Screen Shot 2022-03-03 at 1 27 57 AM" src="https://user-images.githubusercontent.com/100692886/156545829-3e1de3b4-598c-4317-b08e-819147b096a2.png">


Now Open Putty and add host name as public IPV4 address:

<img width="1438" alt="Screen Shot 2022-03-03 at 1 31 08 AM" src="https://user-images.githubusercontent.com/100692886/156536737-99a78e1a-080e-4a84-b217-b5bacb433bf3.png">

Go to data add login user name and expand SSH:

<img width="1436" alt="Screen Shot 2022-03-03 at 1 32 23 AM" src="https://user-images.githubusercontent.com/100692886/156546149-188c12fa-70ea-414a-90b3-30a3f1ad608e.png">

Now go to Auth and browse private key we downloaded earlier from putty:

<img width="1430" alt="Screen Shot 2022-03-03 at 1 35 08 AM" src="https://user-images.githubusercontent.com/100692886/156537626-b45c4e24-4e5e-4558-9401-2f1200b803c5.png">

Connected to Putty Server successfully:

<img width="1429" alt="Screen Shot 2022-03-03 at 1 38 23 AM" src="https://user-images.githubusercontent.com/100692886/156546649-ee6e94b5-d693-42d2-a032-a73d76ba1707.png">


Run Below commands one by one on Putty command prompt:

<img width="1436" alt="Screen Shot 2022-03-03 at 1 46 39 AM" src="https://user-images.githubusercontent.com/100692886/156539584-ab8321e4-a75a-4a54-b90f-7548cb829887.png">

Commands Running successfully:
<img width="1436" alt="Screen Shot 2022-03-03 at 1 48 50 AM" src="https://user-images.githubusercontent.com/100692886/156539915-fe826767-4f24-4810-bdad-23e6b41d33e6.png">

<img width="1436" alt="Screen Shot 2022-03-03 at 1 51 44 AM" src="https://user-images.githubusercontent.com/100692886/156540378-49484cf6-5110-4ded-b6c1-6ed01d760b80.png">

Go to EC2 instance screen and copy public IPV4 address:

<img width="1430" alt="Screen Shot 2022-03-03 at 1 53 54 AM" src="https://user-images.githubusercontent.com/100692886/156540928-680c546b-8888-4980-bda6-68c7d8416e36.png">

Go to IP address as below:

<img width="1436" alt="Screen Shot 2022-03-03 at 1 56 25 AM" src="https://user-images.githubusercontent.com/100692886/156541759-7d4f5a5e-1c5c-4f56-b6bf-6c63a765532e.png">

Photosite user list page is loaded successfully:

<img width="1439" alt="Screen Shot 2022-03-03 at 2 01 02 AM" src="https://user-images.githubusercontent.com/100692886/156542066-fb747a40-9407-42c2-b0c8-e8e35df27aa7.png">

Click on User:

<img width="1431" alt="Screen Shot 2022-03-03 at 2 03 43 AM" src="https://user-images.githubusercontent.com/100692886/156542588-1a841926-f4ac-4386-a95d-efafb9a40a71.png">


Thus Photosite is launched successfully on EC2 instance.



