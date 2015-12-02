A digital self is:
* An abstract concept of all the data you have created/stored or gotten shared with you
* It contains all the (unnamed) data objects, their types (ideally with description of how to read the object), optional encryption type and passphrase/key to use to read the data (example: you rarely name your mobile phone photos when taking them)
* It contains non-unique names/tags for data objects (initially unnamed but you may tag them later)
* Decentralized (you can access it and it's data from anywhere)
* Create-able (create a whole new digital self without any ties)
* Fragmentable (give only access to part of it)
* Nest-able (create digital self that is nested beyond another digital self)
* Copy-able (give full access to it, but not ability to modify the original)
* Share-able (give full access to it and ability to modify)
* Tangible enough for factual code to interface with it through standard means

A digital self is a [[2PSet]] consisting of protobuf-serialized messages on form of:

    message DigitalSelfElement
    {
        message IPFSObject
        {
            string ipfshash = 1;
            string objecttype = 2; // objecttype = "2pset" can point to another 2PSet (a-la a directory, or index)
            string encryptiontype = 3
            string passphrase = 4
        }
        message IPFSObjectName
        {
           string ipfshash = 1;
           string name = 2;
        }
        message Participant 
        {
            oneof test_oneof {
                    // this is a bit shit
                  string ipns_peerid = 1;
                  string tor_hiddenservice = 2;
            } 
        }
        oneof test_oneof {
            IPFSObject object = 1;
            IPFSObjectName name = 2;
            Participant participant = 3;
        }
        string uuid = 4;
    }

This setup enables us to add, remove and re-add participants, ipfs objects, names for objects due to the UUID element - we can re-add an element by generating a new UUID; despite the limitations of 2P-Set, as it's actually a new element.
