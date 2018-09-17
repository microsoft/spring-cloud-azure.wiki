## Introduction

Spring is famous for dependency injection feature to help Java developer to build loose coupling system. Put simply, users just need to focus on abstraction provided by interface, then concrete instance of implementation will be ready for use. As cloud gain increasing popularity in recent year, combining the auto-scaling features provided by public cloud service and loose coupling with specific cloud vendor become another interesting challenge. Luckily, we have Spring Cloud, which provides tools for developers to quickly build some of the common patterns in distributed systems and micro-service driven architecture style. Some well-known are centralized configuration management via Spring Cloud config, service register and discover via Spring Cloud Discovery, message-driven via Spring Cloud Stream and distributed tracing and monitoring via Spring Cloud Seluth. Besides that, Spring Cloud could help build cloud native application much more easily. Then, let's move forward to see what's cloud native.

## Cloud native
Cloud Native is a style of application development that encourages easy adoption of best practices in the areas of continuous delivery and value-driven development. A related discipline is that of building 12-factor Apps in which development practices are aligned with delivery and operations goals, for instance by using declarative programming and management and monitoring. Spring Cloud facilitates these styles of development in a number of specific ways and the starting point is a set of features that all components in a distributed system either need or need easy access to when required. As I understand, when your application is cloud-native, it will become easy to migrate and operate in cloud service. 

### 12 Factor
1. **Codebase** - One codebase tracked in revision control, many deploys
2. **Dependencies** - Explicitly declare and isolate dependencies
3. **Config** - Store config in the environment
4. **Backing services** - Treat backing services as attached resources
5. **Build, release, run** - Strictly separate build and run stages
6. **Processes** - Execute the app as one or more stateless processes
7. **Port binding** - Export services via port binding
8. **Concurrency** - Scale out via the process model
9. **Disposability** - Maximize robustness with fast startup and graceful shutdown
10. **Dev/prod parity** - Keep development, staging, and production as similar as possible
11. **Logs** - Treat logs as event streams
12. **Admin processes** - Run admin/management tasks as one-off processes

## Microservice

## Spring Cloud Azure