About Me: https://www.techieandtravel.com/

**# What will we disucss?**
  - Containers and Virtual Machines
  - Container Orchestration and Tools ( Kubernets, DockerSwarm, Mesos) and its overview 


As a Dev-Ops engineer, we have the responsibility to setup and manage end-to-end stack like combination of Webserver, a database, Messaging System, Orchestration tools like Puppet/Ansible etc. Using Traditional method to develop applications using these different 
components is a tall ask due to several different considerations like underlying OS compatiblilty, their libraries and its OS dependency ( A situation like one service requires a certain version of a dependent library as compared to another service that requires
entirely different version of library). Another issue with managing this stack is the upgrade and managing the changes within one component of stack. For example, we want to upgrade database to new version, and this requires compatibilty check of this new version 
with other components of the stack and more often than not, it results in issues.The traditional approach is cumbersome and time consuming. 

Hence, a solution that can allow us to modify these individual components of a stack without impacting other components or even modify the underlying OS components would be able to solve the above issues. Docker is a good solution to the traditional approach of
managing a end-to-end stack. 
Advantage of Docker:
  - Run each component in a separate container - with its own libraries and Dependencies

  - All components run on the same VM and OS, but within their own separate environment. 

Containers are isolated environment that have their own process or services, own network interfaces, mount points. So how is it different than the Virtual machines??
Docker containers, unlike Virtual machines share the same OS kernel. What does that mean?

In virtual machines, we have OS on top of underlying hardware infrastructure, Then we have Hypervisor ( also known as VMM- Virtual Machine Monitor) on top like ESX or any virtualization methodology and then we have Virtual machines on top. Each of these virtual machines have their own OS inside it including its dependencies and then the application in it. 
This is what it will look like. An OS on top of Hardware, then Hypervisor, then each VM running with its own OS and libraries/Dependencies on top. 


![different_os](https://github.com/kopite1987/gittest/assets/14879521/93a59e93-3a00-4ace-b3e9-af5e253b4f36)


Containers, on the other hand have mostly the same underlying hardware infrastructure with OS on top of it, Then Docker installed on the OS. This Docker is then responsible for managing the containers that run with libraries and dependencies alone. i.e unlike Virtual machines that has its own OS, docker on the other hand shares the kernel with the Host Operating system. This makes Docker lightweight and it boots faster ( as it doesn't have to load the entire OS like VMs). This is what it would look like this, 


![Docker](https://github.com/kopite1987/gittest/assets/14879521/a78ed48e-8202-4791-8c0f-ad56224b4839)


Before docker we had LXC, LXD, LXCFS etc. Docker utilizes LXC containers. 
What is Operating System? - OS consists of two things: an OS kernel and a set of software. Kernel interacts with underlying Hardware. So, on different Unix based OS like Fedora, Ubuntu, Suse or centos, OS kernel remains same- which is linux in this case, its the
Software above the kernel that makes these Operating Systems different. Software may consist of different User interface, Drivers, Compilers, Developer tools. In short, We have common Linux kernel shared across all Operating Systems and within each OS we have
custom software that differentiate which flavor of linux OS it is. 

To visualize, this is what it Operating System is. Combination of OS kernel and different softwares 



![container_vs_virtualization](https://github.com/kopite1987/gittest/assets/14879521/e09e7ce6-3644-4ade-819f-57e254067879)


As disucssed above, containers share the underlying OS kernel. What is sharing same OS kernel?? 
Lets say we have a System with CentOS and Docker installed. Docker can run any flavor of OS on top of it as long as its based on same kernel i.e linux kernel ( i.e different kernel like windows wont work with Linux OS directly, there are ways to install Linux containers on Windows machine like use of Docker Desktop in windows but it also uses a component called Docker Engine which runs on Linux Virtual Machine thats created and managed by Docker) or lets say Fedora on top of it. And, each docker container will only have different software depending on its use and purpose. 

So, with Virtualization, a Hypervisor that runs directly on physical hardware of host machine enables the creation and management of different VMs. Each VMs runs its own Operating system and behaves like a complete Physical Computer.
Since we are on this topic, i will cover the concept of Full Virtualization and Paravirtualization in short. In Full Virtualization, the guest OS is completely isolated by the virtual machine from the virtualization layer and hardware. In paravirtualization, guest OS is not completely isolated but it is partially isolated by the virtual machine from the virtualization layer and hardware. VMware and Xen are some examples of paravirtualization. In paravirtualization, a virtual machine provides a different API which is utilized when OS is subjected to alteration.


Now that we understood basics of Virtualization and Containerization, lets look at How are Docker containers implemented?

Containers are built from Images ( available in public docker registry called DockerHub or private registries). Image is a template like the VM template. Containers are running version of these images. A single image can be used to create multiple Docker Containers that are isolated and have their own environment and processes. 

Since each Container can server Different purpose, we can manage each containers with a file called DockerFile. Within DockerFile you can put instructions to setup an image for applications ( like OS definition, packages/software installation, running custom commands etc.)


**# CONTAINER ORCHESTRATION:**

Now that we learned about Containers and how to package them into a Docker container. How do we manage these containers. Lets say we have an end-to-end stack where application depends on database, messaging services and other backend services. Also, how do we manage the load in our application i.e how do we scale up or down based on the load. To achieve these functionalities, we need an underlying platform with set a resources that can orchestrate the connectivity between the containers and automatically scale up or down based on the load. This process is called container orchestration. 
In short, container orchestration is the automated process of managing, deploying, scaling and networking containers within a containerized application environment. Container orchestration platforms provide a centralized control plane for managing containers at scale and features like deployment automation, scaling, service discovery and load balancing, fault-tolerance and self-healing, resource management, rolling updates and rollbacks, security, monitoring and logging. 

Docker has its own tool for container orchestration called Docker Swarm. Kubernetes is a popular Orchestration technology from google, Mesos is another popular tool from Apache. Native Docker orchestration tool, Docker Swarm is easy to setup and get started, but it lacks some of the advanced autoscaling features required for complex application. Mesos is difficult to setup, but supports advanced features. Kubernetes is popular of all - a bit difficult to setup then Docker Swarm but it provides lots of options to customize deployments and supports complex architecture deployment. Kubernetes is also supported on public cloud service providers like Azure, AWS, GCP. 

In short, with container orchestration you have highly available application with load balancing of user traffic, highly secured and auto scaling features that scales up more instances within a matter of second based on load. 

We will learn about Kubernetes in Next Page



