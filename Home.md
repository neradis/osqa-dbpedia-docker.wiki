# the osqa-dbpedia-docker wiki

## project structure and rationale
We currently import into this Docker project an osqa fork that holds the adjustments
to OSQA for the DBpedia use case as well as tweaks to circumvent bugs. The submodule
directory is currently directly mounted as volume into the app container, allowing 
easy testing of the effect of additional tweaks. (i.e. changes do the `osqa-dbpedia`
subdirectory will either be picked up immediately (if recognised by Djangos debug mode
or after a new recreation of the containers with `docker-compose up`, no need to rebuild
images for that).

This outer Docker-containerisation aims to allow testing of new modifications on a local
machine in an environment almost identical to the one that will be used by production.
Also, having well defined container and service description will ease the process of
moving the QA-service to another host if that needs to be done in the future.

Utilization of docker-compose allows to clearly document the longer list of `docker run`
invocations to have the RDBMS container and the app container properly orchestrated. It
also eases the process to start and stop them as a unit.

## useful CLI commands

get it up and running:

`docker-compose up`
(invoke in the project root dir)


remove the app and RDBMS container, then remove all unused volumes to ensure a new `docker-compose up` invocation starts with a blank database:

`docker-compose rm -f && docker-volumes list | perl -ne 'print "$1\n"  if /^\s*(\S+)/ && $. > 2' | xargs docker-volumes rm` 
(`perl` required (tested with 5.18); invoke in the project root dir)