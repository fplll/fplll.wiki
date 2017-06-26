## Date

- July  6 -  7 (Thursday - Friday): Tutorials
- July 10 - 14 (Monday - Friday-ish): FPLLL Days

## Location

CWI Amsterdam, The Netherlands

## Format

The idea of fplll days is inspired by the format of [Sage Days](https://wiki.sagemath.org/Workshops) which are semi-regularly organised by the [SageMath](http://sagemath.org) community. The idea is simply to get a bunch of motivated developers in a room to work on code. We also schedule the occasional talk but the focus is on collaborative development of lattice algorithms.

## Tutorial Sessions

- Set-up (installation, compilation, dependencies) [Martin]
- Contributing (git, pull-request, tests, style checks, ...) [Martin]
- Project structure (modules, dependencies, templating for float types) [Shi]
- c++ 11 tricks (Templates, Overloading, Move operations) [Marc]
- The GSO module [Koen]
- The LLL module + Wrapper [Shi]
- The BKZ/sdBKZ module [Michael]
- The pruning module (current functionality, limitations) [Leo]
- The enumeration module (de-recursification by templates, improved ordering of operation, sub-solutions and auxiliary solutions) [Marc]
- Precomputed BKZ strategies [Leo]
- Cython layer, Python interface [Martin]
- Advanced tweaking of BKZ/enum in Python [Leo]
- Tuple-sieve [Gottfried ?]
 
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