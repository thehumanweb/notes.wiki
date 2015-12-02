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

Pseudocode:

    class IPFS_2PSet:
       def initNew():
          randomData = randomly generated data of acceptable length
          hash = IPFS.add(randomData)
          encryptionKey = randomly generated key for encryption purposes
          initFromHash(hash, encryptionkey)
    
       def initFromHash(hash, encryptionKey):
          self.theSet = new 2PSet
          IPFS.pin(hash)
    
          # Need signature too/hash for verifying the state isn't corrupt
          # Optimisation: We can also store each add/remove elements in IPFS for avoiding element transfers when we've done same operation too; instead of one big blob we retrieve all the time
          stateHash = IPFS.add(theSet.serialize().encrypt(encryptionKey))
          # We don't have the currrent state, so we just set it to empty, that's fine, since it's a join operation
          IPNS.set("2PSet/" + hash, stateHash)
    
       def updateFromOthers():
          participants = IPFS.DHT.findprovs(self.hash) # a list of PeerIDs
          for participant in participants:
            participantState = IPFS.get("ipns/2PSet/" + hash).decrypt(randomKey).deserialize() # to a 2PSet
            self.theSet.join(participantState)
        
       def distributeState():
           stateHash = IPFS.add(theSet.serialize().encrypt(encryptionKey))
           IPNS.set("2PSet/" + hash, stateHash)

   