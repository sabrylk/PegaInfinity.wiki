
# Kubernetes Notes


Kubernetes architecture

![Screenshot from 2025-02-16 12-52-30](https://github.com/user-attachments/assets/f4c97745-37de-4271-9714-4df1632cdcab)

1. Nodes

Nodes represent the physical machines that form your [Kubernetes cluster](https://spacelift.io/blog/kubernetes-cluster). They run the containers you create. Kubernetes tracks the status of your nodes and exposes each one as an object. You used Kubectl to retrieve a list of nodes in the example above.

2. Namespaces

[Kubernetes namespaces](https://spacelift.io/blog/kubernetes-namespaces) isolate different groups of resources. They avoid name collisions by scoping the visibility of your resources.

3. Pods

[Pods](https://kubernetes.io/docs/concepts/workloads/pods) are the fundamental compute unit in Kubernetes. A Pod is analogous to a container but with some key differences. Pods can contain multiple containers, each of which share a context. The entire Pod will always be scheduled onto the same node. The containers within a Pod are tightly coupled so you should create a new Pod for each distinct part of your application, such as its API and database.

6. Services

[Kubernetes Services](https://spacelift.io/blog/kubernetes-service) are used to expose Pods to the network. They allow defined access to Pods either within your cluster or externally.


# Helm Chart Notes

Helm chart file structure

![Screenshot from 2025-02-16 13-15-47](https://github.com/user-attachments/assets/76063180-2229-49f5-8586-439897f06371)

## Chart.yaml

The Chart.yaml file is required for a chart. 
Chart.yaml contains metadata about the chart itself: its name, the chart version, a description, and similar details. In Helm 3 it can contain dependencies as well.

## values.yaml

values.yaml contains configuration settings for the chart. This typically includes things like the image repository to pull from, where you want data to be stored, and how to make the service accessible.

## Chart Dependencies

In Helm, one chart may depend on any number of other charts. These dependencies can be dynamically linked using the dependencies field in Chart.yaml or brought in to the charts/ directory and managed manually.


## Templates and Values

All template files are stored in a chart's templates/ folder. When Helm renders the charts, it will pass every file in that directory through the template engine.

Values for the templates are supplied two ways:

- Chart developers may supply a file called values.yaml inside of a chart. This file can contain default values.
- Chart users may supply a YAML file that contains values. This can be provided on the command line with helm install.



# Credits
[https://spacelift.io/blog/kubernetes-tutorial](https://spacelift.io/blog/kubernetes-tutorial)

[https://helm.sh/docs/topics/charts/](https://helm.sh/docs/topics/charts/)

https://stackoverflow.com/questions/65658218/helm-chart-yaml-and-values-yaml