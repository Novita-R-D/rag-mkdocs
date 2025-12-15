make another new notebook to use ragflow, but for apple silicon i want to have both options of using gemini flash through api and local models like docling and else of whatever needed, be careful here and follow this guide very carefully. plan caredully and consult docs and understand first:
--
official guide:
Build RAGFlow Docker image
A guide explaining how to build a RAGFlow Docker image from its source code. By following this guide, you'll be able to create a local Docker image that can be used for development, debugging, or testing purposes.

Target Audience
Developers who have added new features or modified the existing code and require a Docker image to view and debug their changes.
Developers seeking to build a RAGFlow Docker image for an ARM64 platform.
Testers aiming to explore the latest features of RAGFlow in a Docker image.
Prerequisites
CPU ≥ 4 cores
RAM ≥ 16 GB
Disk ≥ 50 GB
Docker ≥ 24.0.0 & Docker Compose ≥ v2.26.1
Build a Docker image
Build a Docker image without embedding models
Build a Docker image including embedding models
This image is approximately 2 GB in size and relies on external LLM and embedding services.

IMPORTANT
While we also test RAGFlow on ARM64 platforms, we do not maintain RAGFlow Docker images for ARM. However, you can build an image yourself on a linux/arm64 or darwin/arm64 host machine as well.
For ARM64 platforms, please upgrade the xgboost version in pyproject.toml to 1.6.0 and ensure unixODBC is properly installed.
git clone https://github.com/infiniflow/ragflow.git
cd ragflow/
uv run download_deps.py
docker build -f Dockerfile.deps -t infiniflow/ragflow_deps .
docker build -f Dockerfile -t infiniflow/ragflow:nightly .

Launch a RAGFlow Service from Docker for MacOS
After building the infiniflow/ragflow:nightly image, you are ready to launch a fully-functional RAGFlow service with all the required components, such as Elasticsearch, MySQL, MinIO, Redis, and more.

Example: Apple M2 Pro (Sequoia)
Edit Docker Compose Configuration
Open the docker/.env file. Find the RAGFLOW_IMAGE setting and change the image reference from infiniflow/ragflow:v0.21.1 to infiniflow/ragflow:nightly to use the pre-built image.

Launch the Service
cd docker
$ docker compose -f docker-compose-macos.yml up -d

Access the RAGFlow Service
Once the setup is complete, open your web browser and navigate to http://127.0.0.1 or your server's <IP_ADDRESS>; (the default port is <PORT> = 80). You will be directed to the RAGFlow welcome page. Enjoy!🍻

--
guide 2


In this comprehensive guide, I’ll walk you through my experience deploying RAGFlow — an open-source Retrieval-Augmented Generation engine — on Apple Silicon, including how I overcame a critical Elasticsearch compatibility issue.

Press enter or click to view image in full size

Introduction
When Apple introduced their Silicon chips, they dramatically improved performance and battery efficiency for Mac users. However, this architectural shift from Intel’s x86_64 to ARM64 created significant challenges for developers working with containerized applications, particularly those that haven’t been fully optimized for ARM architecture.

I recently embarked on setting up RAGFlow, a powerful open-source RAG (Retrieval-Augmented Generation) engine, on my MacBook Pro with an M4 Pro chip. What started as a straightforward deployment turned into a detective story of troubleshooting container compatibility issues. The main culprit? Elasticsearch running in Docker on Apple Silicon.

In this article, I’ll share:

What RAGFlow is and why you might want to use it
How to build a custom RAGFlow Docker image with embedded models
The exact steps to fix the critical Elasticsearch SIGILL error on Apple Silicon
Performance considerations and tips for running x86_64 containers on ARM64
Let’s dive in.

What is RAGFlow?
Before we get into the technical details, let’s quickly cover what RAGFlow is and why it’s worth your attention.

RAGFlow is a comprehensive open-source Retrieval-Augmented Generation system that provides an end-to-end solution for building RAG applications. It includes:

