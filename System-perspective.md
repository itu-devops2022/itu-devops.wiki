## Design (Code level design, functions, modules, …)
### Application Stack
The initial MiniTwit application was written in Python 2. Due to us having to take over the application, we needed to decide on a programming language and web framework to use for the application rewrite.

To decide on a language we wanted to evaluate some current good choices for and decided to test 4 different programming languages and their frameworks for the purpose of measuring their usefulness and suitability for our project. 

Below we have summarised our main findings, with more explained in our decision log [x]

|                 | Advantages   | Downsides |
| --------------- | ------------ | ------------- |
| Ruby & Sinatra  | Minimalistic <br> Ruby has a lot of documentation and a big community behind it | Not scalable <br> Not flexible <br> Needs many other libraries | 
| Crystal & Kemal          | Strongly typed       | (Almost) no documentation <br> Small community <br> Low support | 
| Go & Gorilla | Good documentation and tutorials <br> Large community <br> Good support <br> Scalable <br> Strict typing |           | 
| Elixir & Phoenix          | Performant <br> Good documentations and tutorials <br> Medium-sized community <br> Functional programming language <br> Easier to test       | There are some issues with language support in IDE        | 
 

Our main choice was to choose between Elixir and Go. When testing Go, we experienced problems with bugs that we had difficulty debugging. We chose Elixir based on testability and the support for the Phoenix web framework.

### Choosing a database
The choice of programming language and framework affected the choice of database because of the ORM (Object Relational Mapper) framework Ecto. Ecto’s recommendation is PostgreSQL and since we have developer experience with this database, it is open source, performant and has a large development community behind it, we decided it was the best choice.

### Entrypoint
To ease and simplify the running and setup of the application and database, we wrote an entry point script. This shell script will make sure that the database exists before running and will run the required commands in order to boot application.
For running tests, we need a different environment/configuration which is the case for writing a separate entry point script.

### System Design
Below we have created a diagram showing the module level design of the new MiniTwit application. This is modelled based on Elixir modules and are based on an MVC design pattern.

