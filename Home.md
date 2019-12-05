# CTU FEL Communication Security Class

## Introduction

This site is designed to provide reference materials and reading for the students and teachers of the communication security class. It is meant to be a forum where we share assignments, libraries/code and materials with the students.

Pull requests with improvements and additional materials from students are appreciated, as well as questions and comments. 

## Textbook

I (Martin) don't like to use slides to convey complex and fragile information, where a little bit of mis-understanding can render a whole lot of work meaningless. Security falls squarely in this bucket. Therefore, we don't teach with slides. We work with, in my opinion, the best college-level textbook of information security. Ross Anderson's [Security Engineering](https://www.cl.cam.ac.uk/~rja14/book.html) will provide most of the materials. The course is based on the Second Edition, but we will liberally pick from the third edition before we make the switch completely.

## Lecture Plan

We teach in blocks. Due to the fact that all teachers are security practitioners and have other professional obligations, we will adapt the schedule to our travel plans. This means that we will liberally turn lab timeslots into lectures and vice-versa. Apologies for the disturbance, but, this is a security class, right?

### Introduction

* Definitions of basic terms
* Security concepts and properties
* Discussion of tradeoffs in security

Reading: [What is SE?](https://www.cl.cam.ac.uk/~rja14/Papers/SEv2-c01.pdf)
Additional reading: [Opponent modelling](https://www.cl.cam.ac.uk/~rja14/Papers/SEv3-ch2-sep16.pdf)

[Some things never change](https://www.cs.virginia.edu/~evans/cs551/saltzer/) Thanks to U of Virginia for maintaining this foundational paper.

### Protocols 1

First introduction into security protocols, so that we can start introducing Cryptography in the next block. We actually split the protocols block into two parts, and this is the easy one.

Authentication, passwords, ...

Reading: [Protocols](https://www.cl.cam.ac.uk/~rja14/Papers/SEv2-c03.pdf)

Additional Resources: 

[ArsTechnica Car Theft](http://arstechnica.co.uk/cars/2015/06/mysterious-car-burglaries-signal-amplification-or-brute-force-hacking/)

[KU Leuven Blog about the paper](https://www.esat.kuleuven.be/cosic/fast-furious-and-insecure-passive-keyless-entry-and-start-in-modern-supercars/)

Note that the topic of attacks on car authentication is treated in the third edition chapter on [Protocols](https://www.cl.cam.ac.uk/~rja14/Papers/SEv3-ch4-sep16.pdf) 

### Cryptography

We will rely on Anderson again (and by now, you should have guessed that buying the book would be an excellent idea...)

[Security Engineering, 3rd edition, Chapter 5](https://www.cl.cam.ac.uk/~rja14/Papers/SEv3-ch5-oct12.pdf)

For nitty-gritty details and excellent presentation of traditional algorithms, Menezes is still my preferred reference. **BEWARE**: It is almost 20 years old by now! 

[Handbook of Applied Cryptography](http://cacr.uwaterloo.ca/hac/)

### Protocols 2 

Reading - second half of the chapter: [Protocols](https://www.cl.cam.ac.uk/~rja14/Papers/SEv2-c03.pdf)

### TLS & Family

Unlike the above sections, the information about TLS provided by Security Engineering is bit lightweight. That is actually perfectly fine for a reference textbook, but we will rely on some additional details.

Please, consider the excellent resource below:

[TLS 1.2 Anatomy](https://tls.ulfheim.net/)

[TLS 1.3 Anatomy](https://tls13.ulfheim.net/)


### GSM/3G/LTE Security Protocols

(to be completed as we go)

### Blockchain and Cryptocurrencies 

(to be completed as we go)

### Web Server Security

(to be completed as we go)

## Lecture Plan

Labs are taught and evaluated in the block system. You will enjoy four blocks, each with a different teacher, but all of them coordinated and supervised by Tomas Komarek.

Block 1: Basic crypto and side channel attacks. In this block, we will use your existing knowledge of crypto (you took the crypto algo class offered by our Dept. of Mathematics, right?) to play with some elementary attacks. This hands-on experience will help you to understand some more complex crypto concepts better, as we get to them in class. 

Block 2: Web server security

Block 3: Passwords and hashes

Block 4: Blockchain and Bitcoin