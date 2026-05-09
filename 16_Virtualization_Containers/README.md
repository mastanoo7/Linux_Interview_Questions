# Virtualization & Containers Interview Questions

---

## Core Concepts

1. What is the difference between full virtualization, paravirtualization, and hardware-assisted virtualization?
2. What is KVM (Kernel-based Virtual Machine), and how does it differ from VMware ESXi?
3. What is the difference between a hypervisor Type 1 and Type 2?
4. What is `libvirt`, and what role does it play in KVM management?
5. What is the difference between `virsh`, `virt-manager`, and `virt-install`?
6. What is the difference between a container and a virtual machine in terms of isolation and resource usage?
7. What is the difference between Docker and Podman, and why is Podman preferred in enterprise Linux environments?
8. What is a container image, and how does it differ from a container instance?
9. What is the difference between `podman run`, `podman start`, and `podman exec`?
10. What is a Dockerfile/Containerfile, and what are the key instructions used to build an image?
11. What is the difference between container bridge networking, host networking, and none networking modes?
12. What is the purpose of container volumes, and what is the difference between a bind mount and a named volume?
13. What is the difference between `podman pull`, `podman push`, and `podman commit`?
14. What is a container registry, and what is the difference between a public and private registry?
15. What is the purpose of `systemd-nspawn`, and how does it differ from Docker/Podman containers?

---

## Intermediate Concepts

1. How do you create a KVM virtual machine from the command line using `virt-install`?
2. How do you resize a KVM virtual machine's disk without downtime?
3. How do you configure KVM networking with bridged networking versus NAT?
4. How do you take a snapshot of a KVM virtual machine and restore it?
5. How do you migrate a KVM virtual machine from one host to another using live migration?
6. How do you build a container image using a Containerfile and push it to a private registry?
7. How do you configure Podman to run rootless containers and what are the security benefits?
8. How do you use `podman-compose` or `docker-compose` to manage multi-container applications?
9. How do you configure persistent storage for a container using named volumes?
10. How do you configure container networking to allow communication between containers on the same host?
11. How do you use `podman generate systemd` to run a container as a systemd service?
12. How do you inspect a running container's resource usage, logs, and network configuration?

---

## Advanced Concepts

1. How does the Linux kernel's namespace and cgroup implementation enable container isolation?
2. How do you configure KVM with SR-IOV for high-performance network virtualization?
3. How do you implement container image security scanning and signing in a CI/CD pipeline?
4. How do you configure Podman with SELinux to enforce container isolation policies?
5. How do you design a multi-host container networking solution without Kubernetes?
6. How do you optimize KVM virtual machine performance using CPU pinning, hugepages, and NUMA topology?
7. How do you implement container resource limits using cgroups and verify they are being enforced?
8. How do you use `buildah` to build container images without a Docker daemon?

---

## Scenario-Based Questions

1. A KVM virtual machine is consuming excessive CPU on the host, impacting other VMs. How do you identify the cause and implement CPU throttling?
2. A containerized application is failing to start because it cannot bind to a privileged port below 1024 when running as a rootless container. How do you resolve this?
3. A container is running out of disk space because its writable layer is growing unboundedly. How do you identify the cause and implement a solution?
4. You need to migrate a legacy application running on a physical server to a container without modifying the application. How do you approach this containerization?
5. A KVM host is running out of memory due to multiple VMs. How do you use memory ballooning and KSM (Kernel Same-page Merging) to optimize memory usage?

---

## Troubleshooting Questions

1. A KVM virtual machine fails to start with a "cannot access storage file" error. How do you diagnose and resolve the storage access issue?
2. A container is running but the application inside is not accessible from outside the host. How do you diagnose the port mapping and networking configuration?
3. After a host reboot, KVM virtual machines are not starting automatically. How do you configure autostart and diagnose why it is not working?
4. A container image build is failing at a specific layer. How do you debug the build process and identify the failing instruction?
5. A rootless Podman container cannot write to a bind-mounted directory even though the host directory has correct permissions. How do you resolve the UID mapping issue?

---

## Security Questions

1. How do you configure SELinux policies to allow containers to access specific host resources while maintaining isolation?
2. How do you scan container images for known vulnerabilities before deploying them to production?
3. How do you implement a read-only root filesystem for a container to reduce the attack surface?

---

## Monitoring & Performance Questions

1. How do you monitor KVM host and guest performance metrics including CPU steal, memory balloon, and disk I/O?
2. How do you use `podman stats` and `cgroup` metrics to monitor container resource consumption?
3. How do you identify which container or VM is causing resource contention on a shared host?

---

## Automation Questions

1. How do you automate KVM virtual machine provisioning using `virt-install` and cloud-init?
2. How do you write a script to automatically build, test, and push a container image to a registry when source code changes?

---

## Real-Time Production Issues

1. A KVM host has crashed and multiple virtual machines need to be recovered on a new host. How do you perform the recovery using the existing disk images?
2. A production container is consuming all available memory on the host, causing the OOM killer to terminate other containers. How do you immediately mitigate this and implement resource limits?
3. After a Podman upgrade, existing containers are failing to start due to a storage driver incompatibility. How do you diagnose and resolve the storage migration issue?
4. A KVM virtual machine's disk image is corrupted after a host power failure. How do you attempt to recover the VM data?
5. Container networking has stopped working after a host kernel update. Containers can no longer communicate with each other or reach external networks. How do you diagnose and restore container networking?
