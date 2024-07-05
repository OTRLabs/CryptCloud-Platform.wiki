# CryptCloud Platform

## Development of the CryptCloud Platform
### Architecture & Design:

#### Components & Modules
The `CryptCloud-Platform` consists of multiple `components`, each made up of `modules`.
These `components` are designed to be easy to `extend` and `develop` for different use cases.


## Components:

### Cloud Hosted Components
#### Component: [CryptCloud Core](#cryptcloud-core)
The base `component` is `CryptCloud-Core` is built with `Go` and `Kubernetes`.



#### Component: [CryptCloud UI]
The Web based dashboard `component` is `CryptCloud-UI`.
It communicates primarily with the `CryptCloud-Core` component to get data from the `CryptHub` and `CryptCloud` components.
##### CryptCloud UI - Built With: 
- **[gin-gonic/gin](https://github.com/gin-gonic/gin)**

### [Self Hosted Components](#self-hosted-components)
#### Component: CryptHub
The `component` is `CryptHub` - The core of the platform.
