## Preparation

Before to begin, you should clone the repository of VXDESIGN.STORE: Development Tools — [Containers](https://github.com/GUSAR1T0/VXDS-DEV-TOOLS/tree/master/Containers) and install [Docker](https://www.docker.com/).

## Docker in general points

### 1. How to build a container?

```console
# with cache
user@host:some_folder$ docker-compose build

# without cache
user@host:some_folder$ docker-compose build --no-cache
```

### 2. How to run a container?

```console
# with output
user@host:some_folder$ docker-compose up

# without output
user@host:some_folder$ docker-compose up -d

# with output and use required service
user@host:some_folder$ docker-compose up <service>

# without output and use required service
user@host:some_folder$ docker-compose up -d <service>
```

### 3. How to stop a container?

```console
user@host:some_folder$ docker-compose down
```

### 4. How to clear a container volume?

```console
# list of volumes
user@host:some_folder$ docker volume ls

# remove a volume
user@host:some_folder$ docker volume rm <volume>
```

## Microsoft SQL Server (MSSQL)

It is a base of the system for data storage. See above [how to work with the container](#docker-in-general-points).

### 1. How to run MSSQL Shell?

When running step is performed, you can run a special shell for MSSQL:

```console
user@host:mongodb$ docker exec -it mssql "bash"
container:bash$ /opt/mssql-tools/bin/sqlcmd -S localhost -U <user> -P "<password>"
```

## MongoDB

It is a base of the system for logs storage. See above [how to work with the container](#docker-in-general-points).

### 1. How to run Mongo Shell?

When running step is performed, you can run a special shell for MongoDB:

```console
user@host:mongodb$ docker exec -it mongodb mongo
```

### 2. How to run Mongo Express?

When running step is performed, you can open link via browser to watch and manage DB data:

> http://localhost:9611

## Camunda Server (with PostgreSQL and pgadmin)

It is a base of the system for asynchronous operations execution. See above [how to work with the container](#docker-in-general-points).

### 1. How to launch PostgreSQL Shell?

When running step is performed, you can run a special shell for PostgreSQL.

```console
user@host:camunda-server$ docker exec -it postgres-camunda psql -U sa -W -d master
```

### 2. How to launch pgadmin?

When running step is performed, you can open link via browser to manage DB data:

> http://localhost:9621

### 3. How to open Camunda Cockpit?

When running step is performed you can open link via browser to watch and work with BPMN flows:

> http://localhost:9221
