# Multi-Leader Replication

A natural extension of single-leader replication is to allow more than one node to accept writes. This is known as a multi-leader configuration.

Replication still works the same way: Each node that processes a write must forward that data change to all the other nodes. Each leader simultaneously acts as a follower to the other leaders.

## 1. Geographically Distributed Operation

A geographically distributed setup has database replicas in several regions. Reasons include tolerating the failure of an entire region and keeping data close to users.

<img width="338" height="212" alt="Multi-leader replication with a leader in each region replicating to the leaders in other regions" src="https://github.com/user-attachments/assets/197f351c-1fe6-4e02-8ae3-aee201006a30" />

In the diagram, each region's leader replicates its changes to the leaders in the other regions.

### Benefits

- Performance: Every write can be processed in the local region, then replicated asynchronously to the other regions. The inter-region network delay is hidden from users, so perceived performance may be better.
- Tolerance of regional outages: Each region can continue operating independently of the others. Replication catches up when the offline region comes back online.
- Tolerance of network problems: With asynchronous replication, each region's leader can keep processing writes during a temporary network interruption.

### The Main Downside: Weaker Consistency

The biggest downside of multi-leader systems is that the consistency they can achieve is much weaker.

For example, you cannot guarantee that:

- A bank account will not go negative.
- A username is unique.

Different leaders can process writes that are individually valid but violate a constraint when combined. Examples are withdrawing some of the money in an account and registering a particular username.

> Each leader can only check a constraint against the data it currently has. It cannot see writes that other leaders have accepted but not yet replicated.

This is a fundamental limitation of distributed systems.

Multi-leader replication is less common than single-leader replication, but many databases support it, including MySQL, Oracle, and SQL Server.

## 2. Multi-Leader Replication Topologies

A replication topology describes the communication paths along which writes are propagated from one node to another. With multiple leaders, several topologies are possible.

<img width="367" height="136" alt="Circular, star, and all-to-all replication topologies" src="https://github.com/user-attachments/assets/9a9963f4-a842-40f6-b104-f23028c3337b" />

### Preventing Infinite Replication Loops

In circular and star topologies, a write may need to pass through several nodes before it reaches all replicas. Nodes therefore have to forward data changes they receive from other nodes.

To prevent infinite replication loops:

1. Each node is given a unique identifier.
2. Each write in the replication log is tagged with the identifiers of all the nodes it has passed through.
3. When a node receives a data change tagged with its own identifier, it ignores the change, because it has already processed it.

### Problems With Different Topologies

#### Circular and Star Topologies

If one node fails in a circular or star topology, it can interrupt the flow of replication messages. This delays updates to the other leaders.

#### All-to-All Topologies

Some network links may be faster than others. As a result, some replication messages may overtake others.

<img width="605" height="353" alt="Replication messages overtaking one another in an all-to-all topology" src="https://github.com/user-attachments/assets/ac32b8e0-57b2-4359-bf72-091fa09e419d" />

A leader could then receive a change that depends on an earlier write before it has received that earlier write. This is the same ordering problem seen in consistent prefix reads.

---

# Sync Engines and Local-First Software

## 3. Offline Devices as Leaders

Multi-leader replication is also appropriate for applications that need to keep working while disconnected from the internet.

For apps that must support reads and writes offline:

- Changes made offline must be synced with a server and the user's other devices when the device is next online.
- Every device has a local database replica that acts as a leader and accepts writes.
- An asynchronous multi-leader replication process, or sync, runs between the replicas on all of the user's devices. A calendar app is one example.

This is multi-leader replication between regions taken to the extreme. Each device is a "region," and the network connection between them is extremely unreliable.

## 4. Real-Time Collaboration, Offline-First, and Local-First Apps

Offline editing and real-time collaboration need similar replication infrastructure.

The application needs to:

1. Capture changes the user makes to a file.
2. Send them to collaborators immediately if online, or store them locally for later if offline.
3. Receive changes from collaborators.
4. Merge those changes into the user's local copy of the file.
5. Update the UI.

If multiple users change the file concurrently, conflict-resolution logic may be needed to merge their changes.

### Terminology

