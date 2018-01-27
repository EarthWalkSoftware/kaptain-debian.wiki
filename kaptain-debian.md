### EarthWalkSoftware/kaptain-debian
_____________________

[Kaptain](http://kaptain.sourceforge.net/) is a universal graphical front-end tool for creating dialog-based interfaces for command-line programs, and an *API* for creating a graphical user interface for a command-line program without having to learn a programming language or how to embed a graphical library in an application.

When run as a standalone front-end dialog for command-line program execution, a simple script *grammar* is used to describe possible arguments for the program and [Kaptain](http://kaptain.sourceforge.net/) produces a graphical dialog for the user to configure command line arguments.

[Kaptain](http://kaptain.sourceforge.net/) is a [Source Forge](http://sourceforge.net) project.  For further details about *Kaptain*, it's capabilities, samples, links to documentation, and source code, visit the [Kaptain](http://kaptain.sourceforge.net/) development site: http://kaptain.sourceforge.net/  

**NOTE**:
The version of *Kaptain* used for the *kaptain-debian* container is a branch of the original version ( *0.73-2* ) of the source distribution from [mviereck/kaptain](https://github.com/mviereck/kaptain) at [GitHub](https://github.com). For more details about this release, refer to [mviereck/kaptain](https://github.com/mviereck/kaptain).  For an example how how it is used, refer to [mviereck/x11docker](https://github.com/mviereck/x11docker).  

### kaptain-debian

*kaptain-debian* creates a docker container built on the *Debian* Linux distribution.  The *kaptain-debian* container is designed using layered containers:

- *library/debian* - the Debian minimal base image,
- *earthwalksoftware/docker-debian-base* - basic system and utility packages,
- *earthwalksoftware/docker-debian-base-gui*, X11 (client) and supporting packages.

These inter-dependent containers form a basic X11 video display stack ready to be linked to the docker host display.

The *earthwalksoftware/kaptain-debian* docker container installs the *Kaptain* package and configures the container for use by a calling container.  The container exposes port *80*, allowing the container to be used in *API* (daemon) mode. The most straight forward use of *Kaptain* is to extend the Dockerfile from *earthwalksoftware/kaptain-debian*:

    FROM earthWalksoftware/kaptain-debian:latest  

then run the *kaptain* application (*/usr/bin/kaptain*) and pass the required options following the command.

_____________________
### Internal Documentation

Included in the container is a copy of the _man page_ (manual pages) and _info_ (information document).

#### manual pages (man)  

1. kaptain-debian is not running.  

    docker run --name=kaptain --rm -it earthwalksoftware/kaptain-debian man kaptain  

2. kaptain-debian is running (with --name=kaptain)  

    docker exec -it kaptain man kaptain  

#### information document (info)  
The _info_ document is a copy of the original Kaptain documentation.  

1. kaptain-debian is not running.  

    docker run --name=kaptain --rm -it earthwalksoftware/kaptain-debian info kaptain  

2. kaptain-debian is running (with --name=kaptain)  

    docker exec -it kaptain info kaptain  


