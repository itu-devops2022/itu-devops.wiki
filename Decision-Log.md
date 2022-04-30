# Week 1
## Git and using GitHub
We chose to use git and GitHub, because most of the tutorials from the course and workflow is using git. There is also a familiarity factor in this decision, because we have all used git for years and this will help us to move quicker. Some members have experience with hg (mercurial) and find it has worse tools and less integrations than git has.

## AWS
We decided to use AWS as our server because one team member has free access. This allows us to work distributed, but test the website remotely.


# Week 2
## Programming language
We had a couple of recommendations from the course and we decided to try some of them out:
* **Crystal using Kemal** - We decided this was not the best option because we saw how little documentation, support and community there were around the framework and programming language. We would also have to learn a new templating language that in proprietary to the tech stack.
* **Go using Gorilla** - It had some nice properties like good support and tutorials, but the language is object oriented. We did not find many downsides, other than the complexity of the framework. Go has many advantages, like strict typing and is relatively performant
* **Ruby using Sinatra** - When comparing it to the other frameworks it was very minimalistic, and we would have to import other libraries to handle thinks like database support. It is meant to be used by small web applications and is useful for that, but compared to the other web frameworks we looked at, it was not as scalable and flexible in a nicely wrapped package.
* **Elixir using Phoenix** - It is performant and has a large community behind it. There are a lot of community provided tutorials and excellent documentation from the creators. The biggest downside we noticed was IDE support. While they are actively working on better support, some recent language changes are not updated in the language plugins and using those features will result in many errors that are actually false positives.

Another advantage of using Phoenix/Elixir is that the Phoenix framework is under the MIT License and therefore open for us to use, distribute derivatives and modify in any way we like. We are not safe from patent trolls, but we do not think for this project this will be a major issue.

