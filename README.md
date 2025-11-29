# GitOps Deployment with ArgoCD — sample-app

This project demonstrates a complete GitOps workflow using ArgoCD to continuously deploy a Kubernetes application (sample-app) across development and production environments.
It includes installation, repository structure, ArgoCD app definitions, and automated synchronization.

📌 Project Overview

Goal:
Deploy a Kubernetes application using GitOps principles, where Git is the single source of truth and ArgoCD automatically manages cluster state.

### Key Components:

- Kubernetes Cluster (local or cloud)

- ArgoCD GitOps controller

- GitHub repository containing Kubernetes manifests

- SSH integration between ArgoCD and GitHub

- Dev & Prod environment separation (k8s/dev & k8s/prod)

- Automated ArgoCD sync
---


# 📁 Repository Structure
.
├── README.md
├── app-definition.yaml
├── k8s
│   ├── dev
│   │   └── deployment.yaml
│   └── prod
│       └── deployment.yaml
└── img/
    └── ...screenshots


- k8s/dev/ — manifests for the development environment

- k8s/prod/ — manifests for the production environment

- app-definition.yaml — GitOps application 

- img/ — project screenshots (UI, deployments, logs, etc.)

---


# 🚀 Technologies Used

Component	     Purpose

ArgoCD	      GitOps operator that continuously    syncs apps

Kubernetes	   Deployment platform

Git	    Version control and GitOps source of truth

GitHub SSH Keys	   Authentication for private repositories


### 🛠️ 1. Install ArgoCD

kubectl create namespace argocd

kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml


Verify:

kubectl get pods -n argocd

### 🧩 2. Expose ArgoCD UI (Port Forward)

kubectl port-forward svc/argocd-server -n argocd 8081:443


Access UI:

https://localhost:8081

### 🔑 3. Retrieve ArgoCD Admin Password

kubectl -n argocd get secret

 argocd-initial-admin-secret \

  -o jsonpath="{.data.password}" | base64 -d



### 🔐 4. Generate SSH Key for GitHub Access

ssh-keygen -t rsa -b 4096 -C "argocd" -f ~/.ssh/argo_id_rsa


Add the public key (argo_id_rsa.pub) to GitHub →
Repo Settings → Deploy Keys → Add deploy key → Allow write access

Add key to ArgoCD secret:

kubectl -n argocd create secret generic repo-creds \
  --from-file=sshPrivateKey=~/.ssh/argo_id_rsa

### 🧪 5. Deploy sample-app (Development Environment)

- Create namespace

kubectl create namespace sample-namespace

- Create ArgoCD App

argocd app create sample-app \
  --repo git@github.com:olanipekun23/sample-app.git \
  --path k8s/dev \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace sample-namespace \
  --sync-policy automated \
  --insecure

- Sync the application

argocd app sync sample-app

- Verify resources

kubectl get all -n sample-namespace

### 🧳 6. Deploy sample-app (Production Environment)

- Create namespace

kubectl create namespace sample-namespace-prod

- Create ArgoCD App

argocd app create sample-app-prod \
  --repo git@github.com:olanipekun23/sample-app.git \
  --path k8s/prod \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace sample-namespace-prod \
  --sync-policy automated \
  --insecure

- Sync the application

argocd app sync sample-app-prod

- Verify resources

kubectl get all -n sample-namespace-prod

### 🟢 7. GitOps Workflow Explanation

🔁 Automatic Sync

ArgoCD watches the Git repo and:

- Detects any changes in k8s/dev or k8s/prod

- Compares with live cluster state

- Automatically deploys updates

🔒 Secure GitOps

By using SSH deploy keys:

- Commits drive deployment

- No manual kubectl apply

- Fully controlled from GitHub

📸 Screenshots

All screenshots from the UI and workflows are available under:

img/

## PROJECT STEPS

1. Project Directory

![proj DIR](image.png)

2. Project Repository Structure

![repo structure](image-1.png)

3. Application defination.yaml

![app-defination.yaml](image-3.png)

4. Minikube start and kubectl get nodes

![minikube start& kubectkget](image-4.png)

5. ArgoCD installation and manifest

![Argocd installation](image-5.png)

6. Kubectl get pods to verify if pods are ready and running

![kubectl get pods](image-6.png)

7. port forwarding

![port-forward](image-7.png)

8. ArgoCD Console

![console](image-8.png)

9. k8s/dev deplotment.yaml file

![k8s/dev deployment.yaml](image-9.png)

10. Dev DIR

![DIR](image-10.png)

11. Deployment.yaml k8s/prod file

![deployment.yaml](image-11.png)

12. Prod DIR

![prod dir](image-12.png)

13. kubrctl apply -f app-defination.yaml

![kubectl apply -f](image-13.png)

14. application status

![app status](image-14.png)

15. app created but not sync 

![app created](image-15.png)

16. git repository add . commit and push

![repo add](image-16.png)

17. git push to origin main and git remote add origin

![git push](image-17.png)

18. Deploy key creation for Github repository

![deploy key](image-18.png)

19. Key Generation

![keygen](image-19.png)

20. Public key generated

![public key](image-20.png)

21. Deploy key created

![key created](image-21.png)

22. Application previous status

![app previous status](image-22.png)

23. Application sync and healthy after adding the git deploy key

![app sync & healthy](image-23.png)

24. sample app Ready

![sample-app](image-24.png)

25. Kubectl get all -n sample namespace
verification

![kubectl get](image-25.png)

26. kubectl create namespace prod

![kubectl create namespace](image-26.png)

27. Admin login

![login](image-27.png)

28. creating sample app-prod using kubectl

![sample app-prod](image-28.png)

29. app created

![app created](image-29.png)

30. app status

![app status](image-30.png)

31. kubectl get all -n sample app-prod namespace

![namespace](image-31.png)

32. sample app- prod working and healthy

![sample app-prod](image-32.png)

33. app details

![app details](image-34.png)

---


## 🎯 Project Status

✔ ArgoCD installed and accessible

✔ SSH deploy key configured

✔ Dev environment deployed (sample-app)

✔ Prod environment deployed (sample-app-prod)

✔ ArgoCD UI and![alt text](image-2.png) CLI working

✔ Automatic sync enabled for both apps

- The project is complete and fully operational.
