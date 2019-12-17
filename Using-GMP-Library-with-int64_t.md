# How to correctly use big number arithmetic library GMP with int64_t / uint64_t types
There was a problem discovered in komodod with int64_t when it was used with GMP lib and appeared on the Windows platform.
Here is the problem description and solution.

## Problem description
In komodod int64_t is used for representing amount values.
In some cases we need to use GMP library for arithmetic operation on amount operand to avoid overflow.
It was discovered that GMP `mpz_set_si(mpz, value)` function truncates the value parameter on Windows.

The problem is in that that mpz_set_si has signature: 
`__GMP_DECLSPEC void mpz_set_si (mpz_ptr, signed long int);`
This `signed long int` has size of 8 bytes on Linux and 4 bytes on Windows ([https://en.cppreference.com/w/cpp/language/types](https://en.cppreference.com/w/cpp/language/types))
So when we are trying to pass always 8-byte int64_t to 4 bytes it is truncated.

## Solution
To be correct we cannot use mpz_set_si, mpz_get_si, and also mpz_set_ui and mpz_get_ui (the last two are for unsigned long int) with int64_t or uint64_t type because the `long int` type has variable length on vaious platform.
GMP library has special functions mpz_import and mpz_export which allow to load/unload integers of various types.

There is an implementation of 


## Warning

Please also be careful when using GMP arithmetic functions which accept base types as the second operand because of the same problem.
For example, load int64_t value into mpz_t variable instead using int64_t value as a mpz_add_ui parameter:
Incorrect:
```
mpz_t mpzValue;
mpz_init(mpzValue);
mpz_set_si64(mpzValue, 0x200000000000000000LL);
int64_t int64Value = 0x100000000000000000LL;
mpz_add_ui(mpzValue, mpzValue, int64value);  // int64value will be truncated on Windows
```

Correct:
```
mpz_t mpzValue1, mpzValue2;
mpz_init(mpzValue1);
mpz_init(mpzValue2);
mpz_set_si64(mpzValue1, 0x200000000000000000LL);
int64_t int64Value = 0x100000000000000000LL;
mpz_set_si64(mpzValue2, int64value);
mpz_add(mpzValue1, mpzValue1, mpzValue2);  
```



 
