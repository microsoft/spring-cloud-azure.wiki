## API

### App
Apps are top-level objects that link together and contain configuration information for your packages, builds, deployments and more.

#### Operations

| Operation | Method | URL | Description |
| -- | -- | -- | -- 
| Get an app | GET | /apps/{name} | |
| Get env variables of an app | GET | /apps/{name}/env | |
  
#### Properties
| Name | Type | Description |
| -- | -- | --- |
| Name | String | PK. Name of apps |
| State | Enum | `Started`, `Stopped` |
| CreatedAt | datetime | The time with zone when the object was created.
| UpdatedAt | datetime | The time with zone when the object was last updated.
| Current_build | Build | FK |
| Current_deploy | Deployment | FK |

### Build

#### Operations

| Operation | Method | URL | Description |
| -- | -- | -- | -- 
| Get current build of an app | GET | /apps/{name}/current-build | |
| Trigger current build of an app | POST | /apps/{name}/current-build | Useful when build failed |
| Get all builds of an app | GET | /apps/{name}/builds | |
| Update current build of an app | PUT | /apps/{name}/current-build/{buildId} | |
| Get a build | GET | /builds/{id} | |
| Create a build | POST | /builds/ | |
| Update a build | PUT | /builds/{id} | |
| Delete a build | DELETE | /builds/{id} | |

#### Properties
| Name | Type | Description |
| -- | -- | --- |
| Id | int | PK. Build id |
| AppName | string | FK. |
| Source | string | Jar file path or git repo |
| DockerImage | string | docker image |
| Registry_credentials | String | | 
| State | Enum | `Building`, `Failed`, `Success` |
| Message | string | Error message when build failed | 
| CreatedAt | datetime | The time with zone when the object was created.
| UpdatedAt | datetime | The time with zone when the object was last updated.

### Deploy

#### Operations

| Operation | Method | URL | Description |
| -- | -- | -- | -- 
| Get current deployment of an app | GET | /apps/{name}/current-deploy | |
| Get all deployment of an app | GET | /apps/{name}/deploys | |
| Roll back deployment to previous version | POST | /apps/{name}/deploys/roll-back | Roll back only change the deployment, not including env variables, service bindings and current build |
| Roll back deployment into a specific version | POST | /apps/{name}/deploys/{deployID} | |

#### Properties
| Name | Type | Description |
| -- | -- | --- |
| Id | int | PK. Build id |
| AppName | string | FK. |
| DockerImage | string | docker image |
| Registry_credentials | String | | 
| Replicas | int | Number of instance | 
| Env_variables | string | All env variables including user-provided and service binding injected |
| Public | bool | Weather expose this deployment publicly |
| Type | Enum | `Normal`, `Sidecar` | 
| Message | string | Error message when build failed | 
| CreatedAt | datetime | The time with zone when the object was created.
| UpdatedAt | datetime | The time with zone when the object was last updated.

### Service Binding

Service bindings are relations between a service instance and an app; to use a service instance with an app, you must first bind them together.

#### Operations

| Operation | Method | URL | Description |
| -- | -- | -- | -- 
| Get all service bindings of an app | GET | /apps/{name}/service-bindings | |
| Get service binding of specific type under an app | GET | /apps/{name}/service-bindings/{type} | |
| Get service binding of specific type and name under an app | GET | /apps/{name}/service-bindings/{type}/{name} | |
| Create a service binding | PUT | /apps/{name}/service-bindings/{type}/{name} | Only one service of each type could be binding now |
| Delete a service binding | DELETE | /apps/{name}/service-bindings/{type}/{name} | |

#### Properties
| Name | Type | Description |
| -- | -- | --- |
| AppName | string |  |
| ServiceType | enum | Examples are `REDIS`,`SERVICE_BUS` |
| ServiceName | string | Name of azure service | 
| Data | string | Data for using this service such as credentials |
| State | enum | `ServiceNotFound`, `Disable` |
| CreatedAt | datetime | The time with zone when the object was created. |
| UpdatedAt | datetime | The time with zone when the object was last updated. |