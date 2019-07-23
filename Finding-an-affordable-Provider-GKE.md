Milestone overview:

## 01 (✅) Test local dockerization

Iriversland is not yet dockerized. It only uses yaml to deploy on AWS Elastic Beanstalk. ([Issue](https://github.com/rivernews/iriversland2-public/issues/3))

Steps:
- [x] Have the web app ready it can run locally before dockerization
- [x] Create a Dockerfile for it
- [x] Build and test dockerization

Extra
- [ ] You can also use [GCP's cloud build](https://cloud.google.com/kubernetes-engine/docs/quickstarts/deploying-a-language-specific-app#containerizing_an_app). It uses the Dockerfile to build image and store on GCP's container registry.

## 02 (🌧) Figure out: How to create GKE cluster [w/ Terraform]

Our tech stack: Django + Nginx + GKE|Kubernetes + Terraform

| Content | Links | May be Useful | Stack |
| --- | --- | --- | --- |
| CL instructions (copy & paste) | [GCP official: Running Django on Google Kubernetes Engine](https://cloud.google.com/python/django/kubernetes-engine#creating_a_service_account) | Know the "essential parts", procedure, orderings. | Django, GKE |
| CL instructions | [DOCKER & KUBERNETES : NGINX INGRESS CONTROLLER ON GCP KUBERNETES](https://www.bogotobogo.com/DevOps/Docker/Docker_Kubernetes_Nginx_Ingress_Controller_GCP_Kubernetes.php) | Nginx's role, setup on GKE | Django, Nginx, GKE |
| CL instructions | [Django Production Deployment on GCP with Kubernetes](https://www.agiliq.com/blog/2018/07/django-on-kubernetes/#setting-up-helm-package-manager)| Helm as a package manager in k8s | Django, GKE |
| cL instructions | [Kubernetes: The Surprisingly Affordable Platform for Personal Projects](https://www.doxsey.net/blog/kubernetes--the-surprisingly-affordable-platform-for-personal-projects) | Affordable, from creating cluster on GKE, config K8 & GKE to deploy app on GKE. No GCP load-balancing required. | (Web app), Nginx, GKE |

Steps:
- Create a project
- [Enable billing](https://cloud.google.com/python/django/kubernetes-engine#creating_a_service_account)
- Enable APIs
- Create K8 Cluster, setup ingress (Firewall) rules
- Configure Gcloud SDK cli tools, authentication (login), connect with Docker, hook up to GCR (Registry).
- [Install Helm](https://www.agiliq.com/blog/2018/07/django-on-kubernetes/#setting-up-google-container-registry-using-docker) for package management in K8
- Setup a service account dedicated for Terraform. [Setup roles](https://github.com/Praqma/terraform-google-gke#setup-your-google-cloud-sevice-account-key).

## 03 (🌧) Config K8 for Web App [w/ Terraform]

We will do Nginx + web app, w/ 3 nodes.

Steps:
- Create namespaces for each app (nginx & django)
- Setup yaml for K8 to create pod for web app
    - We shall not worry about static files serving cuz our Django will use AWS S3.
- Setup yaml for K8 to create pod for Nginx
    - Or [use Helm](https://www.bogotobogo.com/DevOps/Docker/Docker_Kubernetes_Nginx_Ingress_Controller_GCP_Kubernetes.php)? Then you won't need yaml.

Key components
- [ ] `deployment.yaml` configs how pods are run in cluster
- [ ] `service.yaml` configs a single point of access to the web app. (e.g. a http load balancer)
 
## 04 (🌧) Deploy on K8

- 🔰Push local docker containers to K8 (as pods?)

## 05 (🌧) Access by domain name

- 🔰Setup DNS for cluster nodes