| Term | Meaning |
|---|---|
| Sync engine | A software library that supports this capture, sync, and merge process. |
| Offline-first | An application that lets the user keep editing a file while offline. |
| Local-first | Collaborative software that is offline-first and also designed to keep working if its developer shuts down their online services. |

Local-first software can be achieved by using a sync engine with an open standard sync protocol for which multiple service providers are available.

## 5. Pros and Cons of Sync Engines

In most web apps today, we try to keep state on the server rather than the client.

With a sync engine, the client holds persistent state, and communication with the server moves into a background process.

### Advantages

- The app can work offline, because data is stored on the client side in the sync engine.
- The UI can respond much faster, because the data is local.
- The programming model for frontend apps is simpler than performing explicit service calls in application code.
- Real-time collaboration is easier to support. To display other users' edits in real time, the app must receive notifications of those edits and update the UI efficiently. A sync engine combined with a reactive programming model is a good way to do this.

### Limitations

Sync engines work best when the data is stored on the client, which also makes it available offline.

They are not suitable if the user has access to a very large amount of data.

---

# Dealing With Conflicting Writes

The biggest problem with multi-leader replication is conflicting writes. This applies to a geo-distributed server-side database and to a local-first sync engine. Concurrent writes on different leaders can conflict, and the conflicts must be resolved.

<img width="349" height="233" alt="Two leaders accepting conflicting writes to the same record" src="https://github.com/user-attachments/assets/4464620c-ef92-47a9-8f70-5e939e404b41" />

Two writes are concurrent when neither was aware of the other at the time it was made. Neither happened as a consequence of the other.

## 6. Conflict Avoidance

One way to deal with conflicts is to prevent them in the first place.

If all writes for a particular record go through the same leader, conflicts cannot occur, even if the database as a whole is multi-leader.

Another example is generating user IDs across two leaders. One leader generates only odd numbers and the other only even numbers, so their IDs never collide.

### Where Avoidance Breaks Down

Conflict avoidance stops working if the designated leader for a record can change. A user could perform a write while the change of leader is in progress, so two leaders could accept concurrent writes for the same record.

## 7. Last Write Wins (LWW)

With LWW, each replica independently accepts writes and assigns a timestamp using its own local physical clock.

1. Different leaders accept concurrent writes without knowing about each other's writes.
2. When the replicas synchronize, LWW compares the timestamps.
3. It keeps the write with the highest timestamp and discards the others.

Using a consistent tie-breaking rule makes the outcome deterministic. Every replica reaches the same result.

### The Problem: Clock Skew

Clocks on different machines can be slightly out of sync. The highest timestamp therefore does not necessarily belong to the write that actually happened last.

LWW can also silently discard valid concurrent updates.

> LWW uses timestamps to decide which concurrent write wins. The timestamp does not necessarily reflect which write was actually more recent.

## 8. Manual Conflict Resolution

To avoid discarding writes, the database can store all concurrently written values for a record. These values are called siblings.

The next time the record is queried, the database returns all the siblings instead of only the latest value. The application, or the user, then resolves them in whatever way makes sense.

### Problems

- The database API changes. It returns a set of values instead of one value, which can be confusing.
- Asking users to merge siblings manually is a lot of work.
- Merging siblings can produce confusing behavior, as in the example below.

<img width="496" height="239" alt="Example of confusing behavior when merging sibling values" src="https://github.com/user-attachments/assets/109670c5-1eda-407f-bb07-b839ae87841a" />

## 9. Automatic Conflict Resolution

The best way to handle conflicts is usually an algorithm that automatically merges concurrent writes into a consistent state.

Automatic resolution ensures that all replicas converge to the same state. Any replicas that have processed the same set of writes end up with the same state, regardless of the order in which the writes arrived.

Combining eventual consistency with this convergence guarantee is known as strong eventual consistency.

LWW is a simple example of a conflict-resolution algorithm, but it can lose data. More sophisticated merge algorithms exist for different types of data. They aim to preserve the intended effect of every update as much as possible and avoid data loss.

## 10. Conflict-Free Replicated Data Types (CRDTs) and Operational Transformation


    
    

