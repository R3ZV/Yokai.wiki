## Problem

After reading online about different concurrency control options other popular databases were using, I wanted to have a back-and-forth with an LLM to figure out if what I had in mind would work for our project.

## Initial Prompt

I initially asked ChatGPT the following: 

> 'how could i go about implementing a repeatable read - like isolation level for a redis database (stores data as key value pairs). Here is what this isolation level means and what it allows for:
_gave it a descirption_'

To which it suggested 3 approaches:
> ###  Implementing Repeatable Read in a Redis Database
> Since Redis does not support multi-version concurrency control (MVCC) like traditional RDBMS and operates with a single-threaded execution model, > > implementing a Repeatable Read isolation level requires a combination of snapshotting, versioning, or transactional locks.
> 
> ## Approach 1: Snapshot-Based Reads (Copy-on-Write)
> One way to achieve repeatable reads is by creating a snapshot of the database at the start of a transaction, ensuring that all reads within the transaction use that snapshot rather than the live data.
> ### Steps to Implement
> 1. On Transaction Start: Create a copy of all relevant keys that the transaction may read.
>
> 2. Use Snapshot for Reads: Read operations within the transaction use the snapshot copy rather than live data.
>
> ### Commit or Rollback:
> Writes are buffered and applied only if the transaction commits.
>
> Rollbacks discard buffered writes without affecting the live database.
>
> ### Implementation Strategy
> Use a Redis hash or a separate namespace (tx:<tx_id>:key) to store the snapshot version of keys.
>
> Ensure that reads use the snapshot copy instead of the live key-value store.
> 
> ## Approach 2: Versioning Keys (Multi-Version Snapshot Isolation)
> Instead of copying data, maintain versions of each key. Each transaction reads data as it existed at the time it started.
> ### Steps to Implement
> 1. Store multiple versions of data (key:<version>).
>
> 2. Track the transaction start time and ensure reads access the correct version.
>
> 3. New writes create a new version but do not affect active transactions.
> 
> ## Approach 3: Transactional Read Locks
> A simpler alternative is to block writes to keys while a transaction is active.
> ### Steps to Implement
> 1. Lock the keys on read (SETNX tx_lock:key).
>
> 2. Allow only the transaction to read the locked data.
>
> 3. Commit releases the lock and updates values.

***

## More in-depth conversation

After deciding on the second approach, akin to what [PostgreSQL](https://nagvekar.medium.com/understanding-multi-version-concurrency-control-mvcc-in-postgresql-a-comprehensive-guide-9b4f82153860) does, I wanted to continue inquiring the LLM for how to implement a multi-threaded approach for the project, conversation which can be seen below:

[Archived Conversation](https://chatgpt.com/share/67e94d37-6ce8-800e-84d1-08eacf032349)