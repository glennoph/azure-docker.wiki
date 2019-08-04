# CIDR block
Classless Inter-Domain Routing (CIDR) notation is a shorthand representation of a subnet mask. 
It uses the number of bits to represent a subnet mask. 
- For example, a subnet mask of 255.0.0.0 uses 8 bits, hence it's written as /8. And a subnet mask of 255.255.0.0 uses 16 bits, which is written as /16 in CIDR notation

# Example
`10.0.1.0/24`
* 32 bit number, 8 bits x 4
* network mask: /24
  * first 24 bits of xx is network id
  * rest 8 bits is host id