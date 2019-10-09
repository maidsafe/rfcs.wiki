This is a work-in-progress glossary for all the names, terms and definitions relating to the SAFE Network


## ABFT
Asynchronous Byzantine Fault Tolerance
## Ack
Acknowledgement, confirmation that a message has been received successfully
## Account
## AccountPacket
The account information stored on the network. Contains, keys, wallets, containers etc. Retrieved via password/passphrase hashing.
## Account Passphrase
Second of two-part password-passphrase used to locate account packet.
## Accumulating Node
The [node](#node) that collates the message and signatures before sending when the sending authority is multiple
## Accumulation at Source
When proofs are accumulated at the source of a message rather than the destination.
## Alpha 2 Network
## Appendable Data
Ability to append information to an existing piece of data, you cannot change what already exists. 
## Append Only Data
## Authenticate
Get permissions to perform requested functionality on the network
## Authenticator
## Autonomous
The ability for the network to manage data without human intervention.
## Authority
A label that is applied to any message that determines its ultimate destination.
## Bootstrapping
A process to join the network.  Anything that joins the network has to go through the Bootstrapping process.
## BLS
Boneh-Lynn-Shacham cryptographic scheme
## Browser
GUI for browser HTMl sites.
## Buffer
[Nodes](#node) additional to the minimum [group](#group) size that are required before a [split](#split) can occur to reduce merges.
## Chain
Links that couple together [identifiers](#Identifier) (descriptors).
## Chunk
## Churn
## CLI
Command Line Interface
## Client
## Client Account

## Concrete Coin
## Consensus
## Container
## CRUST
Communications in Rust. A generic networking library that essentially connects two nodes/peers/computers directly without an intermediate server. CRUST has now been replaced with [QUIC](#QUIC).
## Data
## DataChain
Data Chains are a container that allows large blocks of data to be maintained. These blocks can be validated by a [node](#node) on a network, close to the [data name](#Data-Name), to contain valid data that was guaranteed to have been correctly stored onto the network. 
## Data Name
## Data Type
## Disjoint Section
A group of Vaults defined by their [XOR Address](#XOR-Address) prefix.
## Elder Farming
## Encryption Key
## Farm Attempt
## Farming Success
## Fleming
## Gossip Event
Any piece of information that is sent across the Network using the [Gossip protocol](#Gossip-Protocol).
## Gossip Protocol
## Group
8 [Nodes](#node) with a close [XOR address](#XOR-Address)
## Hash
A cryptographic one way function that produces a fixed length representation of any input.
## Hole Punching
## Hop
Hop is when you have to travel through neighbouring [Sections](#section) in the network to reach your destination. 
## Identifier
## Identity
See SAFE-ID
## Immutable Data 
A data type that cannot be changed, nor deleted, and whose location is determined by the [hash](#hash) of the data itself. 
## Invariant 
A set of rules which enable the Network to maintain a stable state
## Kademlia
## Linked Data
Data which links via url to other data. (https://www.w3.org/standards/semanticweb/data)
## Maid Manager
## MaidSafeCoin
## Malice
## Maxwell
## Merge 
Merging is what happens when there are too few [nodes](#node) (below minimum [group](#group) size) in a [Section](#section) so the nodes ‘merge’ with another Section.  You can only merge with a [sibling](#sibling).   
## Message
In this context it’s any network operation ([gossiping](#Gossip) messages, [relay](#Secure-Message-Relay)  messages, new [node](#node) joining, [consensus](#consensus).
## Mock Network
## Mutable Data
## Neighbour 
Relations to [sections](#sections) determined by the Network [Invariant](#Invariant). Neighbours are those sections which prefix differ by one bit, i.e the neighbour of ‘01’ is ‘11’ and ‘00’, ‘10’ is not a neighbour as you have to change both the ‘0’ and the ‘1’ (bits).
## Network Event 
[Nodes](#node) attempt to communicate ‘truths’ to each other on the network.
## Node
An individual device on the network.
## Node Age
An autonomous and decentralised [node](#node) reputation system that ranks nodes based on their age. 
## NRS
## PARSEC
Protocol for Asynchronous, Reliable, Secure and Efficient [Consensus](#Consensus) = an algorithm that orders votes.
## Passphrase
## Password
## PBKDF
## Persona 
## Prefix
First numbers (bits) at the beginning of the [XOR address] 
## Proof-of-Resource
CPU, reliability & bandwidth: features a new node needs to prove on a continuous basis. 
## Proxy 
Acts as an intermediary between the [client](#client) and the network / single [authority](#Authority)
## Public Key
See SafeKey
## Public Name
NRS service string used as human readable reference to a xourl. Uses the Name Resolution System.
## Public Identity
[Public Key](#Public-Key) and [Encryption Key](#Encryption-Key)
## Published Data
## QUIC
## Quorum 
Quorum is the minimum number of [nodes](#node) needed to cast a vote before an action can take place.
## RDF
## Relay
## Routing
## RPC
## Rust
## Safe Client Libs (SCL)
## Safecoin
## SAFE CLI
## SafeKey
Public accessible BLS key, stored at a xorurl derived from the BLS key. The Key contains info on the balance of safecoins for that key. Each key will have generated a secret key, not stored (automatically) on the network. This is required to spend safecoins.
## SafeID
RDF data struct based upon webid.
## Safe Network App
## Secure Message Relay 
A way of validating the senders of [messages](#message) (not the messages) across [Disjoint Sections](#Disjoint-Section) of the Network.
## Secret
## Section
A subset of all the addresses on the network.
## Section info 
An object that has info on the [section](#section) including [prefix](#prefix), version, members — [public identity](#public-identity), previous [hash](#hash), hash.
## Self Encryption
## Sharding
The process by which sections change size, the location of responsibility and often their Neighbours due to splits and merges.
## Shared Data
## Sibling
A special case of neighbours. Siblings [prefixes](#prefix) differ by only 1 bit at the very last bit. In the example above 01 would be the sibling to 00. Siblings are of particular importance in the case of mergers
## Solid
## Split
A split occurs in a section when the section gets too big and unbalanced.
## Structured Data
## Swarm
The process by which one [node](#node) in a [Section](#Section) shares a received [message](#message) with every other node in that Section.
## Testnet
## UDP
## Unpublished Data
## Vault
## Vector
## Version 
The members of a [section](#section) at a given point in time.
## Versioned Data
Built atop AppendOnlyData, it uses timestamps for keys and data at a given version is entered as the value.
## Wallet
Data struct on SAFE. Unpublished. Houses SafeKey's Secret Key, links to the Public SafeKey for receiving funds. Can be names (for ease of use). May contain many Wallets. A default wallet may be defined.
## Wallet Address
## WebID
https://dvcs.w3.org/hg/WebID/raw-file/tip/spec/identity-respec.html
## XOR Address
Every node or piece of data in the Network has a XOR Address, which is a 256-bit long identifier.
## XOR URL   
