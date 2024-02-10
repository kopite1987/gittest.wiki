In traditional approach, when you want to deploy an application, you will need to identify the server with appropriate resource ( CPU/Memory/Storage etc.) required by the application, then deploy the code in the server. You will also deal with the infrastructure level stuffs like setting up networking, managing the lifecycle of application etc. A one-time setup may sound fairly easy but handling these manually will hinder our ability to scale our application. So, here comes the Nomad Orchestrator to our rescue.

You can simply setup cluster of nodes ( for High Availability ) and install orchestrator like Nomad in each of the nodes which in turn will take care of the manual steps described above such as
- Deploying applications
- Dynamic scheduling of resources based on workload
- Service Discovery and Health Checks
- Application update with minimal downtime 
- Multi platform support like Docker Containers, VMs (using QEMU), and standalone executable. 

Nomad is an open-source workload orchestrator developed by HashiCorp. Developers simply write a job file and submit to Nomad Server which will take care of scheduling by abstracting the need to handle infrastructure manually.

**# Architecture:**
Nomad runs in a cluster that involves client-server setup. We can set up a single node cluster that acts as both server and client but this defeats the purpose of why we want to use Nomad orchestrator and hinders the ability to maximize the potential of Nomad Orchestrator. Each Nomad cluster consists of Nomad servers which manage the cluster and Nomad clients onto which workloads are deployed. Ideally you can run nomad cluster in at least 3 or 5 nomad server and schedule workloads to hundreds of Nomad clients. to ensure scaling etc.

- Servers - Responsible for leader election, managing the clients, scheduling the task group to clients
- Client Agents - Responsible for registering the nodes with servers, performs heart beating ( These heartbeats serve as a mechanism for detecting node failures and maintaining cluster integrity), executing the allocated task groups. 

Nomad is a little different from both Kubernetes and Docker Swarm in the sense it can also execute “regular” binaries as tasks. Nomad enables to automate the deployment of any applications on any infrastructure at any scale across multiple clouds.  In addition to running Docker containers, Nomad can also run non-containerized, legacy applications on both Linux and Windows servers. Nomad typically uses a Consul Cluster for automatic clustering, service discovery, health check and dynamic configuration.

**# Workflow:**

User submits a job to a Nomad Cluster, then Nomad Servers decide whether the job is allowed and where where to place the tasks of the job. 
