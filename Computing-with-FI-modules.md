**Project Description:** FI-modules have become objects of interest in recent years, with applications to representation stability (see [1,2,3,4,5] to name a few recent publications). This project aims to produce the first algorithms for computing with FI-modules. An FI-module may be described by an matrix over the category FI. This project will implement two basic operations on FI-matrices: finding generators for kernels, and solving the equation AX=B. These operations can be used to compute Tor for FI-modules, and also Hilbert series, and those will be implemented as well. The algorithm over the rationals relies on the quiver computation of Sam-Snowden, and the algorithm over the integers relies on the Castelnuovo-Mumford regularity result of Church-Ellenberg [1]. This package will allow researchers to begin experimenting with FI-modules, with the hope of finding further generalizations of results like Church-Ellenberg's regularity result. 

**Project Group:**
* John Wiltshire-Gordon (Leader)
* Nathan Fieldsteel
* Megan Maguire
* Aida Maraj
* Matt Mastroeni
* Peter Patzt
* Eric Ramos

**To Do List:**
To do list:

1. For any M2 ring R, implement a data structure for FI-matrices with coefficients in R.  Implement matrix multiplication.
2. If R is the field of rational numbers, and M, N are FI-matrices with coefficients in R having M*N=0, compute the Hilbert series for ker N / im M.  Given any partition \lambda, compute the generating function for its multiplicities.
3. Given a presentation matrix for an FI-module with coefficients in a field, compute a basis in degree [n].  Given an injection [n] --> [m], compute the induced map as a matrix wrt these bases.
4. Given an FI-matrix with coefficients in R, find generators for its kernel.  Iterate to construct free resolutions.
5. Use the resolutions to compute hom and ext between FI-modules

The algorithm I have in mind for 2 comes from http://www.math.wisc.edu/~jwgordon/isub.pdf This document also explains what an FI-matrix is, and how it gives a map between free FI-modules.  It also has some background on representation stability.

For 3, it is important to save any basis that has already been computed.

For 4, we can use bounds due to E. Ramos to reduce the computation to finitely many degrees.

Given 3 + 4, we get 5 easily.

**References:**
1. Thomas Church and Jordan S. Ellenberg, Homology of FI-modules, Geom. Topol. 21 (2017), no. 4, 2373–2418. MR3654111 [doi:10.2140/gt.2017.21.2373](https://projecteuclid.org/euclid.gt/1508437644).

2. Thomas Church, Jordan S. Ellenberg, and Benson Farb, FI-modules and stability for representations of symmetric groups, Duke Math. J. 164 (2015), no. 9, 1833–1910. MR3357185 [doi:10.1215/00127094-3120274](https://projecteuclid.org/euclid.dmj/1434377462).

3. Thomas Church, Jordan S. Ellenberg, Benson Farb, and Rohit Nagpal, FI-modules over Noetherian rings, Geom. Topol. 18 (2014), no. 5, 2951–2984. MR3285226 [doi:10.2140/gt.2014.18.2951](https://msp.org/gt/2014/18-5/p06.xhtml).

4. Rita Jiménez Rolland, The cohomology of M_{0,n} as an FI-module, Configuration spaces, Springer INdAM Ser., vol. 14, Springer, [Cham], 2016, pp. 313–323. MR3615738 [doi:10.1007/978.3.319.31580](https://link.springer.com/chapter/10.1007/978-3-319-31580-5_13).

5. Jennifer C. H. Wilson, FIW-modules and constraints on classical Weyl group characters, Math. Z. 281 (2015), no. 1-2, 1–42. MR3384861 [doi:10.1007/s00209.015.1473.0](https://link.springer.com/article/10.1007/s00209-015-1473-0).