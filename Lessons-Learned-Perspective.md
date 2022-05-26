## Evolution and refactoring
**we did not create a lot of evolution and refactoring though**

## Operation

### Containerisation
Using containerisation during development and testing has showed to reduce a lot of setup time. It enables to easily run applications on local machines because the developers do not have to think so much about dependencies of the project. Using Docker Compose we can locally run the entire system that is to be deployed to cloud services locally. In other projects we have experience how it setting up several technologies manually can be cumbersome. In this way Docker has become a useful tool. The use of DockerHub also makes it easy to deploy the entire codebase to the cloud which came handy in the CI/CD pipeline.

### Vagrant & Terraform
Vagrant took a lot of time to setup and our setup with it was flaky at best. We could not ssh into our machine using vagrant consistently, even when we could manually. 
Terraform is a great tool and we will gladly use it again. It made the whole experience of setting up machines and configuring them seamless and even when updating the infrastructure “it just worked™". We have not tried to change what cloud provider we use with Terraform, but it seems to be easy to change in the future.


### VSC & CI/CD Pipelines
Even though we wrote it in our agreement, we did not formally follow the merging strategy. Sometimes we would create branches and other times we would develop directly in the master branch. Surprisingly, this did not lead to merge conflict or wrongly overwriting files. This might be the result of us not being a large group and distributing the workload sparsely which meant low interference with each other’s work. However, the absence of such a merging strategy and pull request catalyses opacity in the team. Periodically, we had to explain within the group how we solved certain tasks in order for the other to take over. If we at least used pull requests (correctly) we would enforce ourselves to review and understand each other’s solution. This would introduce more transparency and enable the written solution for handover.

Sometimes we would experience that the deployed codebase contained bugs. The introduction of a CI/CD pipeline was useful since we could block any builds that would result in the MiniTwit system to crash. Additionally, the pipeline provided useful logs for debugging and resolving configuration errors. Obviously, the technology also allowed us to deploy frequently which would be more useful if we were a larger group that delivered more software evolution. Even though we did not use it, the rollback feature of Github Actions would be useful in the future since it is common in the industry to deploy code that breaks production.  

### Uptime monitoring
At the start of the simulator running we did not detect that the website had crashed. This caused a lot of users not to be registered and added 99% of the errors reported in the course graphs along with us loosing the original IP address submitted for the simulator.

Because we did not at that time have any monitoring we didn’t detect that the service was down. We did not want this to happen again and added a simple uptime detection service to check if the website was reachable. This is fully external to our software artefacts, and we did this to make sure we can detect if everything goes wrong. This was one of the most useful tools we had. At the end of the simulator running 99.8% uptime in the latest 24 hours and 97.0% uptime the latest 30 days. 


## Maintenance
### Monitoring
From a maintenance perspective we learned why monitoring would become important. During school project, we often find reasons for changes in the application by testing it individually and usability testing. Consequently, this does not provide a realistic environment in which the application will operate. Applying monitoring and simulation revealed how the former technique would not discover defects in the application. While we did not have real humans to evaluate for business reasons we acknowledges that monitoring is more suitable for receiving (indirect) feedback from users.

### Logging
The integration of logging into our system gave us insight about “the trap of mainstream”. Since the ELK stack was the most popular choice for logging, we blindly tried to integrate this into our system. However, the futile attempts to solve the performance issue of ElasticSearch indicated that another technology would be more appropriate in our case. 
We learned that instead of comparing logging to debugging, logging complements the use of debugging. This allowed us easily to spot where to start debugging (even though we still could not fix some errors regarding connection loss to the database).
