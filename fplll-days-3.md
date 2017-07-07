## Date

- July  6 -  7 (Thursday - Friday): Tutorials
- July 10 - 14 (Monday - Friday-ish): FPLLL Days

## Location

CWI Amsterdam, The Netherlands

## Format

The idea of fplll days is inspired by the format of [Sage Days](https://wiki.sagemath.org/Workshops) which are semi-regularly organised by the [SageMath](http://sagemath.org) community. The idea is simply to get a bunch of motivated developers in a room to work on code. We also schedule the occasional talk but the focus is on collaborative development of lattice algorithms.

## Tutorial Sessions


Thu, Jul 6 :
- 09:30  Chat over Coffee
- 10:00  [Installation, Compilation, Dependencies](./fplll-days-3-talk-01-setup.pdf) [Martin]
- 10:45  Project structure   		[Shi]
- 11:30  [Contributing](./fplll-days-3-talk-03-contributing.pdf)        		[Martin]

12:30  Lunch Break (@ CWI restaurant)

- 14:00  The GSO module 	   	[Koen]
- 14:45  The LLL module + Wrapper 	[Shi]

15:30  break
- 16:00  [C++ 11 tricks](http://www.grimm-jaud.de/images/stories/pdfs/c%2B%2B11_AnOverview.pdf)       		[Marc]

Fri, Jul 7 :

- 10:00  [The BKZ/sdBKZ module](./fplll-days-3-talk-07-bkz.pdf) 		[Michael]
- 10:45  [Cython layer, Python interface](./fplll-days-3-talk-08-fpylll.pdf) [Martin]
- 11:30  Tuning BKZ/enum in Python 	[Leo]

12:30  Lunch Break (@ Polder ?)

- 14:00  Tuple-sieve 			[Gottfried]
- 14:50  The Pruning module 		[Leo]

15:30  Break
- 16:00  The enumeration module 	[Marc]



 
## Coding Projects

**add your ideas here**

### Software Engineering/Design

- Profiling the library and finding bottlenecks
- Optimisations (for various target architectures)
- Benchmark(et)ing infrastructure to detect performance regressions/improvements
- Refactoring to make the code more modular/easier to understand
- Function-level and high-level documentation
- Investigate if we can remove `typedef`s in `nr.h` to make code more explicit (*Vaggelis*)
- Investigate if we can drop `MatrixRow` or document why it is needed (*Vaggelis*)
- Template `ZZ_mat<Z_NR<mpz_t>>` instead of `ZZ_mat<mpz_t>` (?)  (*Vaggelis*)


### GSO

- SIMD implementation for machine doubles (*Chitchanok*)
- Givens rotation *(Thomas)*
- Seisen size-reduction

### Pruning (Leo)

- Improve handling of corner cases
- Re-factor (improve and simplify interface, unfix array dimension (template?), templating recursions ?)


### Enumeration

- Enumeration with discrete pruning
- GPU implementation of enumeration (e.g. using extenum interface)
- Multicore implementation of enumeration, thread pool (*Marc*)
- Enumeration WTF FTW (**Michael**)

### Sieving

- Sieving, faster, faster, faster!!!! (*Gottfried, Elena*)
- Implement a BKZ-variant that actually uses sieving (*Eamonn*)

### BKZ

- Progressive BKZ

### Fpylll

- Extend interface to cover LLL on Gram Matrices
- Check coverage of FPLLL coverage, what is and isn't covered by FPYLLL? For example, sieving is not.
- Refactoring to make the code more modular/easier to understand
- Function-level and high-level documentation
- Automatized attacks/scripts for challenges: SVP, LWE, NTRU (*Matthias*)

### Sage (Fernando)

- Improve fpylll integration into Sage, e.g. use fpylll's CVP code [here](http://doc.sagemath.org/html/en/reference/modules/sage/modules/free_module_integer.html#sage.modules.free_module_integer.FreeModule_submodule_with_basis_integer.closest_vector)
- Add documentation on how to use fpylll from Sage.

## Tentative Programme

- July 6 (Thursday): Tutorials
- July 7 (Friday): Tutorials, Discussing projects and teams.

- July 10 (Monday): Finalizing teams and projects. Coding - coding.
- July 11 (Tuesday): Coding. 
- July 12 (Wednesday): Coding.
- July 13 (Thursday): Coding.
- July 14 (Friday Morning only): Coding - wrap-up discussion.

## Attendees

- Martin Albrecht
- Shi Bai
- Koen de Boer
- Chitchanok Chuengsatiansup
- Vaggelis Daravigkas
- Leo Ducas
- Kostas Draziotis
- Laurent Grémy
- Gottfried Herold
- Pierre Karpman
- Elena Kirshanova
- Matthias Minihold
- Eamonn Postlethwaite 
- Thomas Prest
- Marc Stevens
- Fernando Virdia
- Michael Walter

Registration is closed.
