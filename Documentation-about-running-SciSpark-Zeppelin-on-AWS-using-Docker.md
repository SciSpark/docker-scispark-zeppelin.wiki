- Create Docker image
- write dockerfile and start-scispark.sh script
- push container into dockerhub

- Create AIM on AWS

- Create Secutiry group

- Setup Launch Configuration on AWS using AIM
Create Launch Configuration, select already create AIM under My AIMs on left sidebar, choose instance type, give a name under Configure details page, click on Advanced Details, under User Data:
Under configure security group, Select an exicsting security group and select workshop_esip, review and click Create launch configuration

- Setup AutoScalling on AWS using Launch Configuration
 