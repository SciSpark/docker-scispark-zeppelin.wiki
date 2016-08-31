- Create Docker image
- write dockerfile and start-scispark.sh script
- push container into dockerhub

- Create AIM on AWS

- Create Secutiry group

- Setup Launch Configuration on AWS using AIM
Create Launch Configuration, select already create AIM under My AIMs on left sidebar, choose instance type, give a name under Configure details page, click on Advanced Details, under User Data:
Under configure security group, Select an exicsting security group and select workshop_esip, review and click Create launch configuration

#cloud-config
runcmd:
 - [ sh, -c, "systemctl enable docker.service" ]
 - [ sh, -c, "systemctl start docker-storage-setup.service --ignore-dependencies" ]
 - [ sh, -c, "systemctl start docker.service --ignore-dependencies" ]
 - [ sh, -c, "docker pull mboustani/scispark_zeppelin_workshop_v5" ]
 - [ sh, -c, "docker run -d --name zeppelin --cap-add NET_ADMIN --cap-add mknod --cap-add SYS_ADMIN --device=/dev/fuse --security-opt apparmor:unconfined -it --privileged -p 80:8080 mboustani/scispark_zeppelin_workshop_v5" ]

- Setup AutoScalling on AWS using Launch Configuration
 