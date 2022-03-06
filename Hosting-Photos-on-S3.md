Detailed steps for S3 bucket creation are involved in YouTube link as below:


https://youtu.be/aVERF7vZlq8


Search S3 in services as below and goto S3 service:

<img width="1430" alt="Screen Shot 2022-03-05 at 2 03 31 PM" src="https://user-images.githubusercontent.com/100692886/156901346-3a2d2587-240e-4fcd-95a5-394ceb1270cb.png">

Click on Create Bucket in S3 services:

<img width="1430" alt="Screen Shot 2022-03-05 at 2 07 36 PM" src="https://user-images.githubusercontent.com/100692886/156901412-5f3cf073-66de-424e-b30c-d717ed102a08.png">

On Create Bucket screen add name of the bucket as below:

<img width="1432" alt="Screen Shot 2022-03-05 at 2 10 35 PM" src="https://user-images.githubusercontent.com/100692886/156901450-c32eeb40-95e0-444e-9af2-73073d880715.png">

Uncheck below checkbox:

<img width="1438" alt="Screen Shot 2022-03-05 at 2 12 12 PM" src="https://user-images.githubusercontent.com/100692886/156901478-53b85f13-b5a9-41fa-9f1b-3851f14e57cc.png">

Check below acknowledgment:

<img width="1438" alt="Screen Shot 2022-03-05 at 2 13 48 PM" src="https://user-images.githubusercontent.com/100692886/156901520-0768a4aa-3c7e-494f-947a-185950949f66.png">

Now finally click on Create bucket button with existing settings:

<img width="1433" alt="Screen Shot 2022-03-05 at 2 15 13 PM" src="https://user-images.githubusercontent.com/100692886/156901562-8e109e03-dc86-4b36-afbf-61beb3bd72c5.png">

Modify name if duplicated and now bucket will be created successfully:

<img width="1430" alt="Screen Shot 2022-03-05 at 2 17 07 PM" src="https://user-images.githubusercontent.com/100692886/156901608-3609f552-7728-411f-81f6-6ff87b492610.png">

Now click on bucket link and click on upload:

<img width="1437" alt="Screen Shot 2022-03-05 at 2 19 25 PM" src="https://user-images.githubusercontent.com/100692886/156901652-2c000b89-02b1-4bf9-88a6-895529f10aa5.png">

Now click on add files:

<img width="1429" alt="Screen Shot 2022-03-05 at 2 20 52 PM" src="https://user-images.githubusercontent.com/100692886/156901673-db1f55f1-ae7c-4243-a5a0-f219ed8bca79.png">

Browse for project images under rubymine project folder and select all required images:

<img width="1436" alt="Screen Shot 2022-03-05 at 2 22 25 PM" src="https://user-images.githubusercontent.com/100692886/156901716-f87952cf-7232-47c9-8586-7fb61ca1c18c.png">

After Adding images click upload:

<img width="1430" alt="Screen Shot 2022-03-05 at 2 24 53 PM" src="https://user-images.githubusercontent.com/100692886/156901781-616b8ee8-4fc3-4950-a6cb-bdf48c221a09.png">

Files are successfully added in bucket:

<img width="1438" alt="Screen Shot 2022-03-05 at 2 27 22 PM" src="https://user-images.githubusercontent.com/100692886/156901828-cb0fdd39-4a17-4cc0-97e7-472bdff4b926.png">

Now Close this section and go to permissions tab as below:

<img width="1429" alt="Screen Shot 2022-03-05 at 2 29 01 PM" src="https://user-images.githubusercontent.com/100692886/156901878-e8539d30-7154-4d1f-b29a-7e4a80f8c8cc.png">

Edit Bucket Policy on permissions screen:

<img width="1429" alt="Screen Shot 2022-03-05 at 2 31 44 PM" src="https://user-images.githubusercontent.com/100692886/156901925-69d76eb3-b3d2-4559-b16c-ca1ea0389210.png">

On bucket policy screen go to policy generator:

<img width="1439" alt="Screen Shot 2022-03-05 at 2 33 04 PM" src="https://user-images.githubusercontent.com/100692886/156901950-d359dc35-918b-47fb-aee1-6603d356330a.png">

Select Type of policy and principal as below:

<img width="1435" alt="Screen Shot 2022-03-05 at 4 55 56 PM" src="https://user-images.githubusercontent.com/100692886/156904737-fdede37c-4789-4566-8a98-237555b44021.png">

Select Getobject, Putobject in actions tab, Copy ARN from Policy screen paste it to ARN field and add /* to the end of the ARN pasted and finally click on Add statement:

<img width="1432" alt="Screen Shot 2022-03-05 at 4 58 55 PM" src="https://user-images.githubusercontent.com/100692886/156904837-355a9193-8c42-47e5-83ad-471c12861023.png">

Click on generate policy:

<img width="1435" alt="Screen Shot 2022-03-05 at 5 05 01 PM" src="https://user-images.githubusercontent.com/100692886/156904859-b4c103b0-9936-4dbe-9d77-598732df90bc.png">

Now Copy the policy generated:

<img width="1434" alt="Screen Shot 2022-03-05 at 5 06 33 PM" src="https://user-images.githubusercontent.com/100692886/156904905-086f7244-c874-4125-a7be-190110c262fd.png">

Paste this policy on main console policy field as below and save changes:

<img width="1432" alt="Screen Shot 2022-03-05 at 5 09 10 PM" src="https://user-images.githubusercontent.com/100692886/156904940-f5b218c6-0f4c-4503-9f4a-a0b8b7b13799.png">

Policy is saved successfully:

<img width="1430" alt="Screen Shot 2022-03-05 at 5 10 37 PM" src="https://user-images.githubusercontent.com/100692886/156904967-a2b74535-1c01-469f-9370-8f8ca6bfa100.png">