From the Elixir/phoenix developers:
> "Elixir and Phoenix are fast. For example, [tests of Elixir’s performance](https://mlsdev.com/services/software-testing) show much better results during software testing services than those for Ruby, and Phoenix response times are measured in microseconds. Impressive, isn’t it? Speed matters a lot when we speak about user experience. It is great to see that the app reacts and responds quickly to all actions. Additionally, good performance helps to save energy and money." [source](https://mlsdev.com/blog/elixir-programming-facts-to-know-for-better-app-development)


## Database 
When deciding to pick a database we looked at the different options provided by Ecto the database layer shipped with Phoenix. Their recommendation is Postgres and since we have developer experience with this database and it is open source and has a huge development community behind it we decided this was the best choice.

## Docker
We chose to use docker because we are running different operating systems, and want to abstract this away. 
We don't yet have many good reasons, because the programming language already compiles to all major versions of the different operating systems. It seems to make things more complicated, and more prone to security issues, because we lock the dependencies and OS version. One good reason to use docker-compose is because we need to setup the environment on the computer where we have a separate database and the web application. Because we don't want to set it up manually, we create a compose file and let it do its magic.

Using docker will be useful if we in the future need to run different versions of the programming or some of the other dependencies like the database. We are trying to future-proof the application.

# Week 3
## Vagrant
We have an AWS instance and don't want to manually configure and setup the environment every time we move to a new provider or change the subscription/service. It will also make it easier to develop the application because we will get the same behaviour in the development environment and in production.

## API
We decided to implement our API in the endpoint /api/ and then internally redirect to it. The simulator can call `localhost:4000/latest` and if the request header accepts JSON then we map it to `localhost:4000/api/latest`. We do this in order to keep the api endpoints clean by placing them all in /api/ and in order to not duplicate our router and endpoints. We also want to run different pipelines depending on if the request is coming from a browser or the simulator, and Elixir lets us achieve this if we add /api/.

# Week 4
## Using Travis
Regarding CI/CD services, we were considering either TravisCI or GitHub Actions. We chose the former service due to it being older (mature) and having a larger community. GitHub Actions would also have been a good choice since we are already using GitHub as a SCM and it also provides prebuilt configuration pipelines (prevent reinventing the wheel). However, it is relatively new and did therefore not choose it. Furthermore, when GitHub Actions is getting more established over the years, it should be relatively easy to migrate from TravisCI to GitHub Actions: https://docs.github.com/en/actions/migrating-to-github-actions/migrating-from-travis-ci-to-github-actions.
The biggest problem we have faced yet is that we are limited by the travis trial period of 30 days with 10000 tokens. We might change to another CI if this becomes a problem.

## Migrating to a github organization
We have decided to migrate the repository to an organization because it gives us more flexibilty when setting up the CI/CD for the repository. We need admin access and it seems like the best way.

## Trying out DigitalOcean
We have decided to try out digital ocean because we want to test different solutions and the AWS instance seemed to make it complicated to set up vagrant and CI/CD. The difficulties stem from all group members not being able to access the server and ending up with one person doing the server management and the others doing the code updates. We might reevaluate this later, because it seems like the digital ocean instance has a very limited trial period.

# Week 5
## Fixing bugs in API
We've discovered a bug in our API during internal testing. We decided to fix it first so the simulator can test our implementation without any errors. The bug is connected with the password hashing mechanism and automatic database population. It simply times out as hashing took too much time. Our solution was to lower hashing standards and do not populate the database automatically. 

## Switching to DigitalOcean
It was discussed inside the team, the majority of people would like to use DigitalOcean instead of AWS. We decided to switch to this platform by creating a new branch with the refactored Vagrant file and setting up Travis pipeline there. It'll benefit our future work as many examples presented during the course are meant for DigitalOcean and people feel generally more confident with it. 


## Multiple droplets
We decided that our database and our server will be running on separate droplets, this will make it easier for us to keep our database persistent. Since we are running them on different droplets there is no need for us to use docker-compose any longer.

## Release strategy
We have decided to release at least once a week automatically, but more releases will be allowed and can be manually triggered. Every time we push something, the CI runs, and if the build was successful, we merge the changes into a release branch automatically. This branch is reserved for releases only and should ideally never be pushed to manually. Once a week (Sundays around 18:00) the release is automatically made from the release branch, meaning only code that actually goes through the pipeline. The release is numbered automatically after the current week number. While this is not ideal for a real project, it will be fine for the duration of our project. If more than one version is released a week, the releases will automatically get numbered after which number of release in that week it is.

# Week 6
## Adding monitoring to the system
We decided to follow slides and use Grafana and Prometheus. To be able to do it with Prometheus, we needed to use it with Elixir a plugin called [PromEx](https://hexdocs.pm/prom_ex/PromEx.html). There is [a short introduction on how it can be connected](https://grafana.com/blog/2021/04/28/get-instant-grafana-dashboards-for-prometheus-metrics-with-the-elixir-promex-library/). We use Discord as our community channel, so we added bots [Captain Hook
](https://top.gg/de/bot/916960367018651678) and [UptimeRobot](https://uptimerobot.com/). It helps us be informed about all problems and fix them quickly.
## Check website functionality of the group DeadlyDevops
The field with the URL wasn't provided at the time of exercises that week. After a few days, the link was added and merged to the main repo. The website doesn't perform very well. There is a link to the issue we've opened - [github.com/DeadlyDevops/minitwit/issues/1](https://github.com/DeadlyDevops/minitwit/issues/1).

# Week 7
## Software Quality, Maintainability & Technical Debt
We've been searching for the right tools to analyse Elixir. Unfortunately, it's not supported by [SonarQube](https://www.sonarqube.org/features/multi-languages/). We explored other tools like [Snyk](https://snyk.io/), [Codescene](https://codescene.com/) and [Codacy](https://www.codacy.com/). No major issues were detected. The main issue, that has been detected, is connected with the postgres image dependencies, but sadly we can't do much about it.
![](https://dawidwozniak.online/img/snyk.png)

Link to Codacy analyse: [app.codacy.com/gh/itu-devops2022/itu-devops/dashboard](https://app.codacy.com/gh/itu-devops2022/itu-devops/dashboard?utm_source=github.com&utm_medium=referral&utm_content=itu-devops2022/itu-devops&utm_campaign=Badge_Grade)

## Licence analyse
The licence of our code is [Apache License 2.0](https://github.com/itu-devops2022/itu-devops/blob/master/LICENSE). We used [scancode-toolkit](https://github.com/nexB/scancode-toolkit) to analyse our licence status but there were no problems detected with copyrights, package manifests & dependencies agreements etc..

## Software maintenance 
Our system implementation is done. Based on our observation, there are no errors because of our implementation or some missing features. However, we've been having problems with the app going down after about 2 days without any particular reason that we can find. Anyway, we aim to fix issues of ITU-MiniTwit as soon as possible, it means within 24 hours if it is not a super big issue that requires a big rewrite.

All the problems recorded on the charts [here](http://164.92.246.227/status.html) are the result of this issue. We're trying to find the solution but it doesn't seem trivial. 

# Week 8
## Logging into our system
We used Grafana to see logs of our system. It's available publicly. You can check our logs here: [http://157.245.21.206:3000](http://157.245.21.206:3000). In the future, developers can potentially find problems in their applications during and after development. Log messages can still help to localize problems. You can also search your log data and make more sense.

## Our SLA 
Our SLA is available in our repository under the link: [https://github.com/itu-devops2022/itu-devops/blob/master/sla.md](https://github.com/itu-devops2022/itu-devops/blob/master/sla.md).

# Week 9
## Perform a Security Assessment
Our security assessment and the result of the white hat attacks are available in our [Security assessment report](https://github.com/itu-devops2022/itu-devops/wiki/Security-assessment).

# Week 10
## Adding scaling to the project
We added Docker Swarm cluster to our ITU-MiniTwit applications our components run as services and can be scaled as needed. We don't scale the database. Scaling projects serves as a great model for organizational growth when it comes to inputs, outputs, processes, teams, and more. Scalability basically helps a project to adapt to a bigger scale than just the local context. It also means the concepts that you can use in a different context again. It is what you always should achieve. 

## Software maintenance
Unfortunately, nothing has changed compared to week 7.

# Week 11
## Workshop
We've worked on using even more advantages of Docker Swarm. Nothing significant happened. 

# Week 12
## Encoding our infrastructure setup
We've encoded our infrastructure with [Terraform](https://www.terraform.io/). As we've used DigitalOcean, so we needed to follow [this tutorial](https://github.com/itu-devops/itu-minitwit-docker-swarm-teraform) to get it working. 
## Report
This week, we also think how we approach the report and exam preparation.