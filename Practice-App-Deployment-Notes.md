This document describes detailed deployment configurations of our API project:

- The system is deployed to an [AWS EC2 t3.micro](https://aws.amazon.com/ec2/instance-types/?nc1=h_ls) instance with Ubuntu 18.04 installed.
- Our app is fully containerized with [Docker](https://docker.com/) and [Docker Compose](https://docs.docker.com/compose/). You can checkout our [docker-compose.yml](https://github.com/bounswe/bounswe2019group2/blob/master/practice-app/docker-compose.yml) and [Dockerfile](https://github.com/bounswe/bounswe2019group2/blob/master/practice-app/backend/Dockerfile) configurations.
- We use [nginx](https://www.nginx.com) as a router to backend and frontend parts of our project. Checkout: [nginx.conf](https://github.com/bounswe/bounswe2019group2/blob/master/practice-app/nginx.conf)
- The deployed website is fully secured with HTTPS. We got our SSL certificate from https://letsencrypt.org. 
