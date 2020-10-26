## Dates ##
19 and 20 November 2021

## Format ##

We are going to coordinate using https://fplll-days-6.zulipchat.com/ 

The rest is TBD.

## Projects ##

*Add project ideas here*

### CI ###

Revisit how we're doing CI. Should we switch to GitHub actions? Should we support more platforms? 

See
- https://github.com/fplll/fplll/pull/433 and 
- https://github.com/fplll/fpylll/pull/184

### Triage Tickets ###

### Friendlier G6K: BKZ ###

G6K could do with a higher-level BKZ calling point.

### Friendlier FP(y)LLL: SVP/CVP ###

Calling `CVP.closest_vector` is usually the last thing you want to do if you want your answer quickly. Make it do the right thing™.

### Better Sage Integration: Faster Defaults ###

Sage requires `proof=True` to enable the fast, good stuff for BKZ. That won't change, but we could preprocess with `proof=False` first to make the final provably correct run cheaper.

### Gram-BKZ for Sage ###

## Attending ##

*Please sign up on Zulip and add your name and time zone below. If you don't have edit rights here, send an e-mail to the organiser (Martin Albrecht)*

- [Martin R. Albrecht](https://malb.io) GMT
- Joe Rowell, GMT
- Léo Ducas, GMT+1 (Amsterdam)
- Marc Stevens, GMT+1 (Amsterdam)
- Wessel van Woerden, GMT+1 (Amsterdam)
- Shi Bai, GMT+8 (Beijing)
- Emmanouil Doulgerakis, GMT+1
- Fernando Virdia, GMT
- Jens Zumbragel, GMT+1
- Simon Pohmann, GMT+1

### Organisers ###

- Martin R. Albrecht
- Léo Ducas