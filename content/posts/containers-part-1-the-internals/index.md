---
title: "Containers Part 1: The Internals"
date: 2026-06-02
categories: 
  - "containers"
  - "linux"
tags: 
  - "cgroups"
  - "container-internals"
  - "container-security"
  - "daemonless"
  - "dfir"
  - "docker"
  - "ebpf"
  - "incident-response"
  - "linux-containers"
  - "linux-kernel"
  - "namespaces"
  - "overlayfs"
  - "podman"
  - "rootless-containers"
cover:
  image: "images/generated-image-june-02-2026-7_44pm.png"
---

Something I saw somewhere made me realise that I never talked about container forensics and the backend that makes containers possible. So here it is...

# What is a Container? (Tupperware?)

Linux containers, in layman terms, roughly equates to a process that has been isolated/restricted using various features provided by the Linux kernel. A Linux container is not a Virtual Machine.

![containers are not VMs](images/container-vs-vm.jpg)

# Why Care?

Before we get into what and How of containers and container forensics, let us establish the "Why?".

Over the years, compute has become extremely cheap. While consumers generally try to minimise load on their computing devices, the enterprise sees low utilisation as a waste of resources.

To optimise the return on investment the enterprise IT has moved from Bare Metal Servers running a single monolithic application to hypervisors running virtual machines to running containers with each running a component of the application/service.

But the shift is not solely due to financial reasons, it also solves a set of technical pain points:

![](images/works_on_my_machine.jpeg)

- **Ease of dependency management:** If a monolithic application, for some reason, requires two different versions of a dependency, doing so on bare metal is a recipe for dependency conflicts and a journey to dependency hell. Containers provide an isolated execution environment that allows use of different versions of dependencies without dependency conflicts.

- **Lower resource overhead:** In case of containers you do not need an entire second OS to be running on top of your existing Linux host. Containers use the same underlying Linux kernel as the host. This brings down overall resource consumption and improves efficiency.

- **Application/Sub-Component Packaging:** Containers allow developers to package the code, environment and configurations all into one/multiple artefact(s). They just have to share the artefact(s) with the client along with a relatively smaller deployment instructions booklet and done. The application will work identical as it runs in the same environment it was developed for.

- **Scaling for microservices:** Most genuinely large applications now a days exist in form of Microservices, where the application is broken down into multiple smaller independent services. When the load on specific/few microservice(s) increases, you can start additional containers and distribute the load.

All this simply means that a DFIR professional is more likely to find themselves in situations where container forensics is the only way forward. But container forensics is, in some important ways, different from windows/linux/macOS forensics.

- **Artefact Volatility:** Containers can take the volatility of artefacts to a different level compared to what we see on OS Forensics side. When a container used by a threat actor for initial access or any other step of the kill chain is deleted due to automatic downsizing you not only lose memory and temporary files/configurations, you also lose most file level artefacts.

- **Additional Complexity:** Due to the way containers work internally, lack of understanding of container internals can result in faulty interpretation of available artefacts and derail an investigation e.g. misinterpreting the in-container PID of a process may result in you focusing your time and energy on a process of the same PID on host system losing precious time during an incident.

# How: Linux Container Internals

So how do Linux containers work? The entire Linux container ecosystem that exists today, relies on a few Linux kernel features that provide containers with the ability to provide a good balance between isolation and efficient resource consumption.

But wait, if it all depends on a Linux kernel, how do we have Docker for windows? Well the answer again is Linux and in this case it is in form of Windows Subsystem for Linux 2 (WSL 2) that Docker Desktop integrates under the hood to be able to serve Linux containers.

Let us look at the Linux kernel features that make containers possible:

## Control Groups

More commonly referred to as cgroups, these provide a mechanism to organise processes hierarchically and distribute resources (like CPU, Memory and I/O) and device usage.

There are two versions of cgroups, the deprecated cgroup v1 which used independent trees for each resource group. The now default cgroup v2, which uses a single hierarchical tree for all processes.

- A node/cgroup is a group of processes that share the same resource constraints and are subjected to the same accounting metrics.

- Technically a cgroup is a directory in cgroupfs mounted at /sys/fs/cgroup/

- Every process is in a leaf node in the tree and each node can have different constraints applied to it.

