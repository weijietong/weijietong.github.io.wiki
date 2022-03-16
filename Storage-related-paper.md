## An Empirical Evaluation of In-Memory Multi-Version Concurrency Control
(https://www.vldb.org/pvldb/vol10/p781-Wu.pdf)

* To understand how MVCC perform when processing transactions in modern hardware settings, we conduct an extensive study of the scheme’s four key design decisions: **concurrency control protocol, version storage, garbage collection, and index management**.

* Concurrency control protocol determines (1) whether to allow a transaction to access or modify a particular tuple version in the database at runtime, and (2) whether to allow a transaction to commit its modifications

#### common meta-data that a MVCC DBMS maintains for transactions and database tuples

* Transactions: The DBMS assigns a transaction T a unique, monotonically increasing timestamp as its identifier (Tid) when they first enter the system. The concurrency control protocols use this identifier to mark the tuple versions that a transaction accesses. Some protocols also use it for the serialization order of transactions

* Tuples: As shown in Fig. 1, each physical version contains four meta-data fields in its header that the DBMS uses to coordinate the execution of concurrent transactions (some of the concurrency control protocols discussed in the next section include additional fields). The txn-id field serves as the version’s write lock. Every tuple has this field set to zero when the tuple is not write-locked. Most DBMSs use a 64-bit txn-id so that it can use a single compareand-swap (CaS) instruction to atomically update the value. If a transaction T with identifier Tid wants to update a tuple A, then the DBMS checks whether A’s txn-id field is zero. If it is, then DBMS will set the value of txn-id to Tid using a CaS instruction.

* A transaction management scheme ensures the **atomicity** and **isolation** guarantees of the DBMS



## Rethinking Main Memory OLTP Recovery
https://hstore.cs.brown.edu/papers/voltdb-recovery.pdf

* Database systems typically rely on a recovery subsystem to ensure the durability of committed transactions. If the database crashes while some transactions are in-flight, a recovery phase ensures that updates made by transactions that committed pre-crash are reflected in the database after recovery, and that updates performed by uncommitted transactions are not reflected in the database state.

* The gold standard for recovery is write-ahead logging during transaction execution, with crash recovery using a combination of logical UNDO and physical REDO, exemplified by systems like ARIES [20]. In a conventional logging system like ARIES, before a modification to a database page is propagated to disk, a log entry containing an image of the modified data in the page before and after the operation is logged. Additionally,the system ensures that the tail of the log is on disk before a commit returns. This makes it possible to provide the durability guarantees described above

## LeanStore: In-Memory Data Management Beyond Main Memory
https://db.in.tum.de/~leis/papers/leanstore.pdf

