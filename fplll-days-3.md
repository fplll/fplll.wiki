## Date

- July  6 -  7 (Thursday - Friday): Tutorials
- July 10 - 14 (Monday - Friday-ish): FPLLL Days

## Location

CWI Amsterdam, Netherlands

## Format

The idea of fplll days is inspired by the format of [Sage Days](https://wiki.sagemath.org/Workshops) which are semi-regularly organised by the [SageMath](http://sagemath.org) community. The idea is simply to get a bunch of motivated developers in a room to work on code. We also schedule the occasional talk but the focus is on collaborative development of lattice algorithms.

## Tutorial Sessions

- Set-up (installation, copmpilation, dependencies) [Martin ?]
- Contributing (git, pull-request, tests, style checks, ...) [Martin ?]
- Project structure (modules, dependencies, templating for float types) [Shi ?]
- The GSO module [Koen ?]
- The LLL module + Wrapper [Shi ?]
- The BKZ/sdBKZ module [Michael ?]
- The pruning module (current functionality, limitations) [Leo]
- The enumeration module (de-recursification by templates, improved ordering of operation, sub-solutions and auxiliary solutions) [Marc ?]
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
- Refactor **TODO** more details needed

### Enumeration

- Enumeration with discrete pruning
- GPU implementation of enumeration (e.g. using extenum interface)
- Multicore implementation of enumeration (e.g. using extenum interface)

### Sieving

- Implement a BKZ-variant that actually uses sieving

### BKZ

- Progressive BKZ

### Fpylll

- Check coverage of FPLLL coverage, what is and isn't covered by FPYLLL? For example, sieving is not.
- Refactoring to make the code more modular/easier to understand
- Function-level and high-level documentation
- Automatized attacks/scripts for challenges: SVP, LWE, NTRU

## Tentative Programme

- July 6 (Thursday): Tutorials/Getting people up to speed
- July 7 (Friday): Tutorials/Getting people up to speed

- July 10 (Monday):
- July 11 (Tuesday):
- July 12 (Wednesday):
- July 13 (Thursday):
- July 14 (Friday):

## Confirmed Attendees

- Martin Albrecht
- Léo Ducas
- Marc Stevens

If you'd like to attend, please send an e-mail to one of the maintainers of fplll.