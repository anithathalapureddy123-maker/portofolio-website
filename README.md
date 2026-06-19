# Portfolio Website Deployment Using Docker and AWS EC2

## Overview of the project

This project demonstrates containerization and deployment of a static portfolio website using Docker and AWS EC2.

## Technologies Used

* HTML
* CSS
* Docker
* Nginx
* AWS EC2
* GitHub

## Project folder contains

* index.html
* style.css
* Dockerfile

## Dockerization Steps

1. Created a Dockerfile using Nginx.
2. Built a Docker image.
3. Ran the Docker container locally.
4. Verified website access through localhost.

## AWS Deployment Steps

1. Created an EC2 Ubuntu instance.
2. Installed Docker on EC2.
3. Cloned the GitHub repository.
4. Built the Docker image on EC2.
5. Ran the Docker container on port 80.
6. Accessed the website using the EC2 public IP address.
 
## Commands Used

docker build -t portfolio-website .

docker run -d -p 8080:80 portfolio-website

sudo docker build -t portfolio-website .

sudo docker run -d -p 80:80 portfolio-website

## Result

The portfolio website was successfully containerized using Docker and deployed on an AWS EC2 instance. The website is accessible through the public IPv4 address of the EC2 instance.
