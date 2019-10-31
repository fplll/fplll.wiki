Blog Post in preparation for the Prometheus project

# FPLLL Days 5

The fifth edition of the FPLLL days was held last week (Oct 28th - Nov 1st) at Royal Holloway, University of London. It aimed at bringing together researchers working on lattice algorithms and their implementations; while originally initiated to maintain the FPLLL library itself, it now welcomes any software development projects related to lattices. It was attended by 23 participants who quickly started to collaborate on projects.

## Dual mode for G6K (Léo Ducas & Michael Walter)

It is suspected that for certain problems (e.g. BDD, LWE), reducing the dual lattice rather than the primal lattice can be advantageous. Indeed, while the typical analysis treat the profile of log-Gram-Schmidt norm as a straight line (Geometric Series Assumption), it is in fact known to have a small concavity [YD17, BDW18]. By switching to the dual we can turn it into convexity. Yet the potential gain remains to be studied both in theory and in practice. 

The goal of this project was to enable this research direction within the current fastest lattice reduction library, namely the Generalized Sieve Kernel [ADPS18]. This was already realized a few years ago for the FPLLL enumeration algorithm, by working on the dual in an implicit manner. It turned out that this approach would be rather painful to implement in G6K. Instead we still avoid the computation of the full dual basis by only computing the dual on the current considered block, directly on the Gram-Schmidt decomposition. By doing so, we committed what is considered a cardinal sin in numerical linear algebra, namely explicitly inverting a triangular system. This will certainly backfire in largish dimension, trigger numerical stability issues down the road … but we were still happy with this plot.

![Average profile (20 lattices) of Primal vs Dual HKZ reduced bases](https://ibin.co/50KPms97jPJC.png)

- [YD18] _Second Order Statistical Behavior of LLL and BKZ_, Yang Yu, Léo Ducas, (SAC 2017)
- [BDW18] _Measuring, simulating and exploiting the head concavity phenomenon in BKZ_, Shi Bai and Damien Stehlé and Weiqiang Wen (Asiacrypt 2018)
- [ADPS18] _The General Sieve Kernel and New Records in Lattice Reduction_, Martin R. Albrecht and Léo Ducas and Gottfried Herold and Elena Kirshanova and Eamonn W. Postlethwaite and Marc Stevens (Eurocrypt 2019)
## Gram-BKZ (Koen & Wessel)

## Implement an interative slicer out of G6K (Wessel & Emmanuel & Eamonn)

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