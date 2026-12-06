# The 15-Factor App

The **15-Factor App** is a set of practices for building and running reliable, scalable cloud applications. It extends the original [12-Factor App](https://12factor.net/) with three additional concerns: telemetry, authentication and authorization, and API-first design. The name is associated with Kevin Hoffman's *Beyond the Twelve-Factor App*. Some articles number or name the extra factors differently; this note follows that extension's ordering. [Cloud Foundry: How Many Factors Are There Anyway?](https://www.cloudfoundry.org/blog/how-many-factors-are-there-anyway/)

These are guidelines, not Rails features or strict rules. A Rails application can apply them whether it is deployed as a monolith or as part of a larger system.

## The original 12 factors

### 1. Codebase — one codebase, many deployments

Keep the application in version control. Deploy the same codebase to development, staging, and production; environment differences should come from configuration, not separate copies of the code.

**Rails example:** Keep application code in one Git repository and deploy the same revision to each environment.

### 2. Dependencies — declare and isolate them

Declare every library the app needs so a new machine or build can install the same dependencies reliably.

**Rails example:** Add gems to `Gemfile` and commit `Gemfile.lock`; do not rely on a gem installed manually on the production server.

### 3. Config — store deployment-specific settings outside code

Keep values that change between deployments—credentials, service URLs, and feature settings—out of source code.

**Rails example:** Use Rails credentials or environment variables for secrets and database configuration. Never commit production passwords.

### 4. Backing services — treat them as attached resources

Databases, caches, queues, email providers, and object storage are resources the app connects to. Their connection details should be configurable so a resource can be changed without rewriting application logic.

**Rails example:** Read the database URL and Redis endpoint from deployment configuration instead of hard-coding hostnames.

### 5. Build, release, run — keep the stages separate

Build a deployable artifact, combine it with environment-specific configuration to create a release, then run that release. Keep releases identifiable and immutable so deployments are repeatable and can be rolled back.

**Rails example:** Build an image or release from a specific commit, run database migrations as a release task, then start the web process.

### 6. Processes — run the app as stateless processes

Web and worker processes should not keep durable user or job state in local memory or on their local disk. Processes can be restarted or replaced at any time.

**Rails example:** Store persistent data in the database or object storage, and use a shared session store if sessions must work across multiple web processes.

### 7. Port binding — expose services through a port

The application should provide its service by listening on a port, with the runtime or platform deciding how that port is exposed.

**Rails example:** Run Puma on the port supplied by the deployment environment, commonly `PORT`, instead of assuming a fixed public port.

### 8. Concurrency — scale by adding processes

Scale different kinds of work by running more processes, rather than making one process handle every responsibility.

**Rails example:** Run web processes for HTTP requests and worker processes for background jobs. Increase the number of either process type as its workload grows.

### 9. Disposability — start quickly and stop gracefully

Processes should start quickly and handle shutdown signals so they can be restarted, deployed, or scaled without losing work unnecessarily.

**Rails example:** Let Puma shut down gracefully and configure job workers to finish or safely release in-progress jobs when they receive a termination signal.

### 10. Dev/prod parity — keep environments similar

Reduce differences between development, test, and production in tooling, services, and deployment process. Smaller differences mean fewer surprises at release time.

**Rails example:** Use the same database engine locally and in production when practical, and run the app in a container or consistent toolchain.

### 11. Logs — treat logs as event streams

Write logs to standard output and let the runtime collect, store, search, and rotate them. The app should not depend on managing log files on its local disk.

**Rails example:** Rails' logger writes to the configured output stream; the hosting platform forwards those logs to its log service.

### 12. Admin processes — run administrative tasks as one-off jobs

Administrative work should use the same code and configuration as the app, but run as a separate, short-lived process.

**Rails example:** Run `rails db:migrate` or a data maintenance task as a release or one-off command, rather than hiding it in web-server startup.

## The 3 additional factors

### 13. Telemetry — make system behavior observable

A deployed app should report enough information to understand its health and behavior. Logs are useful, but metrics, health checks, and traces help identify performance problems and follow requests across services.

**Rails example:** Expose a health endpoint, track request latency and error rates, and include a request ID in logs. For distributed systems, instrument requests with tracing.

### 14. Authentication and authorization — verify identity and access

Authentication answers **who is making the request?** Authorization answers **what may they do?** Apply access checks consistently, including to background jobs and internal APIs where relevant.

**Rails example:** Authenticate users with an established session or identity provider, and authorize each action against the current user and requested record. Hiding a button in a view is not an authorization check.

### 15. API first — design interfaces before implementation

Treat an API contract as a product interface. Decide its inputs, outputs, errors, and compatibility expectations before or alongside implementation so clients and services can integrate predictably.

**Rails example:** Document a JSON API with an OpenAPI specification, agree on response and error formats, and use request tests to check that Rails endpoints honor the contract.

## A practical way to remember it

The first twelve factors guide how an application is built, configured, deployed, and run. The additional three emphasize how it communicates with clients, how operators understand it, and how it protects access.

For a Rails app, a useful starting checklist is: declare gems, externalize configuration, keep web and worker processes replaceable, run migrations as release tasks, send logs to the platform, monitor health, authorize every sensitive action, and document stable API contracts.

> The 15-Factor App is an extension of the 12-Factor App, not one universally governed standard. Use the principles that fit the application and its operating environment.
