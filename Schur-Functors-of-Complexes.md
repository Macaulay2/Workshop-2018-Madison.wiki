**Project Description:** In 2016, Mark Walker proved the weak Buchsbaum-Eisenbud-Horrocks Conjecture by incorporating Adams operations on chain complexes [1]. This proof underscored the significance of allowing functorial operations on chain complexes, and it led to the development of the Macaulay2 package ChainComplexOperations by David Eisenbud, which implemented functions for computing the second exterior and symmetric powers of chain complexes. This project will significantly expand this line of thinking by allowing one to apply Schur functors to a chain complex. Beyond the connection with Walker's groundbreaking work, these operations are fundamental in homological commutative algebra. This will further strengthen Macaulay2's already impressive computational tools in homological commutative aglebra. 

**Project Goals:**
* The main goal: Spanning set for Schur complex given by Z/2-tableaux. Basis for Schur complex is given by Z/2-standard tableaux (Proposition 2.4.2), so implement method for rewriting arbitrary tableau in terms of standard ones. Getting the complex from here will require little work.
     * Method for producing all Z/2-standard tableaux of a given partition with a given indexing set
     * Rewrite is done row by row, so need to implement this step first (see Example 2.1.2 for a concrete example)
     * Implement method for determining which row needs to be corrected.

**Project Group:**
* Steven Sam (Leader)
* Michael Brown
* Moisés Herradón Cueto
* Bobby Laudone
* Mike Perlman
* Claudiu Raicu
* Joao Santos

**References:** The definition of multilinear operations and Schur complexes can be found in Weyman's book. Sections 1.1 and 2.4 are the relevant parts. A quick summary of usual Schur functors can be found in Section 2.1 of https://arxiv.org/pdf/1203.2575

1. Mark Walker, Total Betti numbers of modules of finite projective dimension, Ann. of Math. (2) 186 (2017), no. 2, 641-646. MR3702675 [doi:10.4007/annals.2017.186.2.6](http://annals.math.princeton.edu/2017/186-2/p06)