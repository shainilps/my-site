+++
date = '2026-11-24T00:00:00+05:30'
draft = false
title = 'Postgres: read replica'
tags = ['postgres', 'database']
+++

Just as much as I love OS internals, I also love Databases. Stateful systems such as
these are the reason you don't build distributed systems for your backend services.
distributed systems are generally hard, well the fair word would be it's a tradeoff mostly.
you can't design something perfect for everything. though we are not gonna talk
about distributed systems in this one. as the title says we are gonna look into postgres
read replicas.

I always heard about a lot of companies scaling to millions with just a master-slave pattern
with postgres (only effective if you are a read heavy system). The concept is very simple:
you make multiple copies of data for two reasons, one is as a backup, another is reducing the
load on the main server by using the replica server as a source of information. This is effective
when you are only reading from replicas instead of writing. when you write to a replica
postgres will reject it outright. Let's think that hypothetically it doesn't, then what? Then what
will happen is pretty simple, you get the data consistency problem. you write to two nodes
simultaneously, then you have two separate states conflicting with each other. that's why read
replicas are one effective way to do this. you write to the main server, that sends the data
to the replicas, replicas just update themselves and answer the read queries. Though this has a
little tradeoff, that is a replica may take some time to update its data, so a read right before that
window ends will give old data from the replica even though the state is updated on the main server. that is not
acceptable in most systems. we do have methods to avoid this.

As I said postgres replication is a type of distributed system where there is only a single leader
and no built in consensus. What I mean here is suppose your primary server dies, then the replicas
will wait forever to receive something and your database will fail for writes. whereas a consensus
based distributed system will let one of the replicas take over as the leader and will work without any
issue. but again we already have solutions to this. people have made systems that will let postgres
work with consensus. one example would be `Patroni`.

Now how does a postgres read replica get the data? Postgres usually does operations via the Write Ahead Log System.
Well in simple words there are a few issues with data systems. suppose you have some transaction that deals with
updating a user's name and also one of his addresses. These two things can be stored in separate tables,
let's say user and address. Now when you do this query postgres may crash right after updating the user
data. If this happens then your data is corrupted. A database system should guarantee this kind of
consistency. In order to solve this, people invented a method of writing the operation to a file before doing it.
example: instead of doing the operation outright you write to a file "i need to update user 01's name and his address
afterwards". If the log succeeds then that operation is a success. you can tell the client the operation is done even
at that point, because postgres will guarantee that the logged operation will happen no matter what. now even if
postgres crashes it can recover, read the log and do the operation one more time. basically replaying the log.

This WAL is the one that gets shared with the replicas. You send the WAL to every replica, they replay the log
and find themselves at the same position as the primary. These logs can be of two types. One is Logical, another is Physical.
In physical replication you share the log as it is. whatever bytes are stored in your log file you just share them. You don't know what operation that
performs, it's up to the standby/replica to figure that out. Now logical replication is another type of replication log.
here the raw operation bytes are not shared as they are. Let's say you want to receive a log of one table's updates. with
logical replication you can receive the log for only that one table. There is also one more advantage in this, suppose
your replica is an older version than the primary. Now two versions can have different encoding schemes, so physical replication may
fail here but logical replication won't fail because it gives the data as sql operations. Creatively, even our app can listen on
this log to do some application level operation when data gets modified in a certain table, instead of polling that table for updates
with a select query, which is slow.

Now let us set up a physical replication with docker compose.

Let us understand some pieces you need to know in order to understand the steps:

**LSN**: Log Sequence Number generally looks like 16/B374D848. high 32 bits/low 32 bits. first one is the 4 GiB
chunk of WAL you are in and second one is the byte offset inside that chunk. (on disk this chunk is split into
16 MB segment files.)

**Replication Slot**: there are two types of slots, logical and physical. a bookmark on the primary that says
how far you have read. it exists because a consumer can disconnect and reconnect later and resume exactly where
it left off.

**Publication**: you don't need a publication for physical replication. this exists for logical replication and is
used to control what you will get in logical replication. You can make multiple publications like
publication A of table1, table3 and publication B of table2. This way you separate out the WAL for the consumer.

Now one more important thing we will learn: how do you run postgres as a replica? That was the first question
that came to my mind when I started learning about it. Because I wanted to know how postgres knows if it's
a primary or a replica. Well they really made it out of the config, one obvious answer. there is a command that lets you
copy files and WAL from the primary, and it saves the configuration of how you connected to the primary along with the data.
so a config file gets written along with the data that says what you are and how to connect. the command
is only run once, after that you just start postgres directly as a normal one. The data itself decides that with the config.

A simple physical replication setup of two postgres instances:

`docker-compose.yaml`

```yaml
services: # primary
  postgres:
    image: postgres:17
    container_name: pg-replica-source
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    ports:
      - "5433:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init-primary.sh:/docker-entrypoint-initdb.d/init-primary.sh:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d app"]
      interval: 2s
      timeout: 3s
      retries: 20

  replica: # standby: read-only copy of the primary
    image: postgres:17
    container_name: pg-replica-standby
    depends_on:
      postgres:
        condition: service_healthy
    user: postgres
    environment:
      PGPASSWORD: repl
      PGDATA: /var/lib/postgresql/data/pgdata
    ports:
      - "5434:5432"
    # First start: copy the primary, then run as a standby.
    #   -X stream  also stream WAL written during the copy
    #   -R         write standby.signal + primary_conninfo
    #   -C -S      create and use physical slot "replica_slot" on the primary
    entrypoint:
      - bash
      - -c
      - |
        if [ ! -s "$$PGDATA/PG_VERSION" ]; then
          pg_basebackup -h postgres -U repl_user -D "$$PGDATA" -X stream -R -C -S replica_slot
        fi
        exec postgres
    volumes:
      - replica-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d app"]
      interval: 2s
      timeout: 3s
      retries: 20

volumes:
  pgdata:
  replica-data:
```

the `init-primary.sh`

```bash

#!/bin/sh
# Runs once, when the primary's data volume is first created.
set -e

# The user the standby connects as. REPLICATION lets it stream WAL.
psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -c "CREATE ROLE repl_user WITH LOGIN REPLICATION PASSWORD 'repl';"

# Allow physical replication connections from other containers (the standby).
echo "host replication all all scram-sha-256" >> "$PGDATA/pg_hba.conf"
```

Well one thing I forgot to mention is the `pg_hba.conf`. It just says who can access the primary, that's all.
we are setting users as all and hosts as all but in production there should be fine grained control.
