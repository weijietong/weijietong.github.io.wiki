## Efficiently Compiling Efficient Query Plans for Modern Hardware
https://www.vldb.org/pvldb/vol4/p539-neumann.pdf

#### volcano iterate model drawbacks：
* the next function will be called for every single tuple produced as intermediate or final result, i.e., millions of times
* the call to next is usually a virtual call or a call via a function pointer，  Consequently, the call is even more expensive than
a regular call and degrades the branch prediction of modern.
* this model often results in poor code locality and complex book-keeping

#### block oriented iterate model drawbacks:
*  it eliminates a major strength of the iterator model, namely the ability to pipeline data. Pipelining means that an operator can pass data to its parent operator without copying or otherwise materializing the data. 
* When producing more than one tuple during a call this pure pipelining usually cannot be used any more, as the tuples have to be materialized somewhere to be accessible This materialization has other advantages like allowing for vectorized operations, but in general the lack of pipelining is very unfortunate as it consumes more memory bandwidth

#### hyper features:
* Processing is data centric and not operator centric. Data is processed such that we can keep it in CPU registers as long as possible. Operator boundaries are blurred to achieve this goal.
* Data is not pulled by operators but pushed towards the operators. This results in much better code and data locality.
* Queries are compiled into native machine code using the optimizing LLVM compiler framework.

#### detail:

* The main point is that we consider spilling data to memory as a **pipeline-breaking** operation. During query processing, all data should be kept in CPU registers as long as possible.

* The classical iterator model is clearly ill-suited for this, as tuples are passed via function calls to arbitrary functions – which always results in evicting the register contents.

* we have very good code locality as small code fragments are working on large amounts of data in tight loops.


