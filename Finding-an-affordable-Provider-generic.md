# Steps

1. ✅ Create cluster on cloud platform, Terraform preferred
    - ✅ Tweak on cloud provider's web portal UI if necessary.
    - ✅ Start by an easy [cluster-creating Terraform](https://ponderosa.io/blog/kubernetes/2019/03/13/terraform-cluster-create/).
1. Deploy web app on K8
    - ️️✅ Build production docker image, push to online registry (cloud provider's)
        - [This DO doc](https://www.digitalocean.com/community/tutorials/how-to-deploy-resilient-go-app-digitalocean-kubernetes) suggests you use Docker's registry.
            - `docker build . -t shaungc/iriversland2-django -f prod.Dockerfile`
            - `docker run --rm -it -p 8000:8000 shaungc/iriversland2-django --name iriversland2-django-container`
            - `docker push shaungc/iriversland2-django`
        - See if you can **use CircleCI ([DO's doc](https://www.digitalocean.com/community/tutorials/how-to-automate-deployments-to-digitalocean-kubernetes-with-circleci))** ~~or Ansible to automate the docker image process~~.
        -️ ➡️  Still, you'll have to think about how CircleCI and Terraform interact. Even if a script is needed, try to use python instead of shell script.
    - ✅ Install `kubectl`, create K8 deployment and service for web app
    - ️️️➡️ How to deploy? Use the [surprisingly affordable](https://www.doxsey.net/blog/kubernetes--the-surprisingly-affordable-platform-for-personal-projects) as a tutorial base. Look at Terraform's [kubernetes_deployment](https://www.terraform.io/docs/providers/kubernetes/r/deployment.html).️
    -   ➡️ How to create service?  Look at Terraform's [kubernetes_service](https://www.terraform.io/docs/providers/kubernetes/r/service.html).
1. Create Nginx Ingress, perhaps using Helm. Terraform preferred. (keywords: Daemon Set | Config Map)
    - ✅ Create [cluster & Nginx Ingree by Helm in Terraform](https://medium.com/@stepanvrany/terraforming-dok8s-helm-and-traefik-included-7ac42b5543dc).
    - 🔥 See if you can access the cluster from IP?
1. Handle node IP updates w/ DNS
    - 🔥 Setup [external DNS (SO)](https://stackoverflow.com/questions/54119399/expose-port-80-on-digital-oceans-managed-kubernetes-without-a-load-balancer). Also Terraform officials [latest external DNS deployment](https://www.hashicorp.com/blog/using-the-kubernetes-and-helm-providers-with-terraform-0-12).
1. Access the web app by url
    - See if you can access Django or Nginx by a subdomain of `shaungc.com`
1. Cert management. Consider "Let's Encrypt" using Helm.

Further...

1. Namespace, but we can deal with this later, really. [An example using namespace to create deployment and service in Terraform](https://itmecho.com/managing-kubernetes-with-terraform/).

---

# Debugging

1. ❎ The production iriversland2 running in local docker container is serving static files in the wrong url. We can use nginx to fix this, but can we config django to point to the correct aws s3 bucket? Currently it always points to media bucket.
    1. ❎ Note - did you also setup credentials?
        - ❎ Let's test if it can work w/ credential files, for now.
1. static file Issue: dockerfile prod build too slow!
    1. ✅ Remove ckeditor in django - all frontend lib should be managed by npm, and should never needed to be copied!
    1. ✅ Test if local macos works
        1. staticfiles of django admin is the main cause of slow upload. When doing collectstatics.
    1. ✅ Test if dev dockerfile works
        1. ✅  Error - migration references to ckeditor upload. Try to [follow this SO](https://stackoverflow.com/questions/29965391/django-migrations-reference-a-deleted-module).
    1. ❎ Test if prod dockerfile successfully built
1. ✅  Test push docker image on docker registry
1. 🔥 Spin up DO server by Terraform
1. 🔥 Test prod on DO cluster using command line
1. 🔥 Serving frontend entrypoint
    1. Setup Nginx to redirect /static/ and /media/ traffic to their s3 buckets, respectively. Don't let Django serve static files, except for base url /, which django will handle it and redirect to /static/index.html.
    1. Custom nginx config: since we're using helm to install nginx, we need to see how helm allows this. See [configmap & annotations](https://github.com/nginxinc/kubernetes-ingress/blob/master/docs/configmap-and-annotations.md).
1. 🔥 Link domain name, DNS and K8 together, like [cert manager](https://itnext.io/kubernetes-base-config-for-nginx-ingress-cert-manager-helm-tiller-edf5645e04ef).
1. 🔥 Enable https in K8
1. Credential management - move credentials out from docker image, and let K8 do it.

# Diary

- Following the [digitalocean circleci + k8](https://www.digitalocean.com/community/tutorials/how-to-automate-deployments-to-digitalocean-kubernetes-with-circleci) tutorial.
    - 🔥 Basically converting yaml to terraform hcl.
    - Because digitalocean has quality doc, the tutorial probably will work. Since we've done the docker registry push part, the rest is K8 deployment settings, which is purely cicd. It should work...!

## Debugging: deployment keep timed out
- ❎ Try a fresh terraform apply, and use kubectl to probe creation of namespace, sa, deployment, etc.
    - Remember to prepend kubeconfig, and append namespace.
- ❎ Try to tweak parameters. See helm succeed, why can't you? (Tweaking namespace to `kube-system`)
- ❎ Google `kubernetes_deployment` error: `Error: Waiting for rollout to finish: 0 of 1 updated replicas are available...`.
- See the kubectl log
    - ✅ Try the [k8 official doc](https://kubernetes.io/docs/tasks/debug-application-cluster/) first.
        - Seems like it's related to [`image_pull_policy`](https://stackoverflow.com/questions/49639280/kubernetes-cannot-pull-image-from-private-docker-image-repository), we got same error as posted.
        - **Using the log, we noticed that dockercfg should have an additional level - "auths". After doing this, terraform is able to finish the apply. We are ready to continue the tutorial**. [Official doc](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/#inspecting-the-secret-regcred).
        - Also notice that kubectl probe should be namespace-aware. Either append --namespace=`your namespace`, or use `--all-namespaces` in **every command**.
- Set a shorter timeout then default (10 min)
- Double check service account
- Double check any K8 resources that is supposed to be created, but not using kubectl get to probe.
- Last try: Just use yaml to try to deploy manually

## Handling secret
- Currently did not put credentials, secrets in dockerignore. So should "just work". After all, we have our docker private repo protecting it.
- May want to use Vault + kubernetes_secret in the future or other projects.

# Steps in CI/CD DO tutorial:
1. ✅ (DO) Create digitalocean cluster
1. ✅ (App) Create local git repo
1. ✅ (K8) Create service account
1. ✅ (K8) Create role, create role binding
1. ✅ (App) Create web app, dockerize, build, run, and push to dockerhub registry
1. ➡️ (K8) Create deployment and service
    1. ✅ Error: cannot deploy, also cannot create k8 secret.
        1. Test - if "app" namespace created? `kubectl ... get namespace`. ✅
        1. Test - if the cicd service account is created? `kubectl ... get sa` 🛑
        1. Test - can K8 create secret? Can use `kubectl get secret` to check. 🛑
        1. Test - did deployment succeed? Currently can only test by waiting till terraform done. [10m] 🛑
    1. ✅ Solution
        1. In order to have terraform create the resources, you have to claim dependency on them; otherwise they will not be created if not referenced by anyone. --> really?
    1. ✅ Can we test the published service?
        - ❎ Yes we can forward a port `kubectl --kubeconfig kubeconfig.yaml port-forward $(kubectl --kubeconfig kubeconfig.yaml get pod --namespace django | grep -E "django-deployment" | awk '{print $1}') 8000:80`
            - ✅ 🎉 Another try: `kubectl --kubeconfig kubeconfig.yaml --namespace django port-forward $(kubectl --kubeconfig kubeconfig.yaml --namespace django get pod --output jsonpath='{.items[0].metadata.name}') 8080:8000`
            - ✅ Then access browser at `localhost:8000` --> `http://localhost:8080/django-health-check/` succeed!
            - When finish you can just CTRL + C to close the connection.
    1. ❎ Note: how to handle other secrets - database, etc.
1. ✅ How to setup Helm? We'll look at another [DO doc](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nginx-ingress-on-digitalocean-kubernetes-using-helm) this time!
    - Follow SO answer, support by Terraform official doc, Try to setup external-dns. Keyword = helm, external-dns, aws route53
        - ✅ Test
        - Concerns: can domain be created in aws route53? Shouldn't we need [IAM or service account for aws](https://github.com/cloudposse/terraform-aws-kops-external-dns)? Or helm will do for us?
        - Try to setup k8 ingress resource
            - ✅ Cannot get it work after setting exactly as SO asnwer.
            - Options:
                - ✅ Keep trying to debug current solution.
                    - ✅ Seems like firewall is not applying on k8 cluster
                        - ✅🎉 Manually edit in DO UI, allow all IPv4, it worked! Can show page now!
                        - ✅ We can figure out a way to fix firewall in Terraform, a [workaround here](https://github.com/terraform-providers/terraform-provider-digitalocean/issues/188).
                        - A [better solution using tags on node pools!](https://dev.to/mstrsobserver/simple-kubernetes-setup-with-traefik-2-0-0-and-dok8s-38ep)
                            - But still the k8 cluster will create its own firewall.
                            - ✅ But seems like it will accumulate another firewalls' rule? [See comments below](https://www.digitalocean.com/community/questions/how-to-customize-firewall-rules-for-managed-kubernetes-service). Needs testing if ading our custom one makes cluster accessible at 80. --> Yes! After we add our firewall & new rules, we can access now! (While showing 503 though so we're not there yet but close)
                    - ✅ Shows 503, server temp unavailable.
                        - Check namespace - ingress shuold be the same as service?
                            - ✅ Problems - no published port? Try to undo namespace; cluster tag undo - apply tags on node pool AS WELL AS cluster.
                                - Undo: undo cluster node pool tag, undo ingress namespace (leave firewall issue at this point)
                                - Fix: remove `publishService.enabled` in daemonset
                                - Fix: in `domainFilters` should be `shaungc.com` instead of `shaungc.com.`
                            - Fixed! Now redo:
                                - ✅ redo cluster node pool tags.
                                - ➡️ Firewall use `source_tags` instead of allow all?
                                - ✅ No ingress exposed IP. Undo: change node pool tags to just cluster tags.
                                    - ✅ Actually...it's working. Just have to open firewall.
                                - [requires fresh new apply to test] DO's `tags` and `local_file` conflict issue. Use `local-exec` instead?
                                    - ✅ Try the [replied code](https://github.com/terraform-providers/terraform-provider-digitalocean/issues/234#issuecomment-493375811).
                                    - ✅ Did the trick. Since `local_file` can't do, but other things still may work. Doing `local-exec` instead works well.
                                -  Redo ingress namespace
                                    - ✅🎉 Did the trick! So **ingress resource has to be in same namespace w/ service**. 503 solved.
                        - [See how others debug 503](https://github.com/kubernetes/ingress-nginx/issues/3590).
                    - Anything we missed?
                - ❎ Let's try LB instead. It might cost money, but we are so frustrated that we can only try this.
        - ✅ Test if you can access by shaungc domain name! --> Yes.
1. 🎉 Modify nginx conf, so that `/static/` can be redirected to s3 buckets.
    - Keywords: forward, rewrite, annotation
    - Ideas
        - Diff: volume mount, so conf can work? --> it uses k8 deamonset instead of helm...
        - "kubernetes_config_map": 
            - How to properly mount nginx.conf?
            - 🛑 How to connect configmap to ingress resource/controller? --> seems like this is not a common use together.
        - 🎉 Try just annotation, do rewrite ..?
        - Use [Ingress + S3!](https://liet.me/2019/06/26/kubernetes-nginx-ingress-and-s3-bucket/).
            - 🎉 Done: static asset service
            - 🎉 Done: Ingress for redirecting to static asset service
            - Learn more about [nginx rewrite](https://kubernetes.github.io/ingress-nginx/examples/rewrite/).
1. How to let our deployed site use `shaungc.com`?
    1. ✅ Destroy
    1. ❎ Build again in PANW
        - Got error on `kubernetes_namespace` and `"kubernetes_service_account" "tiller"`: `x509: certificate signed by unknown authority`.
        - This error might be solve once we setup CI/CD, and terraform can be executed in cloud?
    1. Check how to include custom txt for `shaungc.com` for google verification.
        - [Seems like there's some issue](https://github.com/kubernetes-incubator/external-dns/issues/449) to preserve existing TXT, they can have only one TXT record. We will give up this record then.
1. ➡️  Laptop migration - from our 15 inch to panw. This is for repair also.
    - The system also needs to be backup as well.
1. Separate terraform to a indpendent repo? To reflect its role, persistent across different app.
1. ️🔥🔥 (CI/CD) Configuring CircleCI
    - Watch out secrets
        - ✅ For static  credentials, have them in circleci's UI
        - 🔥 For dynamic credentials, try to generate them in circleci yaml
    - Watch out how to run terraform
    - Follow the [DO post](https://www.digitalocean.com/community/tutorials/how-to-automate-deployments-to-digitalocean-kubernetes-with-circleci) and go through the steps completing CI/CD.
    - ➡️ Problems w/ CI/CD and terraform, because running terraform requires local artifacts like tfstate. It requires a cloud persistent storage for terraform to run in, or at least retrieve those state files on some cloud.
        - We will solve this later. Keyword: [Remote State Management](https://www.hashicorp.com/blog/introducing-terraform-cloud-remote-state-management)
        - 🔥 For now, we'll just use circle-ci to build image. Once build success, we manually run terraform script to update image & k8 deployment.
            - ✅ Update image via circleci
            - ❌ Update deploy in terraform
                - Access log
                    - First get the pod name `kubectl --kubeconfig kubeconfig.yaml get pod -n cicd-django`
                    - Then get the log `kubectl --kubeconfig kubeconfig.yaml logs <pod name here> -n cicd-django`
                    - Or you can just `kubectl --kubeconfig kubeconfig.yaml logs $(kubectl --kubeconfig kubeconfig.yaml get pod -n cicd-django | grep -E 'django-deployment' | awk '{print $1}') -n cicd-django`
                - Seems like cannot get env variable. Seems like since circie ci uses github repo to build docker image, the credential files are no longer there.
                - Where shuold env var present? At runtime it's in K8, managed by terraform
                    - Search keywords = Vault, secret, terraform, kubernetes
                    - We should create our own secret management registry
                        - 🔥 Use a flat structure, becuase terraform does not support nested much.
1. ➡️ (K8) Update deployment on K8 cluster
1. ➡️ Keep an eye on cert-manager thing
1. Secret management
---

