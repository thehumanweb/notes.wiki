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
    
    
    syntax = "proto3";
    
    message DigitalSelfElement
    {
        message IPFSObject
        {
            string ipfshash = 1;
            string objecttype = 2; // objecttype = "2pset" can point to another 2PSet (a-la a directory, or index)
            string encryptiontype = 3;
            bytes passphrase = 4;
        }
        message DigitalSelfElementName
        {
           string uuid = 1;
           string name = 2;
        }
        oneof test_oneof {
            IPFSObject object = 1;
            IPFSObjectName name = 2;
        }
        string uuid = 4; // Textual form like 123e4567-e89b-12d3-a456-426655440000, for COW-optimized access
    }

This setup enables us to add, remove and re-add participants, ipfs objects, names for objects due to the UUID element - we can re-add an element by generating a new UUID; despite the limitations of 2P-Set, as it's actually a new element.
    
    string storeIPFSObject(string objecttype, string encryptiontype, byte[] data) // handy wrapper; returns uuid to element
    string addIPFSObject(string ipfshash, string objecttype, string encryptiontype, byte[] passphrase) // returns uuid to element
    string addElementName(string uuid, string name) // returns uuid for new element
    DigitalSelfElement getElementFromUUID(string uuid)
    list<string> getUUIDsReferredToByName(string name) // strings are uuids
    // probably also some variant that gives an iterator instead; if we can support that given how rapi
    void removeElement(string uuid)

    and to Teme side (this has a dself context)

    list<string> getUUIDsReferredToByName(string name)
    bool isElementName(string uuid)
    string getUUIDReferredToByName(uuid)
    bool isIPFSObject(string uuid)
    string getObjectTypeOfIPFSObject(string uuid)
    string storeIPFSObject(string objecttype, encryptiontype, byte[] data)
    byte[] getIPFSObjectData(string uuid)
    void removeElement(string uuid)

    as well as /dself/<uuid> for file access , or optionally /dself/<uuid of a nested d-self>/<uuid>

In the C++ side representation we can then store the 2Pset as a hash map uuid -> digitalselfelement for faster access.

