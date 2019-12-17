# How to correctly use big number arithmetic library GMP with int64_t / uint64_t types
There was a problem discovered in komodod with int64_t when it was used with GMP lib and appeared on the Windows platform.
Here is the problem description and solution.

## Problem description
In komodod int64_t is used for representing amount values.
In some cases we need to use GMP library for arithmetic operation on amount operand to avoid overflow.
It was discovered that GMP mpz_set_si(mpz, value) truncates that value on Windows.

The problem is in that that mpz_set_si has signature: 
`__GMP_DECLSPEC void mpz_set_si (mpz_ptr, signed long int);`
This `signed long int` has size of 8 bytes on Linux and 4 bytes on Windows 
So when we are trying to pass always 8-byte int64_t to 4 bytes 
 
