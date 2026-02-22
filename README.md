# CST8915-lab4



**Student Name**: Bryan Edler  
**Student ID**: 041016930  
**Course**: CST8915 Full-stack Cloud-native Development  
**Semester**: Winter 2026  



## Demo Video

🎥 [Watch Demo Video](https://youtu.be/SDxVe631E9Y)

---

## Reflection Questions

## Answers

### What are the main differences between a Docker image and a Docker container?
A Docker image is a read-only template containing instructions for creating a container - essentially a snapshot of an application and its environment. A Docker container is a runnable instance of that image, with its own isolated filesystem, network, and process space. The image is the blueprint, while the container is the running house built from that blueprint.

### Explain how Docker's layered architecture improves efficiency.
Docker's layered architecture allows multiple images to share common layers, significantly reducing storage space and bandwidth usage. Each instruction in a Dockerfile creates a new layer, and these layers are cached and reused across different images. When downloading or building images, only new or changed layers need to be transferred, making deployments faster and more efficient.

### Why does each container get its own writable layer?
Each container gets its own writable layer to maintain isolation and enable stateful operations while preserving the underlying image's integrity. This copy-on-write mechanism allows multiple containers to share the same base image layers but have their own unique filesystem changes. If a container modifies a file, it writes to its own writable layer, leaving the original image layers untouched and reusable by other containers.

### What are the benefits of using Docker Compose over running containers individually?
Docker Compose simplifies multi-container applications by defining all services, networks, and volumes in a single YAML file. This enables one-command deployment of entire application stacks, ensures consistent configuration across environments, and manages inter-container dependencies automatically. It's particularly valuable for development environments where you need to run complex applications with multiple interconnected services like databases, message queues, and web servers.



