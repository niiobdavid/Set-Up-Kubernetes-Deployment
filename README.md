<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Set Up Kubernetes Deployment

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-eks2)

**Author:** Nii OB  
**Email:** niiobdavid@gmail.com

---

## Set Up Kubernetes Deployment

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-compute-eks2_45e6c3de5)

---

## Introducing Today's Project!

In this project, I will prepare a backend app for Kubernetes deployment. This is because Kubernetes deployment requires apps to be containerized and for there to be a container image. This project will get us to create that container image.

### Tools and concepts

I used Amazon EKS, Git, Docker, and Amazon ECR to prepare a backend app for deployment with Kubernetes. Key steps include setting up an EKS cluster, cloning code from GitHub, building and pushing a docker image to Amazon ECR.

### Project reflection

This project took me approximately 40 mins

Something new that I learnt from this experience was that I could open multiple EC2 Instance connects on one EC2 instance and that would not disrupt work flow.

---

## What I'm deploying

To set up today's project, I launched a Kubernetes cluster. Steps I took to do this included launching an EC2 instance, installing eksctl, and modifying the IAM role for my instance so that it has AdministratorAccess. I also ran an eksctl command.

### I'm deploying an app's backend

Next, I retrieved the backend that I plan to deploy. An app's backend means the logic core or the brain that defines how the brain works (eg. collecting, storing, retrieving data; processing transactions; connecting with other services. I retrieved backend code by cloning it from a github repository.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-compute-eks2_1ebb86c71)

---

## Building a container image

Once I cloned the backend code, my next step is to build a container image of the backend. This is because Kubernetes needs a container image for a successful app deployment. At the moment, I haven't prepared a container image yet. Just raw code.

When I tried to build a Docker image of the backend, I ran into a permissions error because I am logged into my EC2 instance as the ec2-user (created automatically from my EC2 Instance's AMI). 
ec2-user can't run root user-level commands without sudo.

To solve the permissions error, I added the ec2-user to the Docker group. The Docker group is a group in Linux systems that grants a user permission to run Docker commands (like docker build).

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-compute-eks2_45e6c3de5)

---

## Container Registry

I'm using Amazon ECR in this project to store my container image. ECR is a good choice for the job because it is an AWS service and integrates well with other AWS services like EKS. This makes deploying the app even faster/more efficient for me.

Container registries like Amazon ECR are great for Kubernetes deployment because I get to store tagged images from a single source of truth. This means that users/other services can pull my container image, without any manual downloading required.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-compute-eks2_l2m3n4o5)

---

## EXTRA: Backend Explained

After reviewing the app's backend code, I've learnt that the app functions by extracting data from another API, but I also have my own API in app.py that's responsible for others wanting access to my service.

### Unpacking three key backend files

The requirements.txt file lists all the dependencies and libraries that every container needs to install when the container is created.

The Dockerfile gives Docker instructions on how it should build a container image of the backend app. Key commands in this Dockerfile include where it can find a list of all dependencies to install (requirements.txt) and commands that will automatically run.

The app.py file contains 3 main parts: installing dependencies, formatting the data into JSON data, and passing the formatted data to the user/requester.

---

---
