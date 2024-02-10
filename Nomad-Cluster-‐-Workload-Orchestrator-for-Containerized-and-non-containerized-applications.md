In traditional approach, when you want to deploy an application, you will need to identify the server with appropriate resource ( CPU/Memory/Storage etc.) required by the application, then deploy the code in the server. You will also deal with the infrastructure level stuffs like setting up networking, managing the lifecycle of application etc. A one-time setup may sound fairly easy but handling these manually will hinder our ability to scale our application. So, here comes the Nomad Orchestrator to our rescue.

You can simply setup cluster of nodes ( for High Availability ) and install orchestrator like Nomad in each of the nodes which in turn will take care of the manual steps described above such as
- Deploying applications
- Dynamic scheduling of resources based on workload
- Service Discovery and Health Checks
- Application update with minimal downtime 
- Multi platform support like Docker Containers, VMs (using QEMU), and standalone executable. 

Nomad is an open-source workload orchestrator developed by HashiCorp. Developers simply write a job file and submit to Nomad Server which will take care of scheduling by abstracting the need to handle infrastructure manually. Consul is another product developed by HashiCorp, often used alongside Nomad. While Nomad is an orchestration platform for scheduling and managing applications, Consul is a service networking tool used for service discovery, service mesh, and distributed key-value store functionalities.

**# Architecture:**
Nomad runs in a cluster that involves client-server setup. We can set up a single node cluster that acts as both server and client but this defeats the purpose of why we want to use Nomad orchestrator and hinders the ability to maximize the potential of Nomad Orchestrator. Each Nomad cluster consists of Nomad servers which manage the cluster and Nomad clients onto which workloads are deployed. Ideally you can run nomad cluster in at least 3 or 5 nomad server and schedule workloads to hundreds of Nomad clients. to ensure scaling etc.

- Servers - Responsible for leader election, managing the clients, scheduling the task group to clients
- Client Agents - Responsible for registering the nodes with servers, performs heart beating ( These heartbeats serve as a mechanism for detecting node failures and maintaining cluster integrity), executing the allocated task groups. 

Nomad is a little different from both Kubernetes and Docker Swarm in the sense it can also execute “regular” binaries as tasks. Nomad enables to automate the deployment of any applications on any infrastructure at any scale across multiple clouds.  In addition to running Docker containers, Nomad can also run non-containerized, legacy applications on both Linux and Windows servers. Nomad typically uses a Consul Cluster for automatic clustering, service discovery, health check and dynamic configuration.

![consul_architecture](https://github.com/kopite1987/gittest/assets/14879521/b8a23365-f55e-420e-8b53-75547136dc8c)


**# Workflow:**

User submits a job to a Nomad Cluster, then Nomad Servers decide whether the job is allowed and where where to place the tasks of the job. This job file contains description of the application that needs to be deployed. Job file can be specified in either HCL ( Hashicorp Configuration Language ) or JSON. 

`__job "hello-world __
   __datacenters = ["dc1"]__
   __type = "service"__

   __group  "deploy" {__
      __count = 1__
      __task "hello-world" {__
        __driver = "docker"__
        __config {__
          __image = "hashicorp/hello-world:latest"__
        __}__

      __resources {__
        __cpu = 400__
        __memory = 512__

      __network {__
        __mbits = 10 __
        __port "http" {__
          __static = 90__
        __}__
       __}__
     __}__`

Here, we have a job "hello-world" and saved it to a file named "hello-world.nomad" and within this we have specified a group which is a collection of tasks. We defined one task that uses Docker driver and docker image name within the config. We can specify resources like memory, cpu and networking specs. 

Now that we have a sample job. Lets learn to Deploy and Manage using Nomad. Install nomad by following the link [Install Nomad](https://developer.hashicorp.com/nomad/tutorials/get-started/gs-install)

Start the agent: `sudo nomad agent-dev`
Check the status: `sudo nomad node status`
Submit a job to nomad agent: `nomad job run hello-world.nomad`
See status of job: `nomad status hello-world`

Alternatively, Nomad UI can be used to manage the entire cluster. Trigger the UI from the command line using: `nomad ui`
This will open Nomads Web UI in your browser (http://<nomad_server_ip>:4646/ui) . If you are using container to install nomad into, do the appropriate port forwarding from your host machine and access the browser via http://127.0.0.1:4646/ui. You can create and submit jobs from UI.

Check the allocation status with: `nomad alloc status <alloc-id>`








