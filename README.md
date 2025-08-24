# Learning Kubernetes Services  

![Kubernetes](https://img.shields.io/badge/Kubernetes-326ce5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Minikube](https://img.shields.io/badge/Minikube-FFCB2B?style=for-the-badge&logo=kubernetes&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)


---

````markdown
# Kubernetes Services – Learning by Deploying a Django App

This repository documents the process of learning **Kubernetes Services** by deploying a simple Django-based Python application.  
We will go step by step: building a Docker image, creating a Kubernetes Deployment, and finally exposing it to the outside world using a **NodePort Service**.

---

## 📂 Repository Structure

Inside this repo, the main folder of interest is:

```bash
cd python-web-app
````

Here we have:

* **`devops/`** → The Django application code.
* **`requirements.txt`** → Dependencies for the application.
* **`Dockerfile`** → Instructions for building the application’s Docker image.

---

## 🐳 Step 1: Build the Docker Image

Our application is containerized using Docker. The provided Dockerfile is quite simple:

* Uses **Ubuntu** as the base image.
* Copies dependencies (`requirements.txt`) and the Django app (`devops/`) into `/app`.
* Installs Python3, pip, and sets up a virtual environment.
* Installs required dependencies.
* Exposes **port 8000**, and runs Django with `python manage.py runserver`.

👉 We don’t need to pass extra commands when running the container because the **entrypoint and CMD are already defined**. The container will self-execute on startup.

To build the image:

```bash
docker build -t arnablogs/python-sample-app-demo:v1 .
```

---

## 🚀 Step 2: Push Image to Docker Hub

**Important:** Kubernetes cannot use images from your local machine. It always pulls images from a container registry (like Docker Hub).

So before creating the Deployment, push the image:

```bash
docker push arnablogs/python-sample-app-demo:v1
```

---

## 📦 Step 3: Create a Deployment

Now let’s deploy this image into our Kubernetes cluster using a **Deployment**.

A few important points about the YAML file:

* **Name:** `sample-python-app`
* **Replicas:** 2 (so two pods are created)
* **Labels:** We assign `app: sample-python-app`.

  * This is **very important** because both the Deployment and Service will use this label.
  * If the label in the Service doesn’t match, Kubernetes won’t know which pods to forward traffic to.
* **Selector:** The Deployment uses the selector to manage pods with this label.
* **Container name:** `python-app`
* **Image:** `arnablogs/python-sample-app-demo:v1`
* **Port:** `8000` (from the Dockerfile).

**deployment.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-python-app
  labels:
    app: sample-python-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: sample-python-app
  template:
    metadata:
      labels:
        app: sample-python-app
    spec:
      containers:
      - name: python-app
        image: arnablogs/python-sample-app-demo:v1
        ports:
        - containerPort: 8000
```

Apply the deployment:

```bash
kubectl apply -f deployment.yaml
```

Check if the pods are running:

```bash
kubectl get pods -o wide
```

---

## 🔍 Step 4: Test Inside the Cluster

At this point, our pods are running but not yet accessible outside the cluster.

To test internally:

1. SSH into the Minikube cluster:

   ```bash
   minikube ssh
   ```

2. Use `curl` with the pod’s IP address:

   ```bash
   curl -L http://<pod-ip>:8000/demo
   ```

   * The `-L` flag is used because Django often redirects URLs (for example, `/demo` → `/demo/`). Without `-L`, the request might fail.

👉 This works **only inside the cluster**, because pods are attached to the **cluster network**.

If your customers are internal (within the cluster), this is fine. But for **external users**, we need a Service.

---

## 🌐 Step 5: Create a Service

We’ll create a **NodePort Service** to expose our app outside the cluster.

Key points:

* **Service name:** `python-django-app-service`
* **Selector:** Must match the pod label (`app: sample-python-app`).
* **TargetPort:** 8000 (the app runs on this port inside the container).
* **Port:** 80 (the Service’s internal port).
* **NodePort:** 30007 (maps external traffic into the cluster).

**service.yaml**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: python-django-app-service
spec:
  type: NodePort
  selector:
    app: sample-python-app
  ports:
    - port: 80
      targetPort: 8000
      nodePort: 30007
```

Apply the service:

```bash
kubectl apply -f service.yaml
```

---

## 🔑 Step 6: Access the Application

There are several ways to access the app now:

### 1. Using ClusterIP (inside cluster only)

```bash
curl -L http://<cluster-ip>:80/demo
```

### 2. Using NodePort

Find Minikube’s IP:

```bash
minikube ip
```

Then:

```bash
curl -L http://<minikube-ip>:30007/demo
```

### 3. Using Port Forwarding (works best with Minikube)

```bash
kubectl port-forward svc/python-django-app-service 8000:80
```

Now open:

```
http://localhost:8000/demo
```

✅ You should see the expected Django page.

---

## 🐞 Errors I Encountered & Fixes

### ❌ Error 1: Pods stuck in `0/2 READY` with `ImagePullBackOff`

* Ran `kubectl get deploy` → showed `0/2 ready`.
* Checked with `kubectl get pods` → status was **ImagePullBackOff**.
* `kubectl describe pod <pod-id>` showed image pull errors.

**Cause:** Forgot to push the image to Docker Hub.

**Fix:**

```bash
docker push arnablogs/python-sample-app-demo:v1
kubectl delete deploy sample-python-app
kubectl apply -f deployment.yaml
```

Pods started successfully.

---

### ❌ Error 2: NodePort not accessible from browser

* Tried:

  ```bash
  curl -L http://<minikube-ip>:30007/demo
  ```

  → Failed.

**Cause:** Minikube runs inside a **virtualized environment**, so direct NodePort access sometimes isn’t available.

**Fix:** Used port forwarding:

```bash
kubectl port-forward svc/python-django-app-service 8000:80
```

Then accessed:

```
http://localhost:8000/demo
```

---

## 🎯 Key Takeaways

* Always **push your image to Docker Hub** (or another registry) before deploying.
* **Labels and selectors** are critical — they link Services to the correct pods.
* Pods have only **cluster networking**, so Services are required for external access.
* **NodePort** exposes services externally, but in Minikube, **port forwarding** is often more reliable.
* The `-L` flag in `curl` is useful when apps (like Django) return redirects.

---
