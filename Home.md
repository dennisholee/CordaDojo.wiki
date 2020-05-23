Welcome to the CordaDojo wiki!

* Consensus - General agreement
* Provenance - Place of origin or earliest known history of something
* Immutability
* Finality

Business Requirements
* Asset - Support multiple class and types
* Identity - Requires participants to have an identity normally via x509 certificates
* Endorsement - Only involved parties to agree

![](https://solutions.corda.net/_images/CMN2_HLA_Corda_network.png)

Corda is the open source blockchain platform, enabling businesses to transact directly and in strict privacy, reducing transaction and record-keeping costs and streamlining business operations.

Corda Enterprise is an enterprise-ready commercial distribution of Corda specifically optimized to meet the demands of enterprises.

# Glossary 
* AMQP—The serialization mechanism used within Corda for everything except flow checkpoints and RPC.
* Artemis—The message queuing middleware used within Corda.
* CorDapp—Corda distributed application (dapp).
* Cordformation—A Gradle plugin that can be configured via your Gradle build scripts to locally deploy a set of Corda nodes.
* Counterparty—The other party in a financial or contract transaction.
* Gradle—Industry-standard build and deployment tool, used extensively within Corda.
* Kotlin—The language used to code Corda and is fully compatible with any JVM language.
* Kryo—The serialization mechanism used within Corda for flow checkpoints and RPC.
* Input—In Corda terms, a state that is used and consumed within a transaction. Once consumed, it cannot be reused.
* JVM—The Java virtual machine, which is the “computing machine” that Corda is executed within.
* Node—A communication point on the Corda network and also the provider of the virtual machine in which Corda runs.
* Notary Service—A network service that guarantees that it will only add its signature to transactions if all input states have not been consumed.
* Output—In the Corda model, a state generated from a transaction (note that multiple outputs can be generated from one transaction). They are then used as inputs for subsequent transactions.