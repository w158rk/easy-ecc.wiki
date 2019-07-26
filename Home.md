This is a project developed for ECC and is forked from esxgx/easy-ecc. However, it is pretty different from the original project in terms of point arithmetic algorithms and cryptographical algorithms. 

# Current Functions 


# Performance 

## Environment 

* Processor : Intel® Core™ i5-7300U CPU @ 2.60GHz × 2 
* Memory : 3.9 GiB 
* OS : 4.18.0-25-generic
* Virtualize : Oracle 
* Compiler : GNU gcc version 7.4.0
* No -O when compiling

| operation | time consumption (ms) | notes | 
| -- | -- | -- | 
| encryption | 53 | use 2 scalar multiplications per call |
| decryption | 27 | use 1 scalar multiplication per call |
| make key | 26 | use 1 scalar multiplication per call |


# Todos 

* Signature and Verification 
* MontGomery Ladder
