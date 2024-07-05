# CryptCloud Platform

## Development of the CryptCloud Platform
### Architecture & Design:

#### Components & Modules
The `CryptCloud-Platform` consists of multiple `components`, each made up of `modules`.
These `components` are designed to be easy to `extend` and `develop` for different use cases.


## Components:

### Cloud Hosted Components
> 
#### CryptCloud Core
The base `component` is `CryptCloud-Core` is built with `Go` and `Kubernetes`.
##### CryptCloud Core - Built With:
- **[go-chi/chi](https://github.com/go-chi/chi)** - Used to create REST APIs.
- **[Temporal](https://temporal.io)** - Used to handle workflows and tasks.
- **[loft-sh/vCluster](https://github.com/loft-sh/vcluster)** - Used to create fully functional `virtual Kubernetes` clusters - Each `vcluster` runs inside a namespace of the underlying k8s cluster. It's cheaper than creating separate full-blown clusters and it offers better multi-tenancy and isolation than regular namespaces. We will make use of `vcluster` where each `vcluster` is an instance of `CryptHub`.
- **[Postgres](https://www.postgresql.org)** - Used to store all the data required by the `CryptHub` and `CryptCloud` components.
- **[OpenTelemetry](https://opentelemetry.io)** - Used to monitor the `CryptCloud` components.
- **[DuckDB](https://duckdb.org)** - Used to store all the data required by the `CryptHub` and `CryptCloud` components.


#### CryptCloud UI
The Web based dashboard `component` is `CryptCloud-UI`.
It communicates primarily with the `CryptCloud-Core` component to get data from the `CryptHub` and `CryptCloud` components.
##### CryptCloud UI - Built With: 
- **[gin-gonic/gin](https://github.com/gin-gonic/gin)**

