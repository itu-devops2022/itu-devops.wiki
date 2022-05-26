# Process' perspective

## Team organization

We organize our team into one group. All members work on all aspects of the project - frontend, backend and DevOps. We all share knowledge and have a full system picture in our minds.

Our primary channel of asynchronous communication is a Discord server. Thanks to **Uptime Bot** we are notified the latest 15 minutes after our website is down. If we work collectively on some important aspect of the website, we usually meet in person.

## Organization of our repositories

Our project contains two repositories put in the GitHub organization called **itu-devops2022**:

- Our main repository [itu-devops](https://github.com/itu-devops2022/itu-devops)
- Our version of the library [logstash-json](https://github.com/itu-devops2022/logstash-json) forked from [the original repository](https://github.com/svetob/logstash-json).

At the beginning of the project, we made the conceptual decision to store everything in one repository to avoid confusion, forking and breaking our project into too many pieces. However, we decided to fork mentioned above framework to update dependencies. It's the only change we made.

Our main repo contains all website parts. This approach has many advantages:

- Avoiding of creation complicated links between different repositories to create easily a local environment and test interdisciplinary changes,
- New changes reviewers can see all changes in one place,
- The project builds are easier to maintain (one stage build - one build result).

## CI/CD chains

Our CI/CD process is integrated directly with our repository and DigitalOcean through **GitHub Action**.

![](https://dawidwozniak.online/CI_CD.png)

Essentially, we have four steps. We run our automated tests first, then we build and push our docker to DigitalOcean. Finally, we add our changes to the release branch (automatically created) and trigger re-deploy on DigitalOcean.

The CI/CD pipeline is triggered every time when we push to master.

We also use **GitHub Action** to automatically create a release. They are created every 7 days without human interaction.

## Branching strategy

In one of the first weeks since the project started, we've created a few rules to our [Distributed Workflow](https://github.com/itu-devops2022/itu-devops/wiki/Distributed-Workflow). In this section, we review our agreement with reality.

Our distributed development workflow is the centralized workflow. One repository can accept code, and everyone synchronizes their work with it. A number of developers are nodes — consumers of that hub — and synchronize with that centralized location. The main branch of this repo is **master**. We agreed noone can push directly to this branch. In reality, if we worked together and we were sure our changes worked correctly, we pushed directly to master with the oral approval of other project members. We opened a pull request to change code if we were working asynchronously. Some pull requests were also opened by **[Renovate bot](https://github.com/apps/renovate)** it helped us to keep our dependencies up to date.

Any contributor to the project could create a branch and propose the change. The name of the branch and commits should be meaningful. The most convenient way to name branches turned out to be names of the feature we worked on. Some branch name examples are _loki_, _logging_ or _minitwit-tests_.

We agreed to use the **squash and merge** strategy. It wasn't the best choice. Usually, our pull requests have more than one commit and wanted to keep this history when we merge to master. Therefore, we used mainly the strategy **creating a merge commit**.

Anyone can contribute to the project following the rules described above. Only project authors (our group) can merge the pull request to master branch. We haven't had any external contributors.

## Development process and tools supporting it

As our organization board, documentation place and the way to track progress on open tasks, we used features embedded in GitHub.

- We use **issues** as backlog things to do. When a thing is done, we close the issue.
- We use **Wiki** to keep our documentation, including decision and week logs.

As we mentioned earlier, we used also **GitHub Action**, **Discord**, **Renovate bot** and **Uptime Bot** to make our development easier.

In case, someone starts working on this project, they should follow the instructions in the README file and then step by step embrace the project.

## Monitoring and logs

We decided to use Grafana and Prometheus. To be able to do it with Prometheus, we needed to use it with Elixir a plugin called PromEx. Our logs do not contain any extra information but we can see incoming requests and response codes, exceptions and build steps.

## Brief results of the security assessment

We performed our security assessment according to industry standards. The best brief our report summary is the risk assessment matrix.

| Problem                  | Privacy Risk | Security Risk | Availability Risk | Recovery Risk | Estimated Total Risk |
| ------------------------ | ------------ | ------------- | ----------------- | ------------- | -------------------- |
| Lack of SSL Certificate  | High         | High          | None              | None          | Medium               |
| SQL Injection           | Medium       | High          | Medium            | Low           | High                 |
| DDoS Mitigation Services | Low          | Low           | High              | High          | Medium               |
| Password policy          | Medium       | Medium        | None              | None          | Low                  |
| Backup policy            | Low          | Low           | Low               | High          | Low                  |

## Strategy for scaling and load balancing
We have two different scaling strategies, horizontal and vertical scaling. Our architecture allows us to use both. We can change the size of the droplets in using our Terraform definitions, resulting in vertical scaling. We can also add more worker droplets and add them to our swarm and deploy application to them.
 
One limitation is that we always store the database on the leader node. This means that all database requests needs to go through this and means vertical scaling is most suitable for the leader droplet, while the worker droplets will be better scaled using horizontal scaling.