- As a strict rule, in cgroup v2 non-root nodes are not allowed to delegate resource controllers to children nodes while having internal (same node) processes.

_Now you may think "Why shift from such a flexible implementation (cgroup v1) to a more rigid one?"_

Well, the flexibility brings with it a lot of uncertainty for the kernel. In reality, resources (CPU, Memory and I/O) are very much intertwined.

_Example:_ An application that exceeds its memory allowance would require the CPU to burn cycles deciding which memory pages can be sent to swap and I/O will be spent sending those memory pages to swap.

![cgroup v1](images/cgroups-e1781166608466.jpg)

In such a situation, cgroup v1 creates resource accounting problems...

- Would the CPU cycles and/or I/O burned during "memory maintenance" be counted against the application?

- What if it is already bordering both CPU and I/O usage?

- Should it be completely stopped/evicted and under which cgroup node will resources spent doing this go?

All these questions were solvable under cgroup v1 but with massive computational costs caused by multiple cross tree lookups the kernel would have to perform.

_How cgroup v2 fix this?_

![cgroup v2](images/cgroups-1-e1781166668452.jpg)

The use of a single tree in cgroup v2, with a focus on workloads instead of resources means that a cgroup v2 node would have all processes related to that workload and any resource costs (even indirect ones) could be easily attributed to the workload efficiently.

_Quick Tip:_ If you want to find out if the system at hand is using cgroup v1 or v2 just check the cgroup file in a process of choice.

```
cat /proc/<PID of Choice>/cgroup 
```

The structure of the output is as below and stays the same. The only difference is that in systems that use pure cgroup V2 implementation the output will only have one line and the hierarchy-ID will always be zero and controller-list will always be empty since cgroup V2 only has one tree which has nothing to do with controllers.

```
hierarchy-ID:controller-list:cgroup-path
```

If you see the output containing entries with zero and non zero hierarchy-ID then the system is using a hybrid cgroup whereas if you see the output have only non-zero hierarchy-ID entries the system is using a pure cgroup V1.

### **cgroup v2 Controllers**

In reality cgroups by themselves are just groups of processes created based on workload. You need cgroup controllers to actually control and distribute resources among constituting processes. There are a total of 11 primary cgroup v2 controllers and these act like switches which enable or disable respective resource controls for specific nodes.

#### **CPU Controller**

Allows controlling CPU Time share an entire cgroup node can take. It provides weight and max as the adjustment knobs.

- **Weight:** How much of CPU time can a node take compared to its sibling nodes. If a cgroup node is assigned higher weight value it will get higher CPU time share.

- **Max:** A hard cap on the maximum CPU time a node can take. It uses microseconds.

_Why not CPU Utilisation percentage?_ While CPU Utilisation percentage is an OK metric for general human consumption it is not absolute. Modern CPU "features" like big-little architecture, dynamic clocks, boost states introduce too much variation to reliably distribute workload.

#### **Memory Controller**

Allows controlling RAM, swap and filesystem cache. It provides the following knobs to adjust the behaviour.

- **Hard Limit:** Configuring a memory.max value for a cgroup node effectively creates a hard limit which should not be breached. When a node breaches this hard limit the Linux kernel, being all merciful, does not think of letting loose the Out-Of-Memory killer on the entire node instead it tries to reclaim as much memory it can for the cgroup node, if that does not work it will generate an OOM Score for all processes in the node and kill only the biggest memory hog. But being capable of great violence it does give you the option to massacre the entire node by setting memory.oom.group to 1. Generally for containers you would want a complete massacre of all processes in its node if it hits the hard limit, this is better than the container running half dead.

- **Throttling Limit:** You can configure a memory.high value to act as a canary before a fatal crash. When a node crosses its throttling limit the kernel forces the offending processes to clean up and reclaim memory instead of triggering a process massacre. < Ref: Sheldon, TBBT > If the process still continues to eat more memory, the kernel, through the memory.events file sends a message that essentially reads "I informed you thusly!"</Ref>

#### **Block I/O Controller**

Allows controlling read and writes to block devices (i.e. SSD, HDD). You can set limits in terms of bandwidth (bytes per second) or Input/Output Operations per Second. For this to effectively function, the file system on the block device does need to support cgroup writebacks, this allows the kernel to track buffered writes accurately. Obviously, most common file systems on Linux side like EXT4, XFS, BTRFS support this feature.

