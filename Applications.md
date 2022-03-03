Here is a non-exhaustive list of applications of Hensel codes:

# Error-Free Computation

Hensel codes were first studied to address the problem of error-free computation - computation free of rounding errors. It seems fair to say that this is the most well-known application of Hensel codes in engineering sciences. There is a large number of applications that deal with fractional data including machine learning, statistics, finance, image and signal processing, model predictive control, and so on. Hensel codes can be used to encode fractional data as integers so one can carry error-free computations over the integers and then decode the results to obtain the fractional equivalent of the performed computations.

# Parallel Computation

The HenselCode gem is currently offering a single type of Hensel codes. However, there are many other types, including those associated with multiple distinct primes. This type of Hensel code is composed of multiple digits, which are independent of each other and therefore can be computed in parallel. 

# Homomorphic Encryption

Hensel codes are embodied with many isomorphisms and homomorphism which can be very useful for homomorphic encryption. Any homomorphic encryption scheme that operates over the integers can use Hensel codes to encode fractional data and homomorphically encrypt and evaluate that data. 

# Multiparty Computation (MPC)

Many MPC protocols are based on secret sharing schemes. These secret sharing schemes often work over the integers. With Hensel codes, one can encode fractional data into integers and use secret sharing schemes to generate shares of those integers. Due to its homomorphic encoding, Hensel codes will allow computations on integer shares that are equivalent to computations on rational shares.