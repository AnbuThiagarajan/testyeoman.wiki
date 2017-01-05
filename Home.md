# Welcome to HPE Docker Hub docs!

Want to use HPE Docker Hub for storing your image content inside HPE?  Well you've come to the right place. We look to offer R&D Teams inside HPE the ability to build, find and publish their images to use in Docker ecosystems.  HPE Docker Hub is an R&D IT sponsored service that leverages the best of HPE on HPE capabilities for hosting and managing container content.  We partner with Docker Inc., and HPE R&D teams working on Docker to get you the best working environment for storing your container images.

![HPE Docker Hub](https://avatars.github.hpe.com/u/3361?s=200)

## Topics

1. * [FAQ](FAQ.md)
1. * [Reporting Issues](#reporting-issues)
1. * [Service Availability](#service-availability)
1. * [Community Contributions](contributing.md)
1. * [Communication](#communication)
1. * [Docker Engine Configuration](Docker-Engine-Configuration.md)
1. * [Pushing images to HPE Docker Hub](Push-your-first-image.md)
1. * [Using official images](Using-official-images.md)
1. * [External Training](Docker-external-training.md)
1. * [Video Training](#intro-video)

## Reporting Issues

There are several ways in which you can report or ask for help with HPE Docker Hub.  We also encourage other Docker Hub users to reply and help whenever possible.

1. Report your issue on our [issue tracking repository](https://github.hpe.com/DockerHub/DTR-Issue-Track/issues/new).  Please follow the issue template and fill in your request, issue, or feature request.  Please remember to use labels to help best categorize your issue with us.

   [![image](https://media.github.hpe.com/user/34/files/25d3b8c6-711a-11e6-9ee4-a5fafc3a93ea)](https://github.hpe.com/DockerHub/DTR-Issue-Track/issues/new)

2. Tell us what you think or challenges your having on [HPE Connect Now](https://www.yammer.com/hpe.com/groups/hpedockerhub).

   [![image](https://media.github.hpe.com/user/34/files/879693b2-711a-11e6-8e7f-6eb0ec166339)](https://www.yammer.com/hpe.com/groups/hpedockerregistry) 

3. Tell us about it on flowdock.  If your using flowdock, you can find us in the [HPE Docker Hub](https://www.flowdock.com/app/hpe/docker-hub) flow.

   [![image](https://media.github.hpe.com/user/34/files/b514a090-711a-11e6-908a-ec5ba2ef4a2e)](https://www.flowdock.com/app/hpe/docker-hub)
   
## Service Availability

Our service is still provided in __BETA__.  We will continue to iterate and improve service capabilities and provide regular releases with latest updates and enhancements.  

### Service updates/upgrades

Downtime for service upgrades when required will be pre-announced in [HPE Connect Now](https://www.yammer.com/hpe.com/groups/hpedockerhub).  In general our release process will take an A/B deployment approach for upgrades/updates, and all efforts to minimize downtime will be made.

### Unexpected downtime

Unexpected downtime while in `BETA` will also be announced in [HPE Connect Now](https://www.yammer.com/hpe.com/groups/hpedockerhub).  We will provide users with best information available and regular updates when downtime occurs.

### Support team availability

Our service is actively supported M-F, 8-5 PST.  However, we will provide best effort support with our team when critical issues arise.

### High availability

HPE Docker Hub is hosted in `g4ihos` [Cloud V2 services](https://cloudportal.itci.hpecorp.net).  Currently the service is available in a multi zone, single site Helion Openstack V2 project.  The service is managed using [Docker Datacenter - UCP](https://docs.docker.com/ucp/overview/), a 6 node cluster has been established for high availabilty on all critical components.  We will grow the service as demand requires.

### Backups

Backups for all databases and object storage are maintained daily.  Only full restore will be provided in case of storage issue.  We are working on image based point-in-time restore, but it is not yet available.

### Postmortems

Previous outage history and postmortems can be found [here](Postmortems).

## Communication

Please review the following links for communications channels we will use to help users with our service.

* Connect and share with us on [HPE Connect Now](https://www.yammer.com/hpe.com/groups/hpedockerhub).
* Find us on [flowdock Docker Hub](https://www.flowdock.com/app/hpe/docker-hub) flow.
* Find us on [GitHub Enterprise](https://github.hpe.com/DockerHub), here you can find [roadmap information](https://github.hpe.com/DockerHub/roadmap) as well.

## Intro Video
[![HPE Docker Hub service intro](https://raw.github.hpe.com/DockerHub/dockerhub-docs/master/images/devops_day_5902.png)](https://irock.jiveon.com/videos/5902)
