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

# Corda Deployment

## Corda Firewall
![](https://cdn-images-1.medium.com/max/800/1*POgZNLEA-yx15QSUgTnTZg.png)

Src: [https://www.corda.net/blog/peer-to-peer-enterprise-blockchain-networking-with-the-corda-firewall/](https://www.corda.net/blog/peer-to-peer-enterprise-blockchain-networking-with-the-corda-firewall/)

![https://docs.corda.net/en/images/node_bridge_float.png](https://docs.corda.net/en/images/node_bridge_float.png)
Src: [https://docs.corda.net/docs/corda-enterprise/4.2/corda-firewall-component.html](https://docs.corda.net/docs/corda-enterprise/4.2/corda-firewall-component.html)

[https://www.corda.net/blog/corda-firewall-components-pki-deployment/](https://www.corda.net/blog/corda-firewall-components-pki-deployment/)



Corda RPC Reconnecting Client
[https://www.corda.net/blog/corda-rpc-reconnecting-client/](https://www.corda.net/blog/corda-rpc-reconnecting-client/)

# VOLTRON

What is it: Voltron is led by R3 and CryptoBLK with tech supported by Microsoft’s cloud platform Azure. Voltron has onboarded 12 partner banks.

Partners:.

Description: Voltron uses R3’s DLT platform to digitize paper-based letters of credit (LOCs), a highly manual process today that banks are anxious to digitize in order to reduce fraud and speed up document turnaround. The consortia has been making headway in trade finance with its DLT platform called Corda.

Milestones: Corda’s first blockchain plateform for businesses was unveiled in 2016. In May 2018, HSBC and ING used Corda, in partnership with CryptoBLK, to successfully complete a LOC for Cargill to ship soybeans from Argentina to Malaysia. In July 2018, R3 pivoted to B2B with Corda Enterprise, a business application of its commercial B2C blockchain.

Src: [https://disruptionbanking.com/2018/11/06/the-5-trade-finance-consortia-testing-blockchain/](https://disruptionbanking.com/2018/11/06/the-5-trade-finance-consortia-testing-blockchain/)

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