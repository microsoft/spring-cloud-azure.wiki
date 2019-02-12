## API

### App
Apps are top-level objects that link together and contain configuration information for your packages, builds, deployments and more.

#### Operations

| Operation | Method | URL | Description |
| -- | -- | -- | -- 
| Get an app | GET | /apps/{name} | |
| Get env variables of an app | GET | /apps/{name}/env | |
| Get current build of an app | GET | /apps/{name}/current_build | |
| Get all builds of an app | GET | /apps/{name}/builds | |
| Update current build of an app | PUT | /apps/{name}/current_build/{buildId} | |
| Get current deployment of an app | GET | /apps/{name}/current_deploy | |
| Get all deployment of an app | GET | /apps/{name}/deploys | |
| Roll back deployment to previous version | POST | /apps/{name}/deploys/roll_back | Roll back only change the deployment, not including env variables, service bindings and current build |
| Roll back deployment into a specific version | POST | /apps/{name}/deploys/{deployID} | |
  
#### Property
| Name | Type | Description |
| -- | -- | --- |
| Name | String | PK. Name of apps |
| Created_at | datetime | The time with zone when the object was created.
| Updated_at | datetime | The time with zone when the object was last updated.
| Current_build | Build | FK |
| Current_deploy | Deployment | FK |

