## Best idea so far

Stack would be:

* Kademlia DHT runs on handful of seed servers we run/pay for, with data temporarily backed up (expiry date)

* Client comes packaged with python Kademlia pointing to those seed servers

* Client Kademlia (which uses UDP, not TCP) will need to be patched to use a [UDP Proxy](https://gist.github.com/vxgmichel/b2cf8536363275e735c231caef35a5df) in order to communicate over I2P. Tor will not work (circuit based, can't accomodate UDP packets)

* All values will be encrypted according to a specific private key:
    * Private key in case of private journal?
    * 1:1 shared key in case of DM, or even posts which travel through contact networks
    * Group shared key in cases of groups/region
    * Private key everyone with the client has can decrypt "world" messages

* All keys encrypte as well?

## P2P

### Messenger based

#### Briar Messenger

Most advanced? Built in Java. Works on Android and as a headless server.

### Syndication based

* https://syndie.de/index.html

* https://github.com/redhog/cliqueclique

### File sharing based

* [IPV8 (Python)](https://py-ipv8.readthedocs.io/en/latest/basics/overlay_tutorial/)

* Kademlia ([Python implementation](https://github.com/bmuller/kademlia))

* even better: [Kad.py](https://github.com/lawriebrown/kad.py)

* IPFS ([Python tutorial](https://medium.com/python-pandemonium/getting-started-with-python-and-ipfs-94d14fdffd10))

* Tahoe-LAFS

### Chat-room like implementations

* [Cabal](https://github.com/cabal-club)

### Blockchain based

* [LBRY SDK in Python](https://github.com/lbryio/lbry-sdk)

### Direct p2p?

* [pyp2p](https://github.com/StorjOld/pyp2p)

## Server/Client


## TOR/I2P

### Python implementations

* https://github.com/Marten4n6/TinyTor