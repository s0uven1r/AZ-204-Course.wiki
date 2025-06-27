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

### 3. Run containers by using Azure Container Instance (ACI)

* **ACI** : Serverless way to run containers directly in Azure, no orchestration overhead, no VM , pay-as-you-go

* **Container Groups**: 
      - top level resource in ACI, collection of containers running on same host machine
      - containers share lifecycle, resources, local network, and storage volumes
      - a single public IP address, with one or more exposed port
* **storage**: 
      - Azure Container Instances are stateless, to persist state beyond the lifetime of the container, you must mount a volume from an external store
      - map volumes into specific paths within the individual containers in a group (e.g: azure file share, secret)
     
* *Deployment*
      - Resource Manager template:  recommended for more Azure service resources when you deploy the container instances.
      - YAML file : recommended for only container instances.
* **Authentication**:
      - If pulling images from ACR → provide registry credentials or use Managed Identity.
      - Use RBAC for secure access

* **Limits**: 
      - Good for simple, non-orchestrated workloads. 
      - No built-in auto-scaling — use Logic Apps, Functions, or scripts to trigger multiple ACI runs if needed 
      - In Azure Container Instances, a container group is immutable once deployed. You can’t add/remove containers to/from an existing group you must define all containers up front. If you need to change the group (add another image/container), you must delete and recreate the whole container group with the new definition.
      - Linux and Windows containers cannot be mixed in the same container group

* **Container restart policy**

| Value         | Behavior                                                                                                 |
| ------------- | -------------------------------------------------------------------------------------------------------- |
| **Always**    | Restart the container **whenever it stops**, even if it exits normally. (Default for long-running apps.) |
| **OnFailure** | Restart **only if the container exits with a non-zero exit code** (i.e., error).                         |
| **Never**     | **Never restart**, no matter how the container stops. Good for **one-time jobs** or batch tasks.         |


### 4. Implement Azure Container Apps

* **What is**: Azure Container Apps enables you to run microservices and containerized applications on a serverless platform that runs on top of Azure Kubernetes Service. 

* **Features** :
     - consumption-based pricing model
     - Run multiple container revisions (different version of same app)
     - Revisions are immuteable
     - Autoscale your apps based on any KEDA(Kubernetes Event-Driven Autoscaling)-supported scale trigger
     - Enable HTTPS ingress without having to manage other Azure infrastructure
     - Split traffic across multiple versions of an application
     - Run containers from any registry
     - Can scale to zero when idle
     - multiple apps can run in the same Container Apps Environment
     - **Container Apps Environment**: logical boundary; runs multiple independent containerized apps that can talk to each other but are deployed/scaled separately.

*  **Limitations**:
   - Privileged containers: Azure Container Apps can't run privileged containers. If your program attempts to run a process that requires root access, the application inside the container experiences a runtime error.
   - Operating system: Linux-based (linux/amd64) container images are required.
 

* **Authentication**:
   - The authentication and authorization middleware component is a feature of the platform that runs as a sidecar container on each replica in your application.
   -  out-of-the-box authentication with federated identity providers

* **Managing Secrets**:
   - Secrets belong to the whole Container App, not to any individual revision
   - Container Apps doesn't support Azure Key Vault integration. Instead, enable managed identity in the container app and use the Key Vault SDK in your app to access secrets.
   - updated or deleted secret : restart or deploy new revision

Clients (Browser, API Consumer, Mobile App)  
   |  
   |  HTTPS Request (DNS: appA.contoso.io / appB.contoso.io)  
   v  
┌───────────────────────────────────────────────┐  
│          Azure Container Apps Environment     │  
│  (Shared Networking, Internal Discovery)      │  
│                                               │  
│   ┌───────────────────────────────────────┐   │  
│   │   Container App A                     │   │  
│   │ ┌─────────────┐     ┌─────────────┐   │   │  
│   │ │  Ingress    │ --> │  Container   │   │   │  
│   │ │ (Public FQDN)│    │  (Runs Code) │   │   │  
│   │ └─────────────┘     │  ┌─────────┐ │   │   │  
│   │                     │  │ Secrets │ │   │   │  
│   │                     │  └─────────┘ │   │   │  
│   │                     └─────────────┘   │   │  
│   └───────────────────────────────────────┘   │  
│                                               │  
│   ┌───────────────────────────────────────┐   │  
│   │   Container App B                     │   │  
│   │ ┌─────────────┐     ┌─────────────┐   │   │  
│   │ │  Ingress    │ --> │  Container   │   │   │  
│   │ │ (Public FQDN)│    │  (Runs Code) │   │   │  
│   │ └─────────────┘     │  ┌─────────┐ │   │   │  
│   │                     │  │ Secrets │ │   │   │  
│   │                     │  └─────────┘ │   │   │  
│   │                     └─────────────┘   │   │  
│   └───────────────────────────────────────┘   │  
└───────────────────────────────────────────────┘  


* **Distributed Application Runtime (Dapr)**
      - You can enable Dapr sidecar per Container App — it runs alongside your app’s container
      - These values apply to all revisions

  - Dapr Features:
      - Service invocation: Secure HTTP/gRPC calls between Container Apps.
      - State management: Save state easily to supported stores (like Azure Cosmos DB, Redis).
      - Pub/Sub: Publish and subscribe to messages using Dapr’s pub/sub building block.
      - Bindings: Connect to external systems (like queues, databases, storage) using input/output bindings.

