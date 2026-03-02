# Midterm prep

## Lect02-crypto(1)

- substitution cipher
  - frequency attack
  - pattern attack
- CIA triad
- secrecy
- confidentiality
- privacy
- anonymity
- Data integrity
- Entity authentication
- Data authentication
- Signature
  - non-repudiation
- Signature vs authentication
  - signature convinces third party as well
  - authentication don't

### Symmetric encryption

- One time pad
- Stream cipher
  - psuedo random generator
  - ex) aes ctr mode
  - keystream reuse
    - can remove randomness
  - integrity not provided
- Block cipher
  - has padding

### modes of operation

- ECB
  - parallelizable
  - deterministic
    - no semantic security
- CBC
  - cannot be parallel
  - semantically secure
- ctr
  - semantically secure
  - parallelizable

### Message Authentication Code

- provides integrity
- example)
  - Hash based Hmac
  - 0 as iv and CBC's last block

### Authenticated encryption

- Encrypt and Mac
  - no semantic security
- Encrypt then Mac
  - safe to both CCA and CPA
- Mac then Encrypt
  - safe to CPA
  - might not to CCA

###

- CPA
- CCA
  - additionally, attacker has decrypt oracle

## Lect03-crypto(2)

### Diffie Hellman key exchange

- Alice sends $g^a text{mod} m$
- Bob sends $g^a text{mod} m$
- discrete log problem
  - given g, p and $g^a mod p$ find $a$

### RSA

- two large prime p and q
- n = p x q
- public key e
  - relatively prime to (p-1)(q-1)
- private key d
  - such that ed mod (p-1)(q-1) = 1
- c = m^e mod n
- m = c^d mod n

### Certificate and CA

- certificate has
  - identity
  - public key
  - time window of validity
  - CA signature

### hash vs secure hash

- hash
  - take arbitrary length input
  - output fixed length output
- Cryptographic hash
  - Collision resistance
  - Second pre-image resistance
  - pre-image resistance
- Second preimage resistance -> Collision resistance
  - proof by contradiction
- Pre-image resistance -> Second pre-image resistance
  - proof by contradiction
  - but only when domain is large enough

#### Expected time complexity breaking hash with n bit output

- big O omitted

  | Collision | 2nd pre-image | pre-image |
  | --------- | ------------- | --------- |
  | $2^{n/2}$ | $2^{n-1}$     | $2^{n-1}$ |

#### SHA1

- broken

#### Fingerprinting

#### One way hash chain

- set a password, and a hash it recursively n times
- client can prove having access to password n times to a server
  - without sending the password
  - by sending the nth hash of password
- server keeps last value, nth hash x, sent from client
  - if client sends a new n-1th hash y
    - server verify by H(y) = x
  - server knows this person must know original password

#### Password in Unix

    - passwd files stores hashed password
    - slow hash function
    - salting
      - deter pre-computation

#### Commitment scheme

- application to auction
- can use hash to hide bidded price
- sender(auction participant) is bound to the price
- requires pre-image resistance hash

## Lect04- secure communication

### session keys

- benefit
  - prevent replay attack
  - forward secrecy if using diffie Hellman key exchange

### Key Distribution Center

- KDC has key with both Bob and Alice
- Alice asks KDC "I wanna communicate with BOB"
  - securely
- KDC gives both Alice and Bob a session key
  - securely
- Alice and Bob communicate with the session key
- must be online all time
- but Certificate Authority can be offline

### Unilateral Authentication

- means one way authentication
- using timestamp
  - replay attack still possible within time window
  - A and B has to be synchronized
- using Nonce
  - a random challenge
  - can be extended to multilateral
    - (both ways)

### Station to Station Protocol

- Alice send $A=g^a \text{mod } p$ to Bob
- Bob does vice versa
- Alice send E(k, Sig(A, B))||certificate to Bob
- Bob does vice versa
- achieves forward secrecy

### Mediated Authentication with KDC

