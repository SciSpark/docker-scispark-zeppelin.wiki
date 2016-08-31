##Create Docker image
- write dockerfile https://github.com/SciSpark/docker-scispark-zeppelin/blob/master/Dockerfile
- write start-scispark.sh script https://github.com/SciSpark/docker-scispark-zeppelin/blob/master/start-scispark.sh
- push container into dockerhub https://hub.docker.com/r/mboustani/scispark_zeppelin_workshop_v5/

##Create AIM on AWS

- Create Security group
click on create security group, set the name as esip_workshop, under rules for both Inbound and Outbound select All traffic from dropdown and set the destination to anywhere.

- Setup Launch Configuration on AWS using AIM
Create Launch Configuration, select already create AIM under My AIMs on left sidebar, choose instance type, give a name under Configure details page, click on Advanced Details, under User Data:
Under configure security group, Select an existing security group and select esip_workshop, review and click Create launch configuration


runcmd:
 - [ sh, -c, "systemctl enable docker.service" ]
 - [ sh, -c, "systemctl start docker-storage-setup.service --ignore-dependencies" ]
 - [ sh, -c, "systemctl start docker.service --ignore-dependencies" ]
 - [ sh, -c, "docker pull mboustani/scispark_zeppelin_workshop_v5" ]
 - [ sh, -c, "docker run -d --name zeppelin --cap-add NET_ADMIN --cap-add mknod --cap-add SYS_ADMIN --device=/dev/fuse --security-opt apparmor:unconfined -it --privileged -p 80:8080 mboustani/scispark_zeppelin_workshop_v5" ]

- Setup AutoScalling on AWS using Launch Configuration
 click on Create AutoScalling group button, choose existing Configure Launch just created in previous step, 
set the name
under subnet paste: subnet-6713b04d,subnet-cdf285f0,subnet-983580c0,subnet-b3d14cc5  ????
Under Configure Scaling Policy, select Keep this group as its initial size
Skip the Configure Notification
Under Configure Tags put "Name" as Key scispark-zeppelin-docker-instance-esip_workshop as value

