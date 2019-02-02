### Requirement
1. Application artifact upload and docker image build.
2. User could deploy application into kubernetes cluster with customized parameter such as replica, exposing publicly.
3. User could bind an app with specific azure service as resource.
4. User could check deployment history and revert to any version.

### Design goal
1. Scalable and stateless. Easily to be replicated.
2. Audit everything. Each update should be tracked. This is essential for troubleshooting and future billing.
3. Highly available.
