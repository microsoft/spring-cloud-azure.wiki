### Requirement
1. Application artifact upload and docker image build.
2. User could deploy application into kubernetes cluster with customized parameter such as replica, exposing publicly.
3. User could bind an app with specific azure service as resource.
4. User could check deployment history and revert to any version.

### Design goal
1. Scalable and stateless. Easily to be replicated.
2. Audit everything. Each update should be tracked. This is essential for troubleshooting and future billing.
3. Highly available.

### Key concepts

1. **App**. A long running application.
2. **Job**. A one time task.
3. **Binding**. Binding one app or job with specific azure service as resource.
4. **Deployment**. One deployment into kubernetes cluster, which has all configuration metadata.
5. **Namespace**. One logical cluster consisting microservice infrastructure service and user service. 

### Key Tradeoffs
1. One Service for all namespaces vs for each namespace.
   * **One for all**. Share one table. Easy to manage and do whole db statistics. Less concurrent db connections. But could have performance bottleneck when data keep increasing. Suffering from noisy neighbors who has a huge number of apps and deployments. 
   * **One for each**. Each namespace has its own table. Need some cooperation mechanism when do db schema change or whole statistics such billing.
2. Real deletion vs safe deletion vs lazy deletion.
3. Table join vs duplicate some column.

