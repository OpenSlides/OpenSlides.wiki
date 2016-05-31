# "Multi-Instance-Server"
This document describes a system which can run multiple OpenSlides
instances. The system includes a UI for managing the instances.

## Overview
The system consists of the following parts:

1. Process management: Based on systemd, the component provides an
REST-style interface to: Create, activate/deactive, remove und list OS
instances.
2. A docker image registry containing OS images.
3. A docker deamon,
4. Process management UI: Simple UI for component 1 which also uses data
from components 2./3. to help with correct instance parameters. Also,
this component will create docker volumes and containers.

An OS instance consists of the following parts:
- Docker volumes for persistent data:
  - User media and
  - database files
- Docker Image URL.. URL pointing to an OS docker image
- Configuration parameters like URL/HTTP instance Path, other OS
configuration which is needed to setup an OS instance

## Component 1: process management
This component manages the docker processes which run the OS instances.
Basically it is a systemd based system which run a docker daemon and
manages the docker processes using systemd units. Systemd Socket
Activation is used to automatically stop/start docker containers.
systemd-docker is used to stay track of docker containers (see II.).

### OS systemd units
An OS instance consists of the following systemd unit:

1. Socket Unit (for Socket Activation) - also see II-
2. Service Unit (manages the OpenSlide docker container) - also see II-
3. SFTP-Unit (to provide SFTP-access to user data - uses same volume as 2.)

### Interface
The component provides an HTTP-Restful-Interface
GET/PUT /state - return system data

```javascript
{
    "max_active_instances": 20,
    "disk": {
        "available": 10000, // (readonly)
        "used": 5000 // (readonly)
    },
    memory: {
        "available": 10000, // (readonly)
        "used": 5000 // (readonly)
    }
}
```


GET /instance/<ID> - returns instance data like
```javascript
{
    "id": "mfaoweifnmawef", // (readonly)
    "slug": "xyz_2016", // (readonly after creation)
    "image": "registry.openslides.de/openslides:2.1.3",
    "volumes": {
        "data": "c8ec531421....46927aaadb87fd0a4aadb1589ff",
        "media": "9168.....83150f8ec700cc509b62349554f268d3"
    },
    "config": {
        "initial_admin_password": "...", // (readonly after creation)
        "name": "<Veranstaltungsname>", // (readonly after creation)
        "description": "<Kurzbeschreibung der Veranstaltung>", // (readonly after creation)
        "date": "<Veranstaltungszeitraum>", // (readonly after creation)
        "location": "<Veranstaltungsort>", // (readonly after creation)
        "host": "<Veranstalter>" // (readonly after creation)
    }
    "active": true,
    "state": "running", // (also possible: "sleeping", "error", "inactive") (readonly)
}
```
POST /instance - create new instance

GET /instance - returns array of all instances

PUT/POST /instance/<ID> - update/create instance configuration

DELETE /instance/<ID> - backup and then remove instance

POST /instance/<ID>/setactive - set active state: ``{"value": true/false }``

## Component 4: Management UI
The management UI provides a simple UI for administrators to manage OS
instances on a single host. The following use cases are required:
- List instances and show their details and state
- Set instance set to "inactive"/"active"/"sleeping"
- Remove instance
- Download instance data (tarball with tarballs for each volume)
- Create instance
  - Choose from available OS images
  - User provides data for: Konferenzname, Ort, Datum, Ansprechpartner
  - System needs to create users for admin and creator
  - Roadmap: Choose DBMS (sqlite/postgresql)

# References

1. https://github.com/atmoz/sftp
2. https://developer.atlassian.com/blog/2015/03/docker-systemd-socket-activation/
3. http://container-solutions.com/running-docker-containers-with-systemd/