![image](https://user-images.githubusercontent.com/11473146/170468069-4fc624aa-164d-4c17-9ce5-e18d9ec01f2a.png)

The application can be partitioned into 2 main components: _MinitwitElixir_ and _MinitwitElixirWeb_.

_MinitwitElixir_ contains the main application file that gets called on program startup. This sets up the database connection, initiates the metrics and starts the web framework. It also contains the model of the application storing schemas for the users, followers and messages. These are used by the ORM to access items in the database through the Repo interface.

_MinitwitElixirWeb_ has mainly two responsibilities. The first is the functionality of networking. This consist of the Endpoint and Router. The Endpoint is the entry point for user requests and configures the pipeline where the requests go through before being processed in the application logic. The Router receives the requests via the Endpoint and maps the path in the request header to the appropriate handler.
The second functionality is the application logic stored in the different controllers. We have two different groupings of controllers. Those who handle api requests and those who handle browser requests. The API controller implements the logic and returns the specified json. The other controllers depends on a view and a templating language created by Phoenix to serve the html response sent to the browser.

## Architecture (High level infrastructure of software)
### Architecture overview
Below we have created a high level overview of the architecture of our Minitwit system. 
![image](https://user-images.githubusercontent.com/11473146/170468238-8ddc955d-4286-44c6-825e-c17b4a052b60.png)
The system comprises of several different components and these will in turn be specified more thoroughly in the upcoming sections. We as developers work on our machines and push code from our local to the GitHub hosted git repository. Whenever code is pushed to the master branch we build a docker image and deploy this to our Digital Ocean droplets. The user interacts with the application inside the docker container within the droplet. The simulator interacts in the same way with the application.

### VCS
The application we were taking over did not have any VCS (Version Control System) integrated. It was shared by sending copied files. Our initial action was to integrate the code base to a VCS. We chose Git and GitHub since it is by far the most prominent VCS. Furthermore, we decided to migrate the repository to an organisation because it gives us more flexibility when setting up the CI/CD for the repository. 

Below we have expanded the architecture view to show a more detailed view on the components on GitHub. We have the code stored in a repository and have some GitHub bots analyse the code and check code quality and dependencies. When the code is pushed to the master branch we run a GitHub Actions pipeline. The Actions are described in more detail in the CI/CD section below.
![image](https://user-images.githubusercontent.com/11473146/170468314-8f77d611-8b81-4adb-a12c-1882eabb967b.png)

### CI/CD Pipelines
To ease the action of deploying code to production, while ensuring stability and robustness we implemented an automated build and deploy pipeline. 
The technologies to choose between were either self-hosted solutions such as Jenkins or TeamCity, or CI/CD as a service solutions such as Travis CI or Github Actions. In order to not have additional artefacts to maintain, we chose CI/CD as a service. However, we had difficulty choosing between Travis CI and Github Actions. Travis CI is an older solution and therefore more mature compared to Github Actions. However, the latter is free, provides pre-built configuration pipelines, and we are already using GitHub. 

We started with a travis pipeline because of maturity, but the tokens ran out quite quickly. Travis is quite an expensive solution and we decided to migrate to Github Actions.

We have two different pipelines. The first pipeline starts on every push to the master branch. This pipeline includes in order unit testing, building and pushing an image to DockerHub registry, pushing to the release branch, and finally deploying by SSH to the virtual machine and running the most recent docker container. The second pipeline is scheduled to run every Sunday to make a weekly release.

### Infrastructure as code
We use Terraform for Infrastructure as code. We want to be able to store a configuration as code so we can put it in version control, easily reproduce the production environment and not have to manually configure the servers. We don’t want to be stuck at using a specific cloud vender, and Terraform makes it easier to change provider. The Terraform definitions also serve as documentation as to the structure of the application making it easy for all developers in the team to configure the system.

Below we have a diagram showing the structure of Terraform what depends on each other.
![image](https://user-images.githubusercontent.com/11473146/170468422-9a2eb2a8-20b8-492a-ad80-c815430fbe71.png)
Earlier we used the used of Vagrant for automating the process of setting up virtual machines. Terraform and Vagrant are different tools with different purposes, however, they share the common feature of setting up virtual machine. Terraform describes the infrastructure as code configuring service provider (and their corresponding virtual machines), whereas, Vagrant manages virtual machines[1].

### Containerisation & Virtual Machine Provisioning
Since the application stack has several dependencies, we need a mechanism that can abstract these dependencies so that running & testing the application will not become environment dependent. For this reason, we use Docker to containerise our application allowing it to run and be tested cross-platform. A registry in DockerHub is used so that when deploying the application on a remote machine it will be able to get the container image and run it. We chose Docker instead of other container technologies because it is the most popular in the industry.
![image](https://user-images.githubusercontent.com/11473146/170468498-0038edfe-1b07-4470-bdb0-8210933b819f.png)

Above we have a diagram of the current structure of our digital ocean instance. This is also depicting the current location of application containers, although this can change because we have the application deployed in a docker swarm. The main thing you will see is we have two droplets, a leader and a worker. The leader contains the Grafana instance, the Loki container, the Prometheus database and the Postgres database. These are constrained to only be on the leader droplet in the swarm. Both the leader and the worker contains application instances, and requests made are distributed round robin style to all instances.

Using a docker swarm also gives us a load balancer and automatic startup on failure. We also get rolling updates.

## Dependencies
### Application level dependencies
The Elixir programming language depends on the Erlang VM. It is distributed on multiple platforms and depends on the specific system level dependencies. Furthermore we depend on Elixir packages. Some are first level dependencies such as Phoenix and Ecto, where others are second level dependents of other packages. In total we have 59 Elixir package dependencies.

### System dependencies
Our application has a number of system level dependencies. We use docker to handle these and provide reproducible builds. We are dependent on the Linux (ubuntu) system used by the Elixir image hosted on DockerHub. We deploy our own image based on that, so DockerHub is another dependency. The docker image bundles all the system dependencies to run the application. We are dependent on the Postgres and 3 other Docker Images.

### Logging dependencies
For logging we depend on Grafana Loki and an open source Elixir package called LokiLogger. For visualisation we depend on Grafana.

### Metrics dependencies
For metrics we depend on the time-series database Prometheus. Metrics are gathered from the application using the Telemetry library for Elixir. To serve the Prometheus scraper we depend on the Elixir package PromEx. To visualise the metrics we depend on Grafana.

### Database dependencies
We depend on the PostgreSQL image hosted on DockerHub which in turn has a lot of dependencies. To connect to the database we depend on the ORM Elixir package Ecto.

### Version control dependencies
For version control we depend on GitHub and git as its underlying VCS technology. We depend on GitHub Actions for the CI/CD pipeline which tests, build, releases, pushes Docker images to DockerHub and deploys our application.

### DigitalOcean & Terraform
For infrastructure we depend on Digital Ocean and their droplets. We also depend on volumes and other technologies provided by Digital Ocean. For infrastructure configuration we depend on Terraform, which in our case depends on a Digital Ocean Space for storing the current state of the infrastructure.

## Important interactions of subsystems
While some of the high level interactions are described in the sections above, we have chosen two to go into more depth with.

### Database subsystem
The most central subsystem in our application is that of database interactions. The interactions between the MiniTwit application and the Postgres database works through the Ecto Elixir package. Ecto is an ORM that abstracts away the implementation of the database. We write queries by composing Ecto functions. This makes sure things like security against SQL injections are not possible. Ecto provides a Repo class where we can retrieve users, messages and who follows who from the database. This is also used when inserting new users and messages.

### Metrics subsystem
As described in the metrics dependencies section we depend on the Telemetry Elixir implementation. The metrics are updated for every requests relevant for business such as users registered, message posts, authorisation among others. We use Prometheus as pull-based monitoring and configured it to pull metrics from the application server every 15 seconds. It pulls the metrics by creating an API request in the /metrics endpoint.
Because of the default implementation of telemetry is that it resets when the application closes, we had to implement custom logic persisting the current metrics to our Postgres database. Prometheus stores the metrics at specific points of time and we are able to connect to this and visualise these using Grafana.

## Current state of the systems
### Codacy
We have added Codacy to the GitHub repository as a static analysis tool. We did this to get suggestions for our code quality and security vulnerabilities. Most of the critical issues in code we have written are readability based for example long lines. These are not concerning since the code fits in the editor on our computers and are not detrimental to the understanding of our code. The most issues was found in css files about styling. We do not consider these issues and have not had any focus on css during the project. Overall Codacy have given us a B for software quality. 

### Renovate
We added renovate to analyse our dependencies and remind us if any new versions exist. It should also alert if there is any security problems in the dependencies. We have some dependencies that should be updated and pull requests were made by Renovate for us. We have focused on the weekly tasks and not to update the minor and patch versions of lower level Elixir dependencies. It is still important to update all dependencies and we recognise that if the work was done outside an educational environment this is a requirement.

### CodeScene
First of which mainly informed us that our code is loosely coupled. It also showed that some of the sql files only uploaded was only changed by a single person potentially being a silo. Since the tool is only doing static analysis and doesn’t have context it is not able to recognise this is not a real problem.

### Snyk
There was only found low level issues, all connected to dependencies of Postgres.

## License compatibility with dependencies of the project
We chose the Apache 2.0 licence for our MiniTwit application. We chose this because it is a permissive license, while also protecting us from people putting in copyrighted code into our repository. It has no copy left requirement, so it allows others to use our code for proprietary use.

We ran the ScanCode toolkit to analyse the different licenses used in our project. The tool reported that we mainly depend on code that are under the MIT, Apache 2.0 and ISC license. These are all compatible with the license we have chosen. 
Some code was copy righted, but we expect this is a result of the author copy writing the code they have made in one of the dependencies we have in our project.
Some files where under unknown licenses and this should be concerning for a company wanting to sell a product.