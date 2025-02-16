
# Kubernetes Notes


Kubernetes architecture

![Screenshot from 2025-02-16 12-52-30](https://github.com/user-attachments/assets/f4c97745-37de-4271-9714-4df1632cdcab)

1. Nodes

Nodes represent the physical machines that form your [Kubernetes cluster](https://spacelift.io/blog/kubernetes-cluster). They run the containers you create. Kubernetes tracks the status of your nodes and exposes each one as an object. You used Kubectl to retrieve a list of nodes in the example above.

2. Namespaces

[Kubernetes namespaces](https://spacelift.io/blog/kubernetes-namespaces) isolate different groups of resources. They avoid name collisions by scoping the visibility of your resources.

3. Pods

[Pods](https://kubernetes.io/docs/concepts/workloads/pods) are the fundamental compute unit in Kubernetes. A Pod is analogous to a container but with some key differences. Pods can contain multiple containers, each of which share a context. The entire Pod will always be scheduled onto the same node. The containers within a Pod are tightly coupled so you should create a new Pod for each distinct part of your application, such as its API and database.

# Helm Chart Notes

Helm chart file structure

![Screenshot from 2025-02-16 13-15-47](https://github.com/user-attachments/assets/76063180-2229-49f5-8586-439897f06371)



# Credits
[https://spacelift.io/blog/kubernetes-tutorial](https://spacelift.io/blog/kubernetes-tutorial)

[https://helm.sh/docs/topics/charts/](https://helm.sh/docs/topics/charts/)