## Preparation

Before to begin, you should clone the repository of VXDESIGN.STORE: Development Tools - [Containers](https://github.com/GUSAR1T0/VXDS-DEV-TOOLS/tree/master/Containers) and install [Docker](https://www.docker.com/).

## MongoDB

### 1. How to run a MongoDB instance without Mongo Express?

Change directory to relocate into container folder:

```console
user@host:Containers$ cd mongodb
```

Build container if it's needed:

```console
user@host:mongodb$ docker-compose build
```

Up container (without output):

```console
user@host:mongodb$ docker-compose up -d mongodb
```

Down container:

```console
user@host:mongodb$ docker-compose down
```

### 2. How to run a MongoDB instance with Mongo Express?

Change directory to relocate into container folder:

```console
user@host:Containers$ cd mongodb
```

Build container if it's needed:

```console
user@host:mongodb$ docker-compose build
```

Up containers (without output):

```console
user@host:mongodb$ docker-compose up -d
```

Down container:

```console
user@host:mongodb$ docker-compose down
```

### 3. How to run Mongo Shell?

When step _[1](#1-how-to-run-a-mongodb-instance-without-mongo-express)_ or _[2](#2-how-to-run-a-mongodb-instance-with-mongo-express)_ is performed, you can run a special shell for MongoDB:

```console
user@host:mongodb$ docker exec -t -i mongodb mongo
```

### 4. How to run Mongo Express?

When step _[2](#2-how-to-run-a-mongodb-instance-with-mongo-express)_ is performed, you can open link via browser to watch and configure DB data:

> http://localhost:9501

### 5. How to reset data storage?

First of all, down running container and remove data volume:

```console
user@host:mongodb$ docker-compose down
user@host:mongodb$ docker volume rm mongodb_mongo-data
```

After that, you can up container again.

## Microsoft SQL Server (MSSQL)

### 1. How to run a MSSQL instance?

Change directory to relocate into container folder:

```console
user@host:Containers$ cd mssql
```

Build container if it's needed:

```console
user@host:mssql$ docker-compose build
```

Up container (without output):

```console
user@host:mssql$ docker-compose up -d
```

Down container:

```console
user@host:mssql$ docker-compose down
```

### 2. How to reset data storage?

First of all, down running container and remove data volume:

```console
user@host:mssql$ docker-compose down
user@host:mssql$ docker volume rm mssql_mssql-data
```

After that, you can up container again.

## PostgreSQL

### 1. How to run a PostgreSQL instance?

Change directory to relocate into container folder:

```console
user@host:Containers$ cd postgresql
```

Build container if it's needed:

```console
user@host:postgresql$ docker-compose build
```

Up container (without output):

```console
user@host:postgresql$ docker-compose up -d
```

Down container:

```console
user@host:postgresql$ docker-compose down
```

### 2. How to reset data storage?

First of all, down running container and remove data volume:

```console
user@host:postgresql$ docker-compose down
user@host:postgresql$ docker volume rm postgresql_postgresql-data
```

After that, you can up container again.

### 3. How to launch console application?

First of all, up `postgresql` container. After that, execute command to launch `psql`.

```console
user@host:postgresql$ docker-compose up
user@host:postgresql$ docker exec -it postgres psql -U sa -W -d master
```

## Camunda Server

### 1. How to run a CamundaServer instance from master branch of [repository](https://github.com/VXDS-DEV-TOOLS/CamundaServer)?

Change directory to relocate into container folder:

```console
user@host:Containers$ cd camunda-server
```

Build container if it's needed:

```console
user@host:camunda-server$ docker-compose build
```

Up container (without output):

```console
user@host:camunda-server$ docker-compose up -d camunda-server-master
```

Down container:

```console
user@host:camunda-server$ docker-compose down
```

### 2. How to open Camunda Web page?

When Camunda is ready after step _[1](#1-how-to-run-a-camundaserver-instance-from-master-branch-of-repository)_, you can open link via browser to watch and work with BPMN flows:

> http://localhost:9201
