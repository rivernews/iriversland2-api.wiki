Milestone overview:

# 01 Test local dockerization

Iriversland is not yet dockerized. It only uses yaml to deploy on AWS Elastic Beanstalk. 

# Figure out: How to setup GKE cluster

Steps:
- Setup a billing account
- ?: Setup a service account dedicated for Terraform.
- Create K8 Cluster, setup ingress (Firewall) rules
- Configure Gcloud SDK cli tools, authentication (login), connect with Docker, hook up to GCR (Registry).

# Local build Web App & Test Dockerization

Steps:
- Have the web app ready
- Create a Dockerfile for it
- Build and test dockerization

# Config K8 for Web App

We will do Nginx + web app, w/ 3 nodes.

Steps:
- Setup yaml for K8 to create pod for web app
- Setup yaml for K8 to create pod for Nginx
- Setup DNS for cluster nodes

# Figure out: How to use Docker in GKE

# Figure out: How to setup DNS to connect to applications in K8