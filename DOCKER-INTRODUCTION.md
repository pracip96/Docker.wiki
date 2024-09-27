Docker is the most dominant Container tool.
Docker and K8s were tightly-coupled.

K8s grew popularity, but customers wanted to use other tools(Container solutions) like **rkt**.
K8s introduced interface called **CRI**, that allowed any vendor to work as CRI for K8s as long they adhere to OCI. OCI consist of **Imagespec**(how image shall be built) and **runtimespec**(defines how container runtime shall be developed)

rkt adhered to OCI were supported by K8s.

K8s introduced dockershim(temporary way to) to support docker outside of CRI
Docker worked w/o CRI, earlier

Docker consists of docker cli, docker api, volume, auth.
**containerd **is CRI compatible, works with K8s, used as runtime on its own separate from docker. containerd and docker are two different runtimes

**Dockershim **was later removed in k8s 1.24

**containerd **is a member of CNCF. We can install it w/o docker. containerd comes with CLI-ctr
ctr pull image docker.io/library/redis:latest

Alternative to CLI-ctr is **nerdctl CLI**

<img width="591" alt="image" src="https://github.com/user-attachments/assets/f3af034a-aaa8-4ba7-8453-040c7fc9e158">

cri ctl is cmd utility to interract with CRI compatible CRI.

<img width="583" alt="image" src="https://github.com/user-attachments/assets/d2ccea78-c9f1-439c-9ff1-8684c27c1f62">
