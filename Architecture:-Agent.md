# Venn Agent Archtecture

At a high level, the agent has two jobs:

1. Receive billing events from clients
2. Flush events to Venn Server.

The Agent's architecture was heavily inspired by [statsd](https://github.com/statsd/statsd?tab=readme-ov-file) as a lightweight system. We can visualize the architecture like so:

![Agent drawio](https://github.com/user-attachments/assets/e65f62e0-f9ac-4a3d-b02e-bf25abf649e7)

The agent runs in your infrastructure  and only clients in your infrastructure can talk to the agent via a secure connection. It is not accessible to outside traffic.

## API endpoints

Whenever you trigger one of the [spec calls](https://github.com/vennbilling/venn/wiki/API-Spec), you will be sending data to the agent. These are the only API endpoints the Agent exposes.

## Durability
The agent, like statsd, currently maintains a buffer of events in a [SQLite](https://www.sqlite.org/). These events are held until they have been flushed successfully be it via a message bus like Kafka or even to Venn Server directly. Events are also stored chronologically.

When the agent restarts, such as a deployment, the SQLite database remains intact and the agent can resume from where it left off.

There are no plans to support other durability storage options like S3 or NoSQL.

## Event -> Flush Cycle
The agent maintains a simple schedule while it runs:

1. Receive events and store them in `agent.db`
2. On a configurable cadence, find all events in the db up to a certain timestamp and attempt to flush them to some backend like a message buss or Venn server directly.
3. If the event was successfully flushed, the event is marked for deletion.
4. On another configurable cadence, events marked for deletion are deleted from the SQLite database.

## Deployment Process

This is still in a work in progress. Initial thinking is two options:

1. A single Venn agent that all your clients talk to
2. A [sidecar](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) approach where the agent lives next each client node in your infra.

Both options will be supported because everyone's infrastructure needs are different.