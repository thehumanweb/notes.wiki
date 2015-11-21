A QML/JS application within the Human Web lives inside the following application model:

* The QML/JS application is sandboxed.
* Basic enablers are preloaded (QtQuick 2.2, etc) and can be used in the sandbox.
* Not able to load additional QML plugins w/ shared objects (enforced in qmldir parser)
* The QML/JS application has to be hosted in IPFS with a /qmldir and /main.qml and encryption of sources is not possible.
* IPFS QML extension to optimize if /ipfs exists, to use file:/// (for source: IPFS.uri(hash) in QML)
* No file system access beyond /tmp and on some cases, /ipfs, or host system needed for interaction. No ability to store data in local storage through file system can be assumed.
* A restricted QNetworkAccessManager is set on the QML engine that only lets you speak to local IPFS daemon (all 'source:' in QML) over HTTP
* The IPFS QML extension permits you to store arbitrary data into IPFS, unencrypted (non-default) or encrypted with a randomly generated passphrase.
* A QML gRPC library is preloaded into the sandbox and can create a channel to Nest Manager gRPC server locally only, or to a Tor hidden service.
* The application can only connect with gRPC to permitted Tor hidden services unless allowed specifically after declaring them in it's info.
* The application has a one-time key to register with the Nest Manager with.
* gRPC library lets you register local gRPC servers
* Nest Manager lets you publish those servers as Tor hidden services
* The Nest Manager gives you a gRPC channel to a Digital Self gRPC server, where you can register named IPFS hashes and passphrases with in a standard file system fashion.
* The Nest Manager can help you with stating cache or publish policies on certain IPFS objects (get off device quickly, available for reading always, store in local network, store for global access, etc)
* If you need heavy computation needed on IPFS objects, spawn a Go based process with the Nest Manager by passing IPFS hash of the source code and sufficient Digital Self containing the objects and speak to the process over gRPC.