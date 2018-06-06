... startup instructions [here](https://orientdb.com/docs/last/)

Install (via docker)

    docker run -d --name orientdb -p 2424:2424 -p 2480:2480 -e  ORIENTDB_ROOT_PASSWORD=root orientdb:latest

    Unable to find image 'orientdb:latest' locally
    latest: Pulling from library/orientdb
    ff3a5c916c92: Pull complete 
    a8906544047d: Pull complete 
    ae9db8d675e1: Pull complete 
    2f6e3aeb46e2: Pull complete 
    52f38b1b7a52: Pull complete 
    Digest: sha256:f015ab80cedd2e781644ad76550b47b85a6bc03eed780b1ce850535de5dcb678
    Status: Downloaded newer image for orientdb:latest
    a95f71f30e1fa61fb76e6ae2137ab263d81c8fafb37c1e7e51e4472951f9d30f

Looks like it installed the image:

    docker images
    REPOSITORY                      TAG                                                                    IMAGE ID            CREATED             SIZE
    orientdb                        latest                                                                 4b1b9650f2c1        5 hours ago         143MB
                                                        
Trying to run

```
 docker run orientdb
           .                                          
          .`        `                                 
          ,      `:.                                  
         `,`    ,:`                                   
         .,.   :,,                                    
         .,,  ,,,                                     
    .    .,.:::::  ````                                 :::::::::     :::::::::   
    ,`   .::,,,,::.,,,,,,`;;                      .:    ::::::::::    :::    :::  
    `,.  ::,,,,,,,:.,,.`  `                       .:    :::      :::  :::     ::: 
     ,,:,:,,,,,,,,::.   `        `         ``     .:    :::      :::  :::     ::: 
      ,,:.,,,,,,,,,: `::, ,,   ::,::`   : :,::`  ::::   :::      :::  :::    :::  
       ,:,,,,,,,,,,::,:   ,,  :.    :   ::    :   .:    :::      :::  :::::::     
        :,,,,,,,,,,:,::   ,,  :      :  :     :   .:    :::      :::  :::::::::   
  `     :,,,,,,,,,,:,::,  ,, .::::::::  :     :   .:    :::      :::  :::     ::: 
  `,...,,:,,,,,,,,,: .:,. ,, ,,         :     :   .:    :::      :::  :::     ::: 
    .,,,,::,,,,,,,:  `: , ,,  :     `   :     :   .:    :::      :::  :::     ::: 
      ...,::,,,,::.. `:  .,,  :,    :   :     :   .:    :::::::::::   :::     ::: 
           ,::::,,,. `:   ,,   :::::    :     :   .:    :::::::::     ::::::::::  
           ,,:` `,,.                                  
          ,,,    .,`                                  
         ,,.     `,                                              VELOCE  
       ``        `.                                                          
                 ``                                       www.orientdb.com
                 `                                    

2018-06-06 11:37:03:358 INFO  Detected limit of amount of simultaneously open files is 1048576,  limit of open files for disk cache will be set to 
2018-06-06 11:37:03:397 INFO  Loading configuration from: /orientdb/config/orientdb-server-config.xml...
2018-06-06 11:37:03:987 INFO  OrientDB Server v3.0.1 - Veloce (build d31da1499f29f04af751d0a8ad108152b2593c8b, branch develop) is starting up...
2018-06-06 11:37:04:035 INFO  2099388416 B/2002 MB/1 GB of physical memory were detected on machine
2018-06-06 11:37:04:036 INFO  Soft memory limit for this process is set to -1 B/-1 MB/-1 GB
2018-06-06 11:37:04:041 INFO  Hard memory limit for this process is set to -1 B/-1 MB/-1 GB
2018-06-06 11:37:04:042 INFO  Path to 'memory' cgroup is '/docker/4e9b5016502e896a8c8475c99f2068d1ea93ff7657a40d7e2bd55726b90179c8'
2018-06-06 11:37:04:049 INFO  Mounting path for memory cgroup controller is '/sys/fs/cgroup/memory'
2018-06-06 11:37:04:050 INFO  Can not find '/sys/fs/cgroup/memory/docker/4e9b5016502e896a8c8475c99f2068d1ea93ff7657a40d7e2bd55726b90179c8' path for memory cgroup, it is supposed that process is running in container, will try to read root '/sys/fs/cgroup/memory' memory cgroup data
2018-06-06 11:37:04:051 INFO  cgroup soft memory limit is 9223372036854771712 B/8796093022207 MB/8589934591 GB
2018-06-06 11:37:04:055 INFO  cgroup hard memory limit is 9223372036854771712 B/8796093022207 MB/8589934591 GB
2018-06-06 11:37:04:057 INFO  Detected memory limit for current process is 2099388416 B/2002 MB/1 GB
2018-06-06 11:37:04:063 INFO  JVM can use maximum 1979MB of heap memory
2018-06-06 11:37:04:064 INFO  Because OrientDB is running inside a container 256m of memory will be left unallocated according to the setting 'memory.leftToContainer' not taking into account heap memory
2018-06-06 11:37:04:066 WARNI Not enough physical memory available for DISKCACHE: 2,002MB (heap=1,979MB). Set lower Maximum Heap (-Xmx setting on JVM) and restart OrientDB. Now running with DISKCACHE=256MB
2018-06-06 11:37:04:067 INFO  OrientDB config DISKCACHE=256MB (heap=1,979MB os=2,002MB)
2018-06-06 11:37:04:075 WARNI The sum of the configured JVM maximum heap size (2075918336 bytes) and the OrientDB maximum cache size (268435456 bytes) is larger than the available physical memory size (com.orientechnologies.common.jna.ONative$MemoryLimitResult@62bf4677 bytes). That may cause out of memory errors, please tune the configuration up. Use the -Xmx JVM option to lower the JVM maximum heap memory size or storage.diskCache.bufferSize OrientDB option to lower memory requirements of the cache.
2018-06-06 11:37:04:089 INFO  Databases directory: /orientdb/databases
2018-06-06 11:37:04:136 INFO  Creating the system database 'OSystem' for current server
2018-06-06 11:37:04:548 INFO  Storage 'plocal:/orientdb/databases/OSystem' is created under OrientDB distribution : 3.0.1 - Veloce (build d31da1499f29f04af751d0a8ad108152b2593c8b, branch develop)
2018-06-06 11:37:07:114 INFO  Listening binary connections on 0.0.0.0:2424 (protocol v.37, socket=default)
2018-06-06 11:37:07:119 INFO  Listening http connections on 0.0.0.0:2480 (protocol v.10, socket=default)

+---------------------------------------------------------------+
|                WARNING: FIRST RUN CONFIGURATION               |
+---------------------------------------------------------------+
| This is the first time the server is running. Please type a   |
| password of your choice for the 'root' user or leave it blank |
| to auto-generate it.                                          |
|                                                               |
| To avoid this message set the environment variable or JVM     |
| setting ORIENTDB_ROOT_PASSWORD to the root password to use.   |
+---------------------------------------------------------------+

Root password [BLANK=auto generate it]: 
2018-06-06 11:37:09:001 INFO  Installing dynamic plugin 'orientdb-etl-3.0.1.jar'...
2018-06-06 11:37:09:016 INFO  Installing dynamic plugin 'orientdb-studio-3.0.1.zip'...
2018-06-06 11:37:09:019 INFO  ODefaultPasswordAuthenticator is active
2018-06-06 11:37:09:022 INFO  OServerConfigAuthenticator is active
2018-06-06 11:37:09:028 INFO  OSystemUserAuthenticator is active
2018-06-06 11:37:09:030 INFO  [OVariableParser.resolveVariables] Property not found: distributed
2018-06-06 11:37:09:043 WARNI Authenticated clients can execute any kind of code into the server by using the following allowed languages: [sql]
2018-06-06 11:37:09:047 INFO  OrientDB Studio available at http://172.17.0.3:2480/studio/index.html
2018-06-06 11:37:09:048 INFO  OrientDB Server is active v3.0.1 - Veloce (build d31da1499f29f04af751d0a8ad108152b2593c8b, branch develop).root
```

Its hanging here, the Virtual box is showing ~50% CPU - maybe this is the server running and we connect clients from outside the server?