- use Needham-Schroeder Authentication protocol
- used in Kerberos Windows active directory
- Alice -> KDC
  - I wanna talk to Bob
  - sent with sequence number
- KDC -> Alice
  - ok use this key with Bob.
    - with sequence number
    - encrypted with $K_A$
    - and pass this ticket to Bob.
      - ticket is $K_B$ encrypted
        - says Bob use key $K_{A, B}$ with Alice
- Alice -> Bob
  - Bob here's the ticket. Prove you are bob
    - means Prove you got the key $K_{A, B}$
    - by decrementing $K_{A, B}$ encrypted sequence number
- Bob -> Alice
  - Yes I am Bob
    - decremented encrypted sequence number.
  - Prove you are Alice
    - means Prove you got the key $K_{A, B}$
    - by decrementing $K_{A, B}$ encrypted sequence number i chose
- Alice -> Bob
  - Yes I am Alice

#### Vulnerability

- attacker can impersonate A to B if using ECB
- bypass B's challenge
  - opening of second session,
  - ask B the answer of the challenge.

## lect05

### tcp-ip

- ip spooofing example
  - assume A, B and server are in same network
  - assume B can eavesdrop
  - B can impersonate A's and send SYN to server
  - Server sends SYN/ACK to A
    - A then sends RST to Server
    - but if A is under DOS attack
      - A can't listen SYN/ACK
  - B sends ACK to Server with eavesdropped info

- how to prevent iP spooofing
  - ingress filtering is a mitigation
    - at ISP level
  - use signatures and CA
    - this is too expensive

### routing

- ASN
  - 16 bit number for Autonomous systems
- Border Gateway Protocol
  - Business relationship
    - ISP peer connection
      - peer connection has no revenue
      - means less incentive
      - cannot trust peer to deliver packets
      - thus need for parent provider
  - BGP is advertisement of ASN+IP address range
    - AS A has `192.255.0.0 /16`
      - advertise `A 192.255.0.0 /16`
    - B listens to A's advertisement,
      - advertise `B A 192.255.0.0 /16`
- BGP rule
  1. Highest local preference
  2. Shortest AS Path/ lowest IGP cost to BGP egress(hot potato)
  3. Lowest Router ID
- Problem
  - BGP has none of CIA triad
- Common attack
  - prefix hijacking
  - one hop prefix hijacking
    - only works when the false advertised route is cheaper
      - less length
      - or more length but use Provider route -> customer route
  - interception = hijack + forwarding
    - steal packet but deliver properly
    - stealthy
- countermeasure
  - RPKI Resource Public Key Infrastructure
    - binds ASN to IP address
    - prevents hijacking
    - cannot prevent 1 hop hijacking
  - BGPsec
    - AS advertises route
      - but signs the (route+ advertisement recipient AS)
      - attacker cannot fake being friend with an AS
      - each advertisement contains cumulative signs by different AS involved in path
    - prevent false path
- implementation problem of countermeasure
  - valid legacy BGP advertisement cannot be ignored
  - allows attacker to pretend as valid legacy BGP

## Lect06 DOS

### SIFF Stateless Internet Flow Filtering

- enables receiver to control traffic
- path fingerprint provides authorization
- privileged packets have priority
  - never gets dropped by unpriviledged packet flood
- SIFF handshake
  - client sends EXP packet to server
  - routes attach cumulative marks to data
  - server sends back capability(sequence of marks)
  - client now sends data with capability (privileged)
- SIFF privileged data transfer
  - client can send privileged data now by attaching capability
  - each router in path check if mark is correct
- problem: sender can abuse capability
  - change router keys
  - regularly update client on new capability
    - only if server decides client isn't malicious

- Pros
  - lightweight at routers
    - stateless
  - incremental deployment possible
  - no trust trust/authentication between ISP/routers required
- Limitation
  - open to denial of capability
  - needs way to distinguish good/bad clients
  - attacker can Learn capability and share to botnet
