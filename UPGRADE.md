# OneDev 17.2 upgrade

Follow the upstream [Docker upgrade procedure](https://docs.onedev.io/upgrade-guide/docker-container), preserving PostgreSQL and `/opt/onedev`. The server migrates existing state on startup. PostgreSQL stays on 18 and the previously pinned agent is retained while compatibility is tested, rather than blindly moving a runner image.

Since 17.0.2 webhook signatures are HMAC-SHA256 of the raw body, not the shared secret. Update receivers first. See [incompatibilities](https://github.com/theonedev/onedev/blob/v17.2.0/server-product/system/incompatibilities/incompatibilities.md).

The product check must create a repository, trigger an actual trusted shell build, publish and retrieve its exact marker artifact, then repeat after upgrade and redeploy. Core API health or a connected agent alone is insufficient. Autoscaling stays disabled without a user-provided scoped project token; no Railway credentials are shipped to validation workers.
