Blog Post in preparation for the Prometheus project

FPLLL Days 5

The fifth edition of the FPLLL days was held last week (Oct 28th - Nov 1st) at Royal-Holloway University of London. It aimed at bringing together researchers working on lattice algorithm and their implementation; while originally initiated to maintain the FPLLL library itself, it now welcomes any coding projects related to lattices. It was attended by 23 participants, and quickly started collaborating on coding projects.

Dual mode for G6K (Leo Ducas & Michael Walter)

It is suspected that for certain problems (e.g. LWE), reducing the dual lattice rather than the primal lattice can be advantageous. Indeed, while the typical analysis treat the profile of log-Gram-Schmidt norm as a straigth line (Geometric Series Assumption), it is in fact known to have a small concavity [YD17, BDW18]. By switching to the dual we can turn it into convexity. Yet the potential gain remains to be studied both in theory and in practice. 

The goal of this coding project was to enable this research direction within the current fastest lattice reduction library, namely the Generalized Sieve Kernel [ADPS18]. This was already realized a few years ago for the FPLLL enumeration algorithm, by working on the dual in an implicit manner. It turned out that this approach would be too heavy for G6K; instead we still avoid the computation of the full dual basis by only computing the dual on the current considered block, directly on the Gram-Schmidt decomposition. By doing so, we committed what is considered a cardinal sin in numerical linear algebra, namely explicitly inverting a triangular system. This will certainly backfire, trigger numerical stability issues down the road... But after all our motto remains "infinite loop in babai".

[YD18] Second Order Statistical Behavior of LLL and BKZ, Yang Yu, Léo Ducas, (SAC 2017)
[BDW18]
[ADPS18] The General Sieve Kernel: New records in Lattice Reduction,  (Eurocrypt 2018)




Koen & Wessel :
Make FPlll work with Gram matrices (not only LLL)

Wessel & Emmanuel & Eamonn:
Implement an interative slicer out of G6K

Maxime & Marius & Aaron:
Write a tutotial for using FPLLL

Rachel & Martin:
LWE estimator documentation and

Martin:
Closing tickets,

Marc:
- Integrating multithreaded enumeration in FPLLL
- create easy installation script for FPyLLL

Martin:
- Compute new strategies for multi-threaded SVP

:
- Distributed enumeration
- Distributed sieve and bucketing

David & Cong:
- Implementing Minkowski reduction (higl level: sage)
- LLL over Principal QINF from Matlab to sage