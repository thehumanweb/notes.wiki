**G-Set**

Set union is commutative and convergent; hence it is always safe to have simultaneous writes to a set which only allows addition. You cannot remove an element of a G-Set.

**2P-Set**

2-phase sets consist of two g-sets: one for adding, and another for removing. To add an element, add it to the add set A. To remove e, add e to the remove set R. An element can only be added once, and only removed once. Elements can only be removed if they are present in the set. Removes take precedence over adds.

**This is how to store a 2P-set in IPFS**
* A random object is generated and stored in IPFS, henceforth HASH
* A random key for encryption is generated, henceforth SET_KEY
* Participants in the 2P-set perform IPFS pinning of HASH
* Participants store their changes to the 2P-Set under their ipns/PeerID/2PSet/HASH encrypted with SET_KEY [this can be individual IPFS elements, too, to avoid fetching if you already did the mod locally]
* The changes by participants can be found by IPFS DHT findprovs HASH, listing PeerIDs hosting that HASH, and looking up for each, /ipns/PeerID/2PSet/HASH, decrypting HASH with SET_KEY and verifying the signature
* The 2P-Set is made by commuting the changes done by participants (a CRDT is a data type designed so that operations on it commute - give the same result independent of the order in which they are applied)

**Improvement methods**
* The participants can find each other's Tor hidden service through /ipns/PeerID/2PSet/HASH-participants and decrypting this with SET_KEY
* Participants are also advised to establish communication with eachother over Tor hidden services as to have instant replication done by sending their modifications to the 2P-set (saving expensive IPNS lookups)
* Participants can also over Tor hidden services, when all participants are online, garbage collect removed items and concur on a new pre-modifications state, keeping 2P-set footprint/bandwidth at a minimum.

This gives:
* Fast, distributed non-synchronised adds to the 2P-set
* Fast, distributed non-synchronised reads of the 2P-set
* Fast, distributed non-synchronised removals in the 2P-set
* Future means to keep the 2P-set footprint/bandwidth usage minimum