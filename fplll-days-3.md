## Date

- July  6 -  7 (Thursday - Friday): Tutorials
- July 10 - 14 (Monday - Friday-ish): FPLLL Days

## Location

CWI Amsterdam, The Netherlands

## Format

The idea of fplll days is inspired by the format of [Sage Days](https://wiki.sagemath.org/Workshops) which are semi-regularly organised by the [SageMath](http://sagemath.org) community. The idea is simply to get a bunch of motivated developers in a room to work on code. We also schedule the occasional talk but the focus is on collaborative development of lattice algorithms.

## Tutorial Sessions


Thu, Jul 6 :
- 09:30am  Chat over Coffee
- 10:00  Set-up (install...) 		[Martin]
- 10:45  Project structure   		[Shi]
- 11:30  Contributing        		[Martin]

12:30  Lunch Break (@ CWI restaurant)

- 14:00  The GSO module 	   	[Koen]
- 14:45  The LLL module + Wrapper 	[Shi]

15:30  break
- 16:00  c++ 11 tricks       		[Marc]

Fri, Jul 7 :

- 10:00  The BKZ/sdBKZ module 		[Michael]
- 10:45  Cython layer, Python interface [Martin]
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

### GSO

- SIMD implementation for machine doubles
- Givens rotation
- Seisen size-reduction

### Pruning

- Improve handling of corner cases
- Re-factor (improve and simplify interface, unfix array dimension (template?), templating recursions ?)

### Enumeration

- Enumeration with discrete pruning
- GPU implementation of enumeration (e.g. using extenum interface)
- Multicore implementation of enumeration (e.g. using extenum interface)

### Sieving

- Implement a BKZ-variant that actually uses sieving

### BKZ

- Progressive BKZ

### Fpylll

- Extend interface to cover LLL on Gram Matrices
- Check coverage of FPLLL coverage, what is and isn't covered by FPYLLL? For example, sieving is not.
- Refactoring to make the code more modular/easier to understand
- Function-level and high-level documentation
- Automatized attacks/scripts for challenges: SVP, LWE, NTRU

### Sage

- Improve fpylll integration into Sage, e.g. use fpylll's CVP code [here](http://doc.sagemath.org/html/en/reference/modules/sage/modules/free_module_integer.html#sage.modules.free_module_integer.FreeModule_submodule_with_basis_integer.closest_vector)
- Add documentation on how to use fpylll from Sage.

## Tentative Programme

- July 6 (Thursday): Tutorials/Getting people up to speed
- July 7 (Friday): Tutorials/Getting people up to speed. Discussing projects and teams.

- July 10 (Monday): Finalizing teams and projects. Coding - pizza - coding.
- July 11 (Tuesday): Coding - picnic in the park - coding. 
- July 12 (Wednesday): Coding - ramen - coding - downtown dinner.
- July 13 (Thursday): Coding - more pizzas - coding.
- July 14 (Friday Morning only): Coding - wrap-up discussion.

## Attendees

- Martin Albrecht
- Léo Ducas
- Marc Stevens
- Shi Bai
- Guillaume Bonnoron
- Koen de Boer
- Michael Walter
- Kostas Draziotis
- Gottfried Herold
- Elena Kirshanova
- Vaggelis Daravigkas
- Thomas Prest
- Fernando Virdia
- Chitchanok Chuengsatiansup
- Laurent Grémy ?


If you'd like to attend, please send an e-mail to one of the maintainers of fplll.