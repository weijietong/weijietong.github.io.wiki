## An Empirical Evaluation of In-Memory Multi-Version Concurrency Control
(https://www.vldb.org/pvldb/vol10/p781-Wu.pdf)

* To understand how MVCC perform when processing transactions in modern hardware settings, we conduct an extensive study of the scheme’s four key design decisions: **concurrency control protocol, version storage, garbage collection, and index management**.

* Concurrency control protocol determines (1) whether to allow a transaction to access or modify a particular tuple version in the database at runtime, and (2) whether to allow a transaction to commit its modifications