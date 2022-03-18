## Efficiently Compiling Efficient Query Plans for Modern Hardware
https://www.vldb.org/pvldb/vol4/p539-neumann.pdf

#### volcano iterate model bad points：
* the next function will be called for every single tuple produced as intermediate or final result, i.e., millions of times
* the call to next is usually a virtual call or a call via a function pointer，  Consequently, the call is even more expensive than
a regular call and degrades the branch prediction of modern.
* this model often results in poor code locality and complex book-keeping

