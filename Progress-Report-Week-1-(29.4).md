## This Week
- studied docker-scripts
- studied and tested all docker-scripts containers shown in [https://github.com/docker-scripts/freedombox/issues/1](https://github.com/docker-scripts/freedombox/issues/1)
- Created Redis container for docker-scripts (https://github.com/docker-scripts/redis)
- Tested Redis container with Drupal and Drupal Redis Module
  - https://github.com/RadZaeem/myproject/
- Installed latest plinth (https://salsa.debian.org/freedombox-team/plinth) inside Debian VM in Virtualbox
- Tried install plinth in a docker container

## Unsolved Problems
- bind9 path fix (PR in progress)
- plinth containerization

## Next Week 
- continue study plinth code
  - Plinth uses Django, but during installation it also configures other packages like Apache2, LDAP, etc.
  - Naively `apt-get install plinth` within Dockerfile doesn't work, as plinth configures many services and systemd related packages.
- start containerizing plinth with docker-scripts