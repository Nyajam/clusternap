# ClusterNAP

Cluster Snapshot

## About

The idea its a system to manage the (interested) changes of a server.
This script take the proposite of manage the changes of a vm's cluster. Where change the interfaces, zones, conections, storages...
After restore the, its recommends reboot the machine and don't include the disks of data (only the config).
I use this in CentOS 7, for reference of examples.

Not its a big thing, but ist an utilitie for your management (you can do the same only with zip or something).

- Author: Ildefonso Macarro Pueyo
- Mail: fusm7id@gmail.com
- Date: 13/12/2026
- Version: 0.0
- URL: https://github.com/Nyajam/clusternap


## How to install

First, you need the download the executable "clustermap". The location its irrelevant, but /bin/ its ok

Second, you need add the correct permissions for your enviroment:

``` sh
sudo chmod 550 /bin/clustermap
sudo chown root:root /bin/clustermap
```

Next, launch the installer (only create the directories):

``` sh
sudo clustermap install
```

With this, the installation are finished (used a sample).

### Pre-requisites

Bash and zip/unzip are required. I have tested this on RHEL 10, but it is compatible with RHEL 7 and its derivatives (and later versions).

## How to use

It need be root to use it.

You need set the directories (or files) are add for the snapshot in the config file: /etc/clusternap/config.txt

By sample:
- ELEMENTS_FOR_SNAPSHOT=/etc/iscsi /etc/hosts

The help its with:
``` sh
clustermap -h
clustermap --help
```

The guide are:

list -> list of all snapshots
take [NAME] -> take a snapshot, you can set a name, by default its an ID
restore <SNAPSHOT_ID> -> restore a snapshot, the ID can be a name
delete <SNAPSHOT_ID> -> delete a snapshot, the ID can be a name
last <NUMBER> -> limits stored snapshots to the last NUMBER created; use 0 to delete all

All sub-commands return a 0 for success and else for error (see the error will be return it)

### Problems

The operatión have a lock to atomize it. If you cut the operation before end or the system have a problem like a forceshutdown, remove the lock: /var/clusternap/clusternap.pid

First you can view if have other process with:
``` sh
sudo ps aux | grep clusternap | grep -v grep
```

### Directories

- /etc/clusternap/config.txt
- /var/clusternap/snapshots
- /var/clusternap/tmp
- /var/clusternap/clusternap.pid