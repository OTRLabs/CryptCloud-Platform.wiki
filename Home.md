# CryptCloud Platform

## Development of the CryptCloud Platform
### Architecture & Design:

#### Components & Modules

The `CryptCloud-Platform` consists of multiple `components`, each made up of `modules`.


### Built With:



The base `CryptCloud-Core` is built with `Go` and `Kubernetes`.
- **[gin-gonic/gin](https://github.com/gin-gonic/gin)** - Used to create REST APIs.
- **[Temporal](https://temporal.io)** - Used to handle workflows and tasks.
- **[loft-sh/vCluster](https://github.com/loft-sh/vcluster)** - Used to create fully functional `virtual Kubernetes` clusters - Each `vcluster` runs inside a namespace of the underlying k8s cluster. It's cheaper than creating separate full-blown clusters and it offers better multi-tenancy and isolation than regular namespaces. We will make use of `vcluster` where each `vcluster` is an instance of `CryptHub`.