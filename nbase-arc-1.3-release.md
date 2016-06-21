## nbase-arc 1.3 release
Major features of nbase-arc 1.3 release are as follows
- Background key delete
- Incremental triple-S object purge
- More reliable workflow
- In memory replication support

#### Background key delete
Before nbase-arc 1.3 (and original Redis), key is always deleted in main thread in common with other commands.
When a big value (hash, set etc.) which has many elements in it is deleted by DEL command or TTL(time to live) expiration, it takes considerable amount of time (even second), and it is one of the reasons of the latency problem.

nbase-arc 1.3 implements background key delete feature where if the number of elements in a object exceeds configurable threshold (`object-bio-delete-min-elems`), object destruction is performed in bio thread.

#### Incremental triple-S object purge

#### More reliable workflow

#### In memory replication support

