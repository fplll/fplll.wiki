In this page we disambiguate some of the quite terse error messages used in fplll.

# success
 
**Problem:**
Nothing to do, carry on - your output was successful.

**Solution:** N/A.

**Example:** N/A.

# "" (the empty status)
**Problem:** 
This error shouldn't be returned by any part of fplll: the RED_STATUS enum actually doesn't implement this.
**Solution:** N/A. If this is the only error message you have, you should probably open an issue on this repo.

**Example:** N/A.

# Infinite number in GSO: 

**Problem:**
This typically indicates that the precision used during the LLL algorithm was insufficient. 
This error is (currently) only thrown in the ```update_gso_row``` function in ```MatGSO```; in particular, it is thrown in the following code segment:

https://github.com/fplll/fplll/blob/dca813aeecba4dabd56c18752cc426d1c9235408/fplll/gso_interface.cpp#L156

**Solution:**
Increase the precision used during LLL. 
If using the command line, this can be done by using the ```-p``` flag.
If using fplll as a library, this can be done by using either the ```set_prec``` method (if using ```mpfr_t```), or by using a different floating point type (such as ```dd```).
If using fpylll, this can be done by using the ```set_precision``` method.

**Example:** 
Suppose we wish to set 100 bits of floating point precision. Below, we show how to do this for each approach.

***Command line:***

    latticegen q 50 25 40 b | ./fplll -a bkz -b 15 -p 100

Note that the ``-p`` option can only be used from the command line when using BKZ. 

***fplll:***

   ```FP_NR<mpfr_t>::set_prec(100); ```

***fpylll:***
```
     from fplll import FPLLL  
     FPLLL.set_precision(100)
```
***

# Infinite loop in Babai:
Everyone's favourite. This error is returned from the ```babai()``` method in the ```LLLReduction``` class: in particular, at https://github.com/fplll/fplll/blob/ffbbfe1a6e37f6b135d3544e6c400a866db65cfe/fplll/lll.cpp#L192. 
This typically indicates that the precision used for the LLL reduction wasn't high enough.

**Solution:** 
See above.

**Example:**
See above.
 
# Infinite loop in LLL:
This error occurs when the LLL wrapper fails to produce an LLL-reduced basis after the maximum number of iterations.
This typically indicates that the algorithm has gotten stuck on Lovasz's condition and so gets stuck iterating over the early indices of the basis.
 
**Solution:**
Either use the proved version of LLL, or use higher precision.

**Example:**
***Command line:***

```latticegen q 50 25 30 b | ./fplll -a lll -m proved ```

***fplll:***
Here we can simply change the LLL call i.e as opposed to calling ```fast_lll```, we can call ```proved_lll```.

# error in SVP solver:
This error means that the enumerator did not return a solution to the enumeration.

**Solution:** 
This really depends on why the enumeration failed. Typically you'll have other error messages than this: if it happens from the default implementation, open a Github issue, as it's probably an error in the implementation.

N.B It's possible that this error can be thrown when enumerating over a basis with large entries (see [#373](https://github.com/fplll/fplll/issues/373)). 

# Error in BKZ:
This error is actually not used anywhere in fplll at the moment. As a result, all of the advice that applies for the empty error message also applies here.

# Time limit exceeded in BKZ:
This error means that the time limit parameter set inside the BKZParam object has been exceeded. 

**Solution:**

Increase the time limit. 

In particular, change the following parameter in the constructor (https://github.com/fplll/fplll/blob/115df50bc39b5197662fe3846fa0d9d70670583a/fplll/bkz_param.h#L85). 

This has a direct counterpart in the ```BKZEasyParam``` class in fpylll.

# Loops limit exceeded in BKZ:

This error means, similarly to above, that the maximum number of set loops for BKZ has been exceeded.

**Solution:**

Increase the loop limit. 

In particular, change the following parameter in the constructor (https://github.com/fplll/fplll/blob/115df50bc39b5197662fe3846fa0d9d70670583a/fplll/bkz_param.h#L84). 

This has a direct counterpart in the ```BKZEasyParam``` class in fpylll.

# Error in HLLL | increase of the norm |  error in weak size reduction:
These errors are analogous to the LLL/Babai errors described above.

**Solution:**

Increase the precision as described prior. Note that as HouseHolder requires less precision than other methods used in fplll, this should only occur on high dimensional bases.













 