#### **Process Number Controller**

Allows limiting the total number of processes and threads that can be run at any given time in a cgroup node. This prevents application bugs or intentional fork bombs from exhausting the host' systems PID Table.

#### **CPU Set Controller**

Allows pinning processes of a cgroup node to a specific set of cores and NUMA (Non Uniform Memory Access) Nodes.

- Pinning a workload to specific cores forces the use of that specific core's cache which reduces cache misses and prevents CPU cycles from being wasted on fetching data again.

- In multi-socket systems (i.e. Number of CPU sockets > 1) each CPU has its own set of RAM slots it is directly connected to. Pinning a workload to a specific NUMA Node guarantees that the processes related to that workload (those present in the same cgroup) will use that specific RAM. This eliminates the latency caused by the use of motherboard interconnects (like AMD's Infinity Fabric) for reading data from RAM.

Both of these features are relied upon heavily in tasks that require minimum latency such as High performance computing, High Frequency Trading, 5G Routing etc.

#### **HugeTLB Controller**

Allows limiting the number of Huge Pages a cgroup can use, this helps prevent exhaustion of available huge pages. Huge Pages are, as the name suggests, larger memory blocks compared to standard pages these are used in memory intensive applications. In most environments where stability is paramount, a predefined number of huge pages is configured. HugeTLB controller prevents a cgroup node from exhausting all available huge pages. TLB refers to Translation Lookaside Buffer and it stores recent translations (virtual address to physical).

#### **Remote Direct Memory Access Controller**

Allows limiting the number of RDMA Queue Pairs and Completion Queues a cgroup can create. This is helpful and necessary as unlike standard networking which relies on the CPU and RAM of the host system for management, RDMA offloads this management to the Host Channel Adapter (HCA) for improved performance, however, since the memory available on the HCA is limited only a finite number of queues can be tracked. RDMA is generally used in high performance distributed computing environments.

#### **Freezer Controller**

Allows suspending/resuming all processes in a cgroup at the same time. You can probably see the "Forensic" value here, in case you find malware executing in a container, freezing its cgroup by writing "1" to the file "cgroup.freeze" will pause the execution while keeping the malware and associated data in memory, you can then take a memory dump for further analysis.

#### **Performance Event Controller**

Allows perf tools to monitor hardware and software events per cgroup instead of per process. This is allows profiling entire container workload.

#### **Miscellaneous Controller**

Allows limiting resources that do not fit into other controller categories e.g. in confidential computing this controller can be used to define a limit on how many [Secure Encrypted Virtualization (SEV)](https://www.amd.com/en/developer/sev.html) Address Space IDs a VM/container can consume on AMD hardware.

#### **Device Access Controller**

This is where one would see a huge shift between cgroup v1 and cgroup v2. In cgroup v1 device access was managed based on contents of specific files, however, in case of cgroup v2 device access is controlled using eBPF (Extended Berkeley Packet Filter). Here, container runtime and/or workload managers compile an eBPF program of type "BPF\_PROG\_TYPE\_CGROUP\_DEVICE" and attach it to the target cgroup v2 node. When a process in the node tries to create a new device node, read/write from/to an existing device, the kernel executes the eBPF program and based on its output allows or denies the operation. This has several advantages over the cgroup v1 approach:

- The kernel no longer needs to maintain a special subsystem just for device controller rules.

- Allows much more granular policies as the eBPF can be designed to evaluate the context of the device access request and pass judgement accordingly.

- Easier auditing with the use of side-channel eBPFs that trigger alert on denied requests.

## Namespaces

Control groups help us limit resource usage and control access to devices however, we still need something for isolation. This is where namespaces come in.

A namespace is a feature that takes system resources and wraps them in an isolated abstraction layer. This wrapping allows creation of an alternate reality for a targeted process e.g. with the help of the namespaces we will discuss below, you can make a process believe that it is running at the root level, accessing files in the root of the file system and has a process ID of 1 whereas in reality, on the host it would actually be running as a low privilege user, accessing files from a non-critical directory and running with a PID of 36457.

_A real world analogy for this would be:_ A 2 year old child thinking that the home they live in is the entire world and he/she is the most important person in the world. Is it true? From the context of the child who has not been outside the house and whose single cry brings the only remaining two inhabitants of the house running to him/her with food, toys, emotions and time... "Yes". But is it really true? No.

- The house here is analogous to a container.

- The child analogous to a containerised process.

- The parents analogous to a container runtime like containerd.

- The parents create house rules which are analogous to control group (don't let the baby near sharp objects, don't let the baby eat too much etc.) and namespaces (don't let the baby see violence on TV, don't let the baby hear any cuss words etc.).

- The parents though are doing double duty, they are also analogous to helper processes within the container itself supporting the main process (the child) with its day to day functions.

Now here is something interesting, every process starting from the init process on host to an nginx process in a container belongs to exactly 1 namespace of every type (discussed below). The init process is part of the root namespaces (a.k.a host namespaces). By default every child process of a process inherits the parent process' namespace, unless the parent process uses clone() linux system call to specify that it wants this child process to be in a new empty namespace or when an existing process uses unshare() system call to disassociate itself from the existing namespace and move to a new namespace.

### **Types of Namespaces**

#### **Mount Namespace**

It allows isolation of the containerised process from the host file system and gives it its own root directory so that any file system altering commands run inside the container like "sudo cat /dev/zero > /etc/shadow" do not end up causing an Oblivion Crisis on the host < Ref: The Elder Scrolls IV>.

#### **PID Namespace**

It allows isolation of the containerised process and its child processes. Without this the containerised process and its child processes would be able to affect host processes e.g. killing a host system's process. To make this possible the kernel maintains a map of the PID of a process inside a namespace vs its PID in the default namespace. This namespace type and the kernel's PID translation allows a containerised process to think its PID is 1 when in reality it is 32435 on host.

- Each PID Namespace has its own PID numbering which starts from 1.

- If PID 1 of a namespace dies, the kernel sends a SIGKILL to every other process in that namespace essentially killing them all.

- Namespaces can be nested and the parent namespace processes can view child namespace processes but not the other way around.

#### **Network Namespace**

It allows isolation of containerised processes at the network level, all containerised processes that are in different network namespaces get their own network stack (Interface, IP, Routing Tables etc.). This allows these processes to host services on same ports without clashing. If the service needs to be accessible from the host, NAT or port-forwarding has to be used to map container ports to available host ports. If the containerised process needs internet access a virtual ethernet pair is created with one end connecting to the container's network stack and the other to a bridge network device on the host.

You can move interfaces from one namespace to another, as an example the below command moves the eth0 interface from host to the namespace which contains the process with <PID>.

```
ip link set dev eth0 netns <PID>
Base Command: ip link
Change State: set
Device to be Moved: dev eth0
Move to another namespace: netns
```

**Side Note:** You would have observed, we have not talked about controlling network bandwidth with regards to containers, neither in cgroups nor in namespaces? This is because the Linux Kernel uses traffic control subsystem ("tc") for shaping bandwidth.

As the network namespace uses virtual Ethernet pair for network level isolation, container runtimes apply tc rules on the host side to control ingress/egress bandwidth. _Why on host side?_ Well, simply because a rule applied on host side for limiting bandwidth of a container would not be modifiable from within the container, unless the container is privileged enough. In modern environments, this traffic shaping is offloaded to an optimised eBPF attached to the network interface.

This also means that if you suspect a container's bandwidth has been uncapped or rules altered you will need to use tc or eBPF inspection tools on the specific virtual Ethernet interface.

#### **Unix Time sharing System Namespace**

It allows each container to have a distinct hostname without changing the hostname of the underlying host.

#### **Inter-Process Communication Namespace**

This allows isolating containerised processes at IPC level. While the PID Namespace prevents containerised processes from seeing other PIDs, IPC Namespaces prevent them from communicating with host processes using POSIX message queues and System V IPC objects.

#### **User Namespace**

It allows a containerised process to run as root in its container but as a low privileged user on the host. The kernel maintains a mapping of the process' UID and GID in container vs on host.

## Overlay File System

This is an extremely interesting feature both technically and from forensics perspective. Basically Overlay or Union filesystems provide the kernel with the ability to layer files/folders on top of a base image (the one you created the container with) and present it to the containerised process as its file system.

![Overlay FS layers](images/overlay_fs.jpg)

In practice, the overlayFS feature works the following way:

- You download a container image and use it to create say 5 containers.

- The base container image remains Read-Only. The base image in overlayFS terminology is referred to as "lowerdir".

- The kernel, using OverlayFS creates one Read-Write Layer per container. This read-write layer is referred to as "upperdir".

- The Read-Write layers are then stacked on top of a single base container image. This provides the container with a unified view of the filesystem as if lowerdir and upperdir have been merged.

- Whenever a process in any of the five containers modify a file in the base image, the kernel takes the files that are to be modified and copies them from the base image into the read-write layer (if not already present) and then the modifications are carried out. This is known as Copy-on-Write.

This approach has several advantages:

- Since the base image remains read-only and unmodified, it can be used to create as many containers based on that image as desired without having to create a new copy of the base image for each container. This results in significant storage space saving.

- It also allows for easy and extremely fast file level snapshot creation.

- From a forensics point of view, as long as the compromised container with a malware or threat actor tooling has not been deleted, you can just inspect the read-write layer as all malware/tooling introduced into the container would be present in this layer unless the base image is compromised. Additionally, if a threat actor attempts to delete a base image file, overlayFS creates a "whiteout" file in the upperdir as the lowerdir is read only and can not be changed. The whiteout file can help identify file deletion attempts by a threat actor.

## Linux Capabilities

Before Linux Kernel version 2.2 (roughly pre 1999) privileges on linux were generally an all or nothing game, you were either god ("root") on that system or nothing much. Kernel version 2.2 introduced the concept and feature of capabilities which was designed to be a more fine grained method of controlling privileges. At present, there are roughly 41 capabilities that allow the kernel to decide what process/user can carry out which activities ranging from creating special files with mknod (CAP\_MKNOD), generating traces for processes (CAP\_SYS\_PTRACE) to administrator level privileges (CAP\_SYS\_ADMIN). If you want to read more about linux capabilities you can check out the capabilities man page with the following command:

```
man capabilities
```

By default container engines strip dangerous capabilities (like allowing a process in a container to load their own kernel module) from the containerised process to prevent the container from impacting the host, these can be manually adjusted as per the requirement. However, addition of capabilities should be carried out carefully and the potential risk of the same should be evaluated before the additions are made e.g. A docker container running with --privileged flag would have all the capabilities available, if this container is compromised by a threat actor they can easily escape to the host or carry out harmful operations from the container that impact the host system.

Caution: The "--privileged" flag in case of a docker container does not only provide the container with all capabilities but also disables eBPF device access restrictions (cgroups v2: Device Access Controllers), AppArmor and Seccomp essentially allowing the container to do anything that the host can.

## Secure Computing Mode (Seccomp-BPF)

Seccomp-BPF is a linux kernel feature which allows inspection and evaluation of system calls by a custom BPF program to decide if the system call should be allowed or not based on configured policies.

Container runtimes apply seccomp policies to containers to restrict the containers from making system calls that have been classified as dangerous e.g. kexec\_load which loads a new kernel for execution after reboot or after a kernel panic.

Additionally, seccomp also generates logs of the evaluation and of syscalls that were blocked. Generally these would be part of the audit logs (/var/log/audit/audit.log) but if auditd is not enabled you will find these to be present in the systems syslog ("/var/log/syslog"). These can be analysed to identify attempts of execution of restricted syscalls.

## Mandatory Access Control

Linux kernel's mandatory access control feature, implemented as AppArmor or SELinux, allows limiting access of resources based on the profile applied. These limitations are system wide and apply even to the root user if configured so in the policy. Ofcourse a sufficiently privileged user on the host (not in a container) can change these profiles and thus bypass these limitations, however, by that point your system would already be compromised enough for you to trigger a response and depending on the system's importance "Pray".

As was the case with seccomp, by default container runtimes apply a default profile to each container on creation to reduce potential attack surface.

From a forensics point of view, both AppArmor and SELinux provide an invaluable source of telemetry to identify restricted in container activity in form of Denied requests. You can find these logs in either dmesg,syslog or in audit.log depending on the system's logging configuration.

## Where it All Meets

If you look at everything we have covered, you will realise that containers do not exist in their entirety in the Linux kernel source code.

Containers at their very core are a logical entity, an illusion created by precisely configuring and operating a set of Linux kernel features. Wrapping a standard Linux process in namespaces, control groups, OverlayFS, Capabilities, Seccomp policies, AppArmor/SELinux profiles we create an isolated, secure and portable alternate reality.

## The Need for Root?

As you can see, we are using a lot of Linux Kernel features to make containers possible and all this requires "root". You would have seen with docker, it requires you to either use "sudo" or be part of "docker" group to interact with containers. Being in the "docker" group is functionally similar to having root access. While you may not have direct access to every file on the host system you can just run a "--privileged" container, mount the system drive to it and do as you please from inside the container.

All this raises a question: Do we really need "root" to create this illusion? Does God really need to come down and create this alternate reality, can't the angels do that on their own and cast away the daemons while they are at it?

### The Rootless War against Daemons

Traditional container engines use a client-server model where a long running background process (daemon) acts as a server and listens (usually over UNIX sockets like /var/run/docker.sock) for client (CLI programs) requests then proceeds with container creation/management as per request. The server runs as root, therefore, if any unauthorised entity were to send a valid request to the UNIX socket they would be able to take over the entire host. From this we can see two distinct problems:

- The daemon, which basically becomes a single point of failure.

- The need for root in container creation/management

Now let us look at the solution:

#### **Daemonless**

Making daemonless containerisation possible, requires an architectural shift to the "fork" and "exec" model. In this case, when a user runs a command in a terminal to create a container, the container is spawned as a child process of the user's terminal process along with a small monitor process so that you can close the terminal without worrying about the container dying with it.

Pros:

- You no longer need an always listening UNIX Socket thus reducing your attack surface.

- As the container is run as a child of the process from which it was triggered, attribution becomes easy and you no longer have to rely on the daemon's logs to identify what triggered the container creation.

Cons:

- Cross-user container management becomes difficult, this is not entirely a con as it also means users can run their own containers which will not be snooped on by other users, exception being root.

- Old orchestration tools may not work as expected due to the architectural shift and API incompatibility.

#### **Rootless**

This is a more technically complex objective but it is made possible with the use of the following:

User Namespace: Allows using system tools like newuidmap to map a User's ID on host to UID 0 inside the container. This is possible because most user namespace actions are allowed without the need for root level privileges.

cgroup v2 Delegation: Remember we mentioned cgroup v2 bringing resource control delegation as a feature back when we were discussing cgroups? This is where it shines the brightest. cgroup v2 Delegation allows the host system to delegate resource control of a specific branch in the cgroup v2 tree to an unprivileged user, essentially enabling cgroup v2 level resource control without the need of root for a specific set of processes.

User mode networking proxies: These make rootless container networking possible. A user mode process on the host intercepts all isolated container network traffic and translates it into standard, unprivileged outbound socket connections. An example of such a user mode network proxy is "pasta".

Storage: For storage and OverlayFS requirements, it uses the newer (v 5.11+) Linux kernel's ability to do overlay mounts inside user namespace without root privileges.

Pros:

- Limits impact of container escapes, the threat actor would receive an unprivileged shell on the system even if they are able to escape from the container.

- Multiple unprivileged users can run independent containers at the same time.

Cons:

- Slower networking due to proxy induced overheads.

- Passing host system's hardware into the container is extremely difficult.

- As unprivileged users can not load eBPF programs, the runtime can not make use of eBPF for its functionality.

- As unprivileged users/processes can not assign network ports < 1024, mapping ports of a container to a value less than 1024 can not be carried out by the runtime without system modification.

## Side Note: Acknowledging Windows Containers

To be fair to windows, there is a native container solution but it comes with its own baggage, it requires licensed base OS, container images are much larger and requires more resources.

It uses Job Objects (similar to cgroups) and Server Silos (similar to Namespaces) and is mostly used to shift legacy applications to cloud.

There is also the Hyper-V based isolated Containers and these solely exist because the containers on windows require the build versions of the host and container images to match for stable operations. This method uses a lightweight Hyper-V windows VM with its build number matching that of container image. While these are called containers and are managed like one, from a DFIR perspective these can for the large part be analysed as a VM.

## Next

In the part two of this article series we will look at the architectures of Docker, Podman and Kubernetes, identify valuable artefacts/logs and discuss container forensics in a Cloud ecosystem.
