#  Implement containerized solution

## Topics to Cover for Exam:
* • Create and manage container images for solutions
* • Publish an image to Azure Container Registry
* • Run containers by using Azure Container Instances
* • Create solutions by using Azure Container Apps

### Create and manage container images for solutions
* Container Image: 
      A blueprint- it defines what the container will look like when it runs, it has code, runtime, libraries, environment variables, and configuration files.

* Container:
    A running instance of that image — like a live app created from the blueprint. Run multiple containers from the same image.

* Docker File:
   A Dockerfile is a text file with instructions to build an image. [Docker File example](https://github.com/dotnet/dotnet-docker/blob/main/samples/aspnetapp/Dockerfile)

* Create container Image:
   - Build the container image (locally using Docker)
       - Example: docker build -t myapp:latest 
   - Push the image to Azure Container Registry (ACR) or Docker Hub.
       - Example: az acr build or docker push.
   - Deploy/Run container from image (... covered in next topics)

### Publish an image to Azure Container Registry (ACR)

* ACR : a private registry for storing container images  
    - Create ACR: _az acr create_
    - Login: _az acr login_ or service principals
    - Push images: 
        `docker tag myapp myacr.azurecr.io/myapp:latest /n
         docker push myacr.azurecr.io/myapp:latest`


 