Document Processing Engine (DeepDoc): Intelligently understands and chunks documents
Vector Database Integration: Stores document embeddings (using Elasticsearch or Infinity)
LLM Connectors: Seamlessly interfaces with various LLM providers
Web UI: A user-friendly interface for document management and querying
API Server: Backend services for integration with other applications
If you’re building applications that need to query or search through large collections of documents using natural language, RAGFlow provides a powerful foundation that’s fully customizable.

Why I chose RAGFlow: The combination of a comprehensive feature set, active development, and open-source nature made it perfect for my document-heavy AI applications.

Prerequisites
Before we begin, make sure you have:

A Mac with Apple Silicon (M1, M2, M3, or M4 series)
Docker Desktop installed and configured with at least 16GB RAM
Git installed
Terminal comfort and basic Docker knowledge
10GB+ free disk space for Docker images and dependencies
A stable internet connection (for downloading models)
Part 1: Building a Custom RAGFlow Docker Image
RAGFlow offers pre-built Docker images, but I decided to build a custom image to include all the embedding models I needed. Here’s how you can do the same.

1. Clone the Repository
First, let’s get the RAGFlow source code:

# Create a project directory
mkdir -p ~/Projects/ragflow
cd ~/Projects/ragflow
# Clone the repository
git clone https://github.com/infiniflow/ragflow.git
cd ragflow
2. Understanding Docker Image Options
RAGFlow offers two main image variants:

Slim Image (~1GB): Doesn’t include embedding models, which you’ll need to download later
Full Image (~7.5GB): Includes all necessary embedding models
Since I wanted the system to work out-of-the-box with all embedding capabilities, I chose to build the full image.

3. The Critical Platform Flag
Here’s where our Apple Silicon journey begins in earnest. When building Docker images on Apple Silicon, one flag becomes crucial: ` — platform linux/amd64`.

# Build a custom image with embedded models
docker build --platform linux/amd64 -f Dockerfile -t infiniflow/ragflow:custom-full . 
# Note: The platform flag is essential! Without it, Docker would build an ARM64 image that would be incompatible with some of RAGFlow’s dependencies.
This build process takes time — around 30–60 minutes depending on your internet speed and Mac specs. The system downloads large language models from HuggingFace, so patience is required.

What’s happening behind the scenes is fascinating: Docker is creating an x86_64 container that will run through Rosetta 2 translation on your ARM64 Mac. There’s a performance penalty for this emulation, but the M-series chips are powerful enough that it’s generally not noticeable for most workloads.

Part 2: Setting Up Your Environment
With our custom image built, it’s time to configure the deployment environment.

1. Configuring Environment Variables
Navigate to the docker directory and open the `.env` file:

cd ~/Projects/ragflow/ragflow/docker
nano .env
Make these critical changes:

# Set the RAGFlow Docker image to your custom image
RAGFLOW_IMAGE=infiniflow/ragflow:custom-full
# Enable MacOS optimizations - crucial for Apple Silicon
MACOS=1
# Set the document engine (elasticsearch is default)
DOC_ENGINE=elasticsearch
# Configure the HTTP port
SVR_HTTP_PORT=9380
# Enable user registration
REGISTER_ENABLED=1
The `MACOS=1` setting is particularly important as it enables optimizations specific to macOS environments.

2. LLM Provider Configuration
I wanted to use OpenAI with my deployment, so I configured the LLM provider:

# Edit the configuration template
nano service_conf.yaml.template
Under the `llm` section, I added my OpenAI API key:

llm:
 providers:
 openai:
 enable: true
 api_key: "your-api-key-here"
 model: "gpt-4o"
 temperature: 0.1
 # Other settings…
You can configure other providers like Anthropic Claude, Cohere, or local models depending on your needs.

Part 3: The Elasticsearch Challenge on Apple Silicon
With everything configured, I excitedly ran `docker compose -f docker-compose.yml up -d` and… hit my first major roadblock.

The Elasticsearch container kept crashing with a cryptic error:

# A fatal error has been detected by the Java Runtime Environment:
# SIGILL (0x4) at pc=0x0000ffff73f3fb1c, pid=8, tid=17
# Java VM: OpenJDK 64-Bit Server VM (21.0.1+12–29, mixed mode, sharing, tiered, compressed oops, compressed class ptrs, serial gc, linux-aarch64)
# Problematic frame:
# java.lang.System.registerNatives()V+0 java.base@21.0.1
Understanding the SIGILL Error
After several hours of debugging, I realized what was happening:

