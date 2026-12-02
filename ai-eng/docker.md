# Docker for AI 

**Docker Container** share the host OS kernel while VMs run their own full OS. It isolates at the process level, making them start in second. **Virtual Machine** run a complete guest OS with its own kernel, requiring more resources and slower startup.

**Dockerfile** contains sequential instructions (FROM, RUN, COPY, etc) that Docker execute to build an image. Each instruction creates a cached layer.

**Docker** wraps the code, runtime, libraries and system tools into an isolated unit called a container. Think of it as a lightweight virtual machine, except it shared the host OS kernel instead of running its own, so it starts in seconds instead of minutes.


## Why AI project need Docker more than host

1. GPU driver are fragile. CUDA 12.4 code does not run on CUDA 11.8. Docker isolates the CUDA toolkit inside the container while sharing the host GPU driver through the NVIDIA Container Toolkit.

2. Model weights are large. A 7B parameter model is 14 GB in fp16. You do not want to re-download it every time you rebuild. Docker volumes let you mount a models directory from the host. 

3. Multi-service architectures are common. A real AI application is not just a Python script. It is an inference server, a vector database for RAG, maybe a web frontend. Docker Compose orchesterated all of these with on command.

**Image** a read-only template. the recipe. built from a Dockerfile

**Container** a running instance of an image, the kitchen

**Dockerfile** Instructions to build an image, layer by layer

**Volume** persistent storage that survives container restarts

**docker-compose** a tool for defining multi-container applications in YAML

Dev Container
  Full toolkit. Editor support. Jupyter. Debugging tools.
  Used during development and experimentation.

Training Container
  Minimal. Just the training script and dependencies.
  Runs on GPU clusters. No editor, no Jupyter.

Inference Container
  Optimized for serving. Small image. Fast cold start.
  Runs behind a load balancer in production.

![Docker layers and run](./img/docker-run.png)

Each Dockerfile instruction adds a read-only layer: CUDA base, Python, torch, then your code on top. The finished image is the whole stack frozen, so docker tun produces the same container on laptop and on a rented GPU box, and the works-on-my-machine failure mode disappears with it.

## Steps to Set it up 

1. **Choose the Base Image**
| Goal | Base image |
| --- | --- |
| Full CUDA + compilers | nvidia/cuda:12.4.1-devel-ubuntu22.04 |
| CUDA runtime only | nvidia/cuda:12.4.1-runtime-ubuntu22.04 |
| PyTorch already installed | pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime |
| Lightweight CPU only | python:3.12-slim |

2. **Writing the Dockerfile**

`Dockerfile` -> create it with this file name. 

```Dockerfile
FROM --platform=linux/amd64 nvidia/cuda:12.4.1-devel-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    git curl build-essential \
    && rm -rf /var/lib/apt/lists/*

# ... install Python, pip, PyTorch, etc. (as in the course)

WORKDIR /workspace
EXPOSE 8888
CMD ["python"]
```

3. **Build the image**

```bash 
# -t [image_name]
# giving the image a name
# . building the context in current folder
docker build -t [image_name]
```

4. **Run / deploy the container**
```bash
# Basic run
docker ruin --rm -it [image_name]

# This useful for Jupyter 
docker run --rm -it \
  -v $(pwd):/workspace \
  -p 8888:8888 \
  [image_name]
```

5. **Use it**
with bash

## Volumne mounts for data and models

**A volume mount** connects a folder on the Mac to a folder inside the container. Files stay on my computer even after the container stops or is deleted. 

**Model weights and datasets are large** <- for the AI model to use. Without a volume, anything downloaded inside the container disappears when the container exits. With vol, the files live on the computer and are just "seen" by the container. 

```bash
# create the folders on the machine
mkdir -p ~/models ~/datasets

# run the container
# creating the mount with -v vol 
docker run --rm -it \
  -v $(pwd):/workspace \
  -v ~/models:/models \
  -v ~/datasets:/data \
  ai-dev bash

# anything put in /workspace appears in the current computer folder
# anything put in /models appears in ~/models on the computer
# as well as /datasets -> ~/datasets
```

## Docker Compose for multi-service AI apps 

**Docker Compose** lets you start multiple containers with one command and makes them able to talk to each other by name

That is for the different programs with diff jobs.

Cont 1: change it often with new packages, new code. it is the development environment.

Cont 2: it is ready-made service. rarely change it. it has own storage, port, lifecycle.

**Why not putting tgt?**
- diff update cycles -> rebuild the AI image when adding a Python package, do not want to rebuild the database every time.
- independent scaling -> later you might run multiple AI works but only one database 
- cleaner isolation -> the database keeps its data even if you delete and recreate the AI container
- standard practices -> real AI apps are usually multi-service (model server + vector DB + API + frontend). Compose is how you run them together.

**Ex:** `ai-env` does the thinking and embedding. `qdrant` stores and searches the vectors. They talk over the Docker network so RAG app work.

```bash 
# start the Compose
# run it, auto search the yml files
# it creates a shared network automatically
docker compose up -d 

# to stops
docker compose down
```

## Useful Docker command

```bash
# List running containers
docker ps

# List all images and their sizes
docker images

# Remove unused images (reclaim disk space)
docker system prune -a

# Check GPU usage inside a running container
docker exec -it <container_id> nvidia-smi

# Copy a file from container to host
docker cp <container_id>:/workspace/results.csv ./results.csv

# View container logs
docker logs -f <container_id>
```

**With volume** everything inside a container is lost when it stops. Volume mounts map host dir into the container, so model weights n datasets survive rebuilds.

**NVIDIA Container Toolkits** is a runtime hook that exposes host GPUs to container. The CUSA toolkits lives inside the container, but the GPU drivers is shared from the host.


