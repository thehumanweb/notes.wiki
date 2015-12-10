**G-Set**

Set union is commutative and convergent; hence it is always safe to have simultaneous writes to a set which only allows addition. You cannot remove an element of a G-Set.

**2P-Set**

2-phase sets consist of two g-sets: one for adding, and another for removing. To add an element, add it to the add set A. To remove e, add e to the remove set R. An element can only be added once, and only removed once. Elements can only be removed if they are present in the set. Removes take precedence over adds.

Pseudocode:

    class IPFS_2PSet:
       def initNew():
          randomData = randomly generated data of acceptable length
          hash = IPFS.add(randomData)
          encryptionKey = randomly generated key for encryption purposes
          initFromHash(hash, encryptionkey)
    
       def initFromHash(hash, encryptionKey):
          self.theSet = new 2PSet
          self.encryptionKey = encryptionKey
          self.hash = hash
          IPFS.pin(self.hash)
    
          # Need signature too/hash for verifying the state isn't corrupt
          # Optimisation: We can also store each add/remove elements in IPFS for avoiding element transfers when we've done same operation too; instead of one big blob we retrieve all the time
          # in that case we'd be pointing stateHash to the topmost linked list element
          stateHash = IPFS.add(self.theSet.serialize().encrypt(encryptionKey))
          # We don't have the currrent state, so we just set it to empty, that's fine, since it's a join operation
          IPNS.set("2PSet/" + self.hash, stateHash)
    
       def updateFromOthers():
          participants = IPFS.DHT.findprovs(self.hash) # a list of PeerIDs
          for participant in participants:
            participantState = IPFS.get("ipns/2PSet/" + self.hash).decrypt(self.encryptionKey).deserialize() # to a 2PSet
            self.theSet.join(participantState) 
        
       def distributeState():
           stateHash = IPFS.add(self.theSet.serialize().encrypt(self.encryptionKey))
           IPNS.set("2PSet/" + self.hash, stateHash)

       def add(element): # non-blocking
           self.theSet.add(element)
           async self.distributeState()
    
       def remove(element): # non-blocking
           self.theSet.remove(element)
           async self.distributeState()   
    
       def currentState():
           self.updateFromOthers()
           return self.theSet
      
       def mostRecentlyUpdatedState():
           return self.theSet
       

**Improvement methods**
* Store elements individually in IPFS and store state as one-two linked list (adds and removes) in IPFS, not full state to utilize IPFS dedup functionality. 
* The participants can find each other's Tor hidden service through /ipns/PeerID/2PSet/HASH-participants and decrypting this with SET_KEY
* Participants are also advised to establish communication with eachother over Tor hidden services as to have instant replication done by sending their modifications to the 2P-set (saving expensive IPNS lookups)
* Participants can also over Tor hidden services, when all participants are online, garbage collect removed items and concur on a new pre-modifications state, keeping 2P-set footprint/bandwidth at a minimum.

This gives:
* Fast, distributed non-synchronised adds to the 2P-set
* Fast, distributed non-synchronised reads of the 2P-set
* Fast, distributed non-synchronised removals in the 2P-set
* Future means to keep the 2P-set footprint/bandwidth usage minimum

**Variant: Moderated/Read-only 2P-set**

* Moderator generates a private/public key pair and stores the public key in IPFS
* A <hash>_proposed object is stored in IPFS
* Participants are given the hash, the location of the public key
* The moderator stores his changes encrypted with his private key, which can be decrypted with the public key
* Non-moderator stores his changes encrypted with the public key and keeps a local copy of his changes; and publishes <hash>_proposed in his IPNS and pins <hash>_proposed object.
* The state of the 2P-set is established by the union of the individual change sets (not with suffix _proposed) being decrypted with public key of the moderator ; hence only the change sets approved by the moderator becomes the state.
* The moderator can see any proposed changes by searching for <hash>_proposed and merge them into the set by decrypting the changes with his private key and merging, publishing state.

