# On containers in SysMon

**SysMon** is, at its core, a wrapper for a container engine - more specifically, for **Docker** and **Podman**. Thus, instead of relying on a custom operation schema, our app relegates the tasks necessary for the containers' continued operation to a tried-and-true system.

This has several advantages, for instance:
- The resulting product inherits its reliability from the selected set of internals, which in our case is indeed quite high.
- Both supported engines already possess mountains of documentation and a notable following, making troubleshooting a breeze.
- Several quirks of the underlying systems can be used to further increase user experience.

The last point concerns an array of possibilities which we shall discuss in order.

# API compatibility

Both **Docker** and **Podman** expose a well-documented REST API, which **SysMon** utilizes to request operations in lieu of the user. The benefit of this approach is twofold:
1. A user inexperienced with either system's inner workings can rely on our wrapper to complete the necessary tasks, sparing them the technical details.
2. An advanced user can rely on the side more prone to issues to be well-documented, making problems with deployment easier to understand and fix.

The former can be achieved thanks to SysMon's GUI, with an example container deployment process illustrated below.

## Simplicity of use (GUI).

(Example interface for container deployment should go here - or after the "containers" section ends)

# Image compatibility

SysMon is an extension of the systems it wraps, imposing no limitations on which images are used with either engine, as long as they are compatible with it. For instance, should we wish to build an application or, say, deploy a database we need only choose the right image and then relegate the configuration to our system.

In another example, we may wish to use a PyTorch Docker image in order to train a model of our choice. SysMon allows us to select the image, configures the container for us, and, assuming the creation process encountered no problems, lets us proceed with training.

# Docker Compose

Docker's **Compose** functionality is compatible with the APIs of both of the abovementioned container engines, allowing SysMon to further streamline the container creation process by automatically generating a compliant file and passing it to the chosen system, as illustrated on the diagram below.

```mermaid
sequenceDiagram
    title SysMon - Container Deployment

Frontend->>+Backend : POST /v1/containers
Backend->>+Auth : GET /v1/auth/validate
Auth-->>+Backend : 200 OK or 401 Unauthorized
Backend->>+Backend : Inject Compute Group resource limits
Backend->>+Backend : Insert approved Storage Group host paths
Backend->>+Backend : Generate docker-compose.yml
Backend->>+Engine : POST /containers/create
Engine-->>+Backend : 201 Created {Id}
Backend->>+Engine : POST /containers/{Id}/start
Engine-->>+Backend : 204 No Content
Backend-->>+Frontend : 201 Created Location: /v1/containers/{containerId}

Frontend->>+Backend : GET /v1/containers/{containerId}/telemetry
Backend-->>+Frontend : 200 OK (event stream)
```

(Message schemas should be used sparingly. What is the type of a Docker image?)

# Closing remarks

(Depending on the ordering of parts, these should either mention the prerequisites of container creation - for compute/storage groups - or emphasise the "wrapper-like" nature of SysMon - for LLM orchestration.)
(If put last, this could be a good enough recap.)
