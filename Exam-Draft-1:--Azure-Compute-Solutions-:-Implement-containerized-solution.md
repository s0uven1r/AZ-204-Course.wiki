# Implement containerized solution

## Topics to Cover for Exam:
* 1. Create and manage container images for solutions  
* 2. Publish an image to Azure Container Registry  
* 3. Run containers by using Azure Container Instances  
* 4. Create solutions by using Azure Container Apps  

### 1. Create and manage container images for solutions
* **Container Image:**  
      A blueprint — it defines what the container will look like when it runs. It has code, runtime, libraries, environment variables, and configuration files.

* **Container:**  
      A running instance of that image — like a live app created from the blueprint. Run multiple containers from the same image.

* **Dockerfile:**  
      A Dockerfile is a text file with instructions to build an image. [Dockerfile example](https://github.com/dotnet/dotnet-docker/blob/main/samples/aspnetapp/Dockerfile)

* **Create container Image:**  
   - Build the container image (locally using Docker)  
       - Example: `docker build -t myapp:latest`  
   - Push the image to Azure Container Registry (ACR) or Docker Hub.  
       - Example: `az acr build` or `docker push`  
   - Deploy/Run container from image (... covered in next topics)

### 2. Publish an image to Azure Container Registry (ACR)

* **ACR:** a private registry for storing container images

* **Tiers:**  
    - **Basic:** Low-cost option, small workloads, limited storage (**10 GB included**)  
    - **Standard:** Common for production, **100 GB**, more throughput than Basic, **supports geo-replication (not included by default; you pay for it)**  
    - **Premium:** Advanced features, **500 GB**, **Geo-replication (included)**, content trust for image tag signing, and private link with private endpoints to restrict access to the registry

* **Features:**  
    - Encryption-at-rest  
    - Azure Container Registry (ACR) tasks  
         - Quick task — Build and push  
         - Automatically triggered tasks — triggers on source code, base image, schedule  
         - Multi-step tasks — defined in a [YAML file](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-reference-yaml)

* **CLI Commands:**  
   1. Create a basic container registry  
       ```bash
       az acr create --resource-group myResourceGroup \
       --name myContainerRegistry --sku Basic
       ```
   2. Build and push  
       ```bash
       az acr build --image sample/hello-world:v1 \
       --registry myContainerRegistry \
       --file Dockerfile
       ```
   3. Run  
       ```bash
       az acr run --registry myContainerRegistry \
       --cmd '$Registry/sample/hello-world:v1' /dev/null
       ```