I had built the main RAGFlow container with the ` — platform linux/amd64` flag
The main container specified `platform: linux/amd64` in the docker-compose.yml
But the Elasticsearch service had no platform specification
The result? Docker was trying to run an x86_64 Elasticsearch container but was somehow using an ARM64 JVM within it, causing instruction set incompatibility and the SIGILL (Illegal Instruction) error.

The Catch-22: The JVM was reporting itself as “linux-aarch64” (ARM64) but was trying to run in an x86_64 container context. This architecture mismatch was causing instructions to fail.

The Simple Fix
The solution turned out to be surprisingly simple. I needed to explicitly set the platform for the Elasticsearch service in the `docker-compose-base.yml` file:

# Edit the docker-compose-base.yml file
nano docker-compose-base.yml
I added the platform directive to the Elasticsearch service:

services:
 es01:
 platform: linux/amd64 # This line fixes the issue
 container_name: ragflow-es-01
 profiles:
 - elasticsearch
 # … rest of configuration
This single line ensures that Docker maintains consistent architecture emulation across all services.

Restarting with the Fix
After making this change, I restarted the stack:

docker compose -f docker-compose.yml down
docker compose -f docker-compose.yml up -d
And voilà! All containers started successfully. The Elasticsearch error was gone, and I could finally access the RAGFlow web interface at http://localhost.

Part 4: Testing and Optimization
With RAGFlow successfully deployed, I ran through some basic tests:

1. Created a new account through the registration system
2. Set up a knowledge base and uploaded various document types (PDFs, DOCXs, TXTs)
3. Tested queries to verify both retrieval and generation worked correctly

Performance Considerations
Running x86_64 containers on ARM64 via emulation does incur a performance penalty, but I was pleasantly surprised by how well it performed on the M4 Pro. Some observations:

Document indexing was slightly slower than it would be on native x86_64
Vector search remained impressively fast
The overall system responsiveness was excellent
Memory usage was higher due to the emulation layer
For my development and testing purposes, this performance was more than acceptable. For production environments, however, I’d consider deploying to a cloud service with native x86_64 support or waiting for fully ARM64-compatible versions of all components.

Performance Tip: Allocate at least 16GB of RAM to Docker Desktop when running RAGFlow on Apple Silicon for smooth performance.

Troubleshooting Guide
If you’re following along and encounter issues, here are some common problems and solutions:

1. Elasticsearch Still Crashes
If Elasticsearch continues to crash after adding the platform directive:

Try using the macOS-specific compose file: `docker compose -f docker-compose-macos.yml up -d`
Switch to Infinity as your document engine by setting `DOC_ENGINE=infinity` in the `.env` file
Increase Docker Desktop’s memory allocation to at least 16GB
2. Web UI Not Accessible
If the containers are running but you can’t access the web UI:

Check container logs: `docker compose logs`
Verify port mappings: `docker ps | grep ragflow`
Try accessing via the explicit IP: http://127.0.0.1:80
3. Slow Performance
If the system feels sluggish:

Increase Docker Desktop’s CPU allocation
Reduce the number of concurrent operations
Consider using fewer or smaller embedding models
Conclusion: Bridging Architecture Gaps
Deploying RAGFlow on Apple Silicon was a journey that revealed the complexities of running x86_64 containers on ARM64 architecture. The key lesson was the importance of consistent platform specifications across all services in a Docker Compose setup.

The single-line fix — adding `platform: linux/amd64` to the Elasticsearch service — demonstrates how small configuration changes can solve complex compatibility issues. While the solution involves emulation rather than native execution, it provides a practical way to run sophisticated RAG applications on Apple Silicon Macs.

--
Docs:https://github.com/infiniflow/ragflow
https://ragflow.io/docs/dev/
https://ragflow.io/docs/dev/deploy_local_llm
https://docs.docker.com/build/building/multi-platform/
https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-with-docker