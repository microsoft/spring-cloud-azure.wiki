## API

### App
Apps are top-level objects that link together and contain configuration information for your packages, builds, deployments and more.

#### Operations

| Operation | Method | URL | Description |
| -- | -- | -- | -- 
| Get an app | GET | /apps/{name} | |
| Get env variables of an app | GET | /apps/{name}/env | |
| Get current deployment of an app | GET | /apps/{name}/current_deploy | |
| Get all deployment of an app | GET | /apps/{name}/deploys | |
| Roll back deployment to previous version | POST | /apps/{name}/deploys/roll_back | Roll back only change the deployment, not including env variables, service bindings and current build |
| Roll back deployment into a specific version | POST | /apps/{name}/deploys/{deployID} | |
  
#### Properties
| Name | Type | Description |
| -- | -- | --- |
| Name | String | PK. Name of apps |
| State | Enum | `Started`, `Stopped` |
| Created_at | datetime | The time with zone when the object was created.
| Updated_at | datetime | The time with zone when the object was last updated.
| Current_build | Build | FK |
| Current_deploy | Deployment | FK |

### Build

#### Operations

| Operation | Method | URL | Description |
| -- | -- | -- | -- 
| Get current build of an app | GET | /apps/{name}/current_build | |
| Trigger current build of an app | POST | /apps/{name}/current_build | Useful when build failed |
| Get all builds of an app | GET | /apps/{name}/builds | |
| Update current build of an app | PUT | /apps/{name}/current_build/{buildId} | |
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
| Created_at | datetime | The time with zone when the object was created.
| Updated_at | datetime | The time with zone when the object was last updated.

### Deploy

#### Operations

| Operation | Method | URL | Description |
| -- | -- | -- | -- 
| Get current deployment of an app | GET | /apps/{name}/current_deploy | |
| Get all deployment of an app | GET | /apps/{name}/deploys | |
| Roll back deployment to previous version | POST | /apps/{name}/deploys/roll_back | Roll back only change the deployment, not including env variables, service bindings and current build |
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
| Created_at | datetime | The time with zone when the object was created.
| Updated_at | datetime | The time with zone when the object was last updated.