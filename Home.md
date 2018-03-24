_Welcome to the Computable Protocol Wiki! We will create living documents here early and often to keep our community updated on research & development, proposals, tutorials, FAQs and more. You will get an early look at our work in progress, sometimes in a raw form, because we think openness is crucial for bringing collaborators together around our shared goals. In addition, we will publish formal technical papers on an ongoing basis as our research solidifies. We invite feedback, questions, and contributions both here and in our other repos -- just open an issue and we will review!_

# Computable
**Tokenized Data Marketplace for Intelligent Agents**

## Motivation
### Making the World Computable
Artificial intelligence (AI) has unlocked a new computing paradigm based on probabilistic inference, where machines can deduce insights directly from data without hardcoded rules and filters. As a result, computational science has extended to real-world systems that have been too multivariate, complex, and stochastic to model with math theorems and simple rules-based computing. In effect, AI has made the world more computable.

However, AI relies on data, which remains an incredibly fragmented resource even in the age of the Internet. As long as data primarily exists in silos, inaccessibility will rate-limit the progress that AI can make. Fortunately, blockchain technologies offer new Internet primitives that can break these walled gardens down. Public blockchains enable transparent data provenance, making fair attribution on the web a far easier task. Permissionless and immutable, they can garner trust and participation that cuts across traditional corporate, national, and cultural boundaries. Finally, protocol tokens working in concert with blockchains offer economic incentives for sharing data that thus far have been missing. Taken together, these features will redefine what it means to own data on the Internet and unlock new global markets based on transacting data.

Computable Labs is leveraging these tailwinds to develop a new kind of decentralized network that crowdsources data and makes it available for learning agents, whether human or autonomous. Our protocol token design economically incentivizes one group of participants to supply data to the network and another group to curate data for relevance and quality. Network data will be organized so that everything can be queried, transacted, and transmitted within a single coordination layer. In particular, all data on the network will be algorithmically accessible, enabling a future in which computational agents can autonomously request and procure data required to meet their objectives. Without such universal access, data would remain disparate and hard to use even if openly available on the web. The network becomes increasingly valuable as data accrues on it over time, which also magnifies the importance of the network’s ability to query across all that data in a unified way. If the network is successful in better organizing the world’s data, we can unleash public data resources that will be more discoverable, usable, and ultimately more valuable on-network than off-network.

In the near term, network use cases include data markets, data on demand and as a service, and data cooperatives for scientific disciplines e.g. genomics. The long-term ambition of this project is to encode the physical world into structured data so intelligent agents can learn and simulate any kind of real-world complex system from large cities to human biology.


### [Data Entrepreneurs]

### [Data Commons and Cooperatives]



## Network Overview


### Token-Curated Data Registries
Token-curated registries (TCRs) have attracted attention because they enable information networks that elegantly align the economic interests of participants with achieving the networks’ goals. While TCR designs vary widely, the basic premise is to incentivize a crowd to curate information in the form of lists (registries) using native tokens. Curators effectively pay to play by bonding a registry’s tokens and profit from ownership if the registry grows in popularity and market demand rises for buying token access to it. Since a registry’s success depends on the quality of its content, curators are highly motivated to not only pick registries they expect to grow in value, but also actively participate in improving the quality of those registries.

The type of information being curated is arbitrary. Those who create a TCR get to define the set of rules that dictate the content, governance, and economics associated with a decentralized list. For example, a TCR can incorporate complex bonding curves for how tokens are minted and sold, or it can simply base token value on their open market exchange prices. It is typical and maybe best practice for token holders to have voting power proportional to their holdings, but that is not necessarily a codified requirement. Meanwhile, the topical focus of registries can range widely from news to weather to art to science and much more. In summary, TCRs present a network design paradigm that is highly flexible and can potentially become an important new primitive for decentralized protocols.

The Computable network applies principles reminiscent of TCRs to the curation of high-quality datasets for research and machine learning applications. A Data Registry is effectively a blockchain-based list that points to publicly accessible data stores. Each registry is created to collect and organize a dataset with a particular goal in mind. For example, a biopharmaceutical firm may start a registry to crowdsource genomics data for precision medicine research. A meteorologist could meanwhile initiate one to continuously crowdsource up-to-date weather data for forecasting. Another more general function of the Data Registry is to fulfill demand-driven requests for data. For example, a machine learning engineer can lean on the platform to create economic incentives for crowdsourcing a valuable set of training data on demand, whether that data is related to images, mapping, natural language, autonomous vehicles or otherwise. Each Data Registry can be considered a localized data market complete with its own buyers, sellers, investors, and a market capitalization reflecting the moves those actors make. The overall network of data registries will evolve into a broader marketplace that can connect these localized economies together as they come online over time.

The data network is fully permissionless. Anyone can be a Creator and start a Data Registry simply by implementing a smart contract within the framework of our protocol. Anyone can join a project by contributing data as a Maker or curating data as Curator. Similar to TCRs, each Data Registry comes attached with a Registry Token that incentivizes high-quality curation and strong governance of the registry. An umbrella Network Token meanwhile coordinates the effort of network Stewards to perform quality control across all registries while also operating and developing the network’s unified query capabilities. Additional details about the network’s stakeholders and token model follow.

![Network overview](https://github.com/computablelabs/wiki/blob/master/images/Network_overview_20180323.png)

### Registry Tokens
Registry Tokens are native to the Data Registry that creates them. Their issuance and economics are designed into the smart contract that implements a Data Registry. Registry Tokens may or may not hold value. Mechanically, all they simply do is measure contributions made to a registry. Contributions can come in the form of work or investment. Some participants can earn Registry Tokens by contributing or curating data, while others might buy and bond Registry Tokens to build token ownership on the registry. Whether or not those holdings create financial value depends on how a registry assigns economic value to token ownership. They might simply reflect acknowledgements, much like film credits or research paper authorship, for contributing to a non-profit data project. However, a Data Registry can also be structured such that access requires payment that will be shared across all of its Registry Token owners. On the Computable network, such payments are distributed to Registry Token holders via Network Tokens that provide a medium of exchange and coordinate work across the entire network of data registries. Network Tokens and their roles are discussed in more detail later.

### Creators
Anyone can become a Creator by designing and implementing a Data Registry smart contract. Creators have maximal flexibility in specifying rules for governance, goals, and economics of a registry. Overconstraint would stifle creative designs, and ultimately free markets will choose to punish or reward a Data Registry design by evaluating its rules and choosing to participate or not. Notably, creators can themselves be AI agents. For example, a reinforcement learning agent could conceivably have the option to create a new data registry to gather data that it feels is critical for meeting its training objectives."

### Makers
Makers can be anyone that submits data to a Data Registry. They can be individuals or businesses. They can be philanthropists (contributing data for a cause) or entrepreneurs (contributing data to sell). Makers are likely not your common citizen. Most individual consumers do not care about making a few dollars by contributing personal data. If they do contribute personal data, it is likely out of altruism. Conversely, truly profit-driven Makers perceive enough incentive if they can gather and contribute data in large amounts since their rewards would scale appropriately. That can come from collecting data online (e.g. scraping) or offline (e.g. measuring, aggregating, and digitizing real-world data). Makers are also likely to be technologically sophisticated if they are joining blockchain networks in the first place. When we launch the network, we intend to gear any data registries we start towards this demographic, and we will help other Data Registry Creators to do the same.

### Curators
Curators play the crucial role of validating data for quality and relevance based on the criteria set for a Data Registry. They reach proof-of-stake consensus to decide what data should be recorded onto a registry. By default, the Creator of a Data Registry is also its first Curator. If a Data Registry design allows for it, other Curators may bond deposits to join a Data Registry and thereby gain the power to vote on data submitted by Makers.

Allowing for such permissionless governance of data registries is powerful for aligning long-term incentives around creating common and shared data resources. Because a registry’s first Curators are its Creators and early adopters, they are inherently self-motivated to achieve the shared goals of the registry. Creators could be profit-driven and use registries to create data markets, or they could be researchers who find it rewarding to build open and free datasets for their communities. In either case, they have little reason to defraud their own projects.

If the market perceives that a registry is growing, new Curators may gain motivation to invest financial resources and join the registry in anticipation that its Registry Token will increase in value. The risk of overreliance on any one Curator for quality control then rapidly diminishes. As a Data Registry becomes increasingly popular, its governance effectively decentralizes. While registries with growing market value may become more attractive targets for attackers, they also become much more robust against such attacks. Scaling a Data Registry naturally diversifies its stakeholder base and also scales the economic costs of attacks.

### Agents
Agents are actors that query and transact data on the network. Acquiring access to a Data Registry can require financial payment or be free depending on how a registry’s Creator designed it. When payments are required, a Data Registry implements a data market where Registry Token holders are sellers and Agents are buyers. When registry access is free, a Data Registry is more reminiscent of a data commons project with free open access attributes.

Agents can be both humans or machines. For example, a machine learning engineer may identify a useful dataset for her project and make a query as simple as acquiring that data for hands-on analysis. Just as possible, AI software can be designed to autonomously interact with the network and train on registry data. One possible form of that can look like a deep reinforcement learning agent actively learning a real-world task by exploring a state space modeled and updated using a Data Registry.


### Network Tokens and Data Registry Interoperability
Network Tokens function in three primary capacities: as a medium of exchange, a license to work, and an incentive layer for Stewards to enable registry interoperability.
#### Medium of Exchange
As a medium of exchange, they are the fungible currency that allows single platform access to all data registries no matter how diverse they may be. Agents can use the same Network Tokens to query and transact with any Data Registry on the network. This has long-term importance because we expect strong future interplay between data registries. For example, independently created registries focused on genomics and health records could eventually find strong mutual relevance and perhaps even interoperability provided the right data labels and metadata exist. As another example, a registry with historical (or streaming) traffic data might be combined with a registry of historical (or streaming) weather data to provide powerful insight into how weather impacts traffic patterns. The number of intriguing dataset combinations are endless.

#### Licensing Data Registry Work
Creators and Curators must stake Network Tokens to gain the right to create or curate a Data Registry. Mechanically, they exchange Network Tokens for Registry Tokens following the designed pricing model of a Data Registry. Exchanged Network Tokens are bonded to a deposit account where they remain so long as one chooses to hold onto Registry Tokens instead. At any time, holders may decide to return Registry Tokens to recover Network Tokens. They profit if Registry Token prices increase during the holding period. In that case, holders can recoup the Network Tokens they deposited at more favorable exchange prices and retain a remainder of Registry Tokens that they can continue to hold or sell. Registry Tokens gain value if the associated registry gains popularity such that demand for access and thus demand to acquire Registry Tokens rises. Minimum staking deposits will be required to disincentivize attackers from gaming registry creation. Without the threat of an economic penalty, they might choose to flood the network with insincere Data Registry contracts or unfairly design registries to issue themselves the first Registry Tokens at negligible cost.


#### Network Stewardship and Governance
Network Stewards operate the network in a decentralized fashion and develop protocol technology to extend the capabilities of the network. Operating the network comprises two primary duties.

First, Stewards enforce a minimum level of expected data quality on the network by continuously monitoring data registries and spot checking data as well as testing for liveness, among other things. Over time, having umbrella quality control like this should lend more credibility and therefore marketability to data registries created on-network versus off-network.

Second, Stewards ensure Data Registry interoperability so that fungible Network Tokens can grant access to any registry on the network and so that a single coordinated layer exists for querying across all data registries. Otherwise searching and querying across disparate registries becomes burdensome for Agents, which also hurts the market reach and viability of those registries. Interoperability will be coordinated through the Data Terminal, which can be considered as a master registry of data registries. Stewards will stake Network Tokens to curate this list of approved registries in the same manner that Curators stake Registry Tokens to curate a Data Registry. As further incentive to Stewards, Network Token holders receive a minority share (e.g. 10%) of Registry Tokens created on the network in exchange for the services that they provide.

Beyond just maintaining the network, Stewards are also expected to play a strong role in leading and governing the open source Computable Labs community. This includes setting a technology roadmap, contributing to development, dispute resolution, and community growth among other things.

< Note: _We are in development of protocol mechanics for Stewards and Network Tokens whereby work (i.e. spot checking data, testing liveness, random challenges, inserting fake data, etc) is randomly assigned to Stewards who earn Network Tokens for work performed. More to come._ >

#### Two Tokens and Adversarial Value Creation
Curators and Makers on our network are short term adversarial, but long term aligned. Makers earn Registry Tokens by successfully contributing data to a registry. Curators earn Registry Tokens when they correctly validate or invalidate submissions by Makers. Thus, Curators and Makers seemingly engage in an adversarial game whereby Makers are motivated to submit as much data as possible while Curators want to filtrate that firehose.

However, both parties only truly profit if and when Agents purchase access to registry data. When Agents acquire data, their payments are made in Network Tokens that distribute to Registry Token holders in proportion to their ownership on the registry. Without payments generating income to holders, Registry Tokens themselves can be void of value. Thus, the true objective of both parties is to not only acquire as many Registry Tokens as possible, but also collaborate long-term on ensuring that a registry’s dataset is truly valuable and of high quality. Otherwise Agents will have little interest in spending to purchase access.

This dual-token structure provides a subtle but important incentive mechanic. Falsifying information and collusion are major challenges that pervade protocols incorporating proof-of-stake or TCR design. While not eliminated, that risk is greatly diminished here since fraudulent attacks to acquire Registry Tokens earns little to no return unless Network Tokens flow to Registry Token holders because they have actually created real value for real buyers.


## Data Registry Protocol
[Note: _Validating data in order to add it to a Data Registry follows a proof-of-stake consensus model where voting power is weighted by ownership of Registry Tokens. More details will come soon in the form of a formal publication with the technical design. In the meanwhile, the flow diagram and notes below capture much of our current thinking, which of course is constantly evolving. We'd love you opinions!_]

![Data Registry protocol flow diagram](https://github.com/computablelabs/wiki/blob/master/images/Flow_diagram_20180323.png)

### Data Curation
* [3] day voting period
* Staked consensus with voting power proportionally weighted by token holdings [perhaps as a default setting, but make voting weights designable by registry creators]
* stakeDeposit does not mean a Curator’s token holdings. It’s a unit deposit related to curation voting for a piece of data. The amount is to be determined (in concert with other values e.g. token pricing curves, challengeDeposits, rewards, etc).
* Greater than 2/3 majority vote to curate or formally accept a piece of data onto the registry
* [Note: _Designing rewards for Data Registry curation work is currently under debate._]
* [Note: _A fundamental and unresolved question to me is whether or not Makers should stake their data entries. If so, Makers and Curators can effectively merge as a single class and the voting mechanics greatly simplify. However, this means that data contributors would not only have to work to earn coin, but also pay for it. That may create significant to early adoption._]

### Challenge Escalation
* [5] day period when any token holder can challenge a result by bonding a challengeDeposit > stakeDeposit
* If Challenge == True and challengeDeposit < forkThreshold, then re-enter a voting period similar to the initial Data Curation workflow above.
* Challenges are allowed with escalating challengeDeposit amounts until challengeDeposit > forkThreshold.

### Registry Fork
* If challengeDeposit > forkThreshold, enter forking period.
* All tokens holders on a registry have [30] days to adopt one of the two forked registries.
* Adoption of one registry means token holdings on the other registry get burned (frozen or locked away in practice).
* [Note: _It may appear lucrative to some attackers to run and fork a bunch of data registries. One possible defense mechanism is if your forked registry has minority adoption, economics are automatically reset so you start with a far lower market cap versus the registry that has majority adoption. This is an active issue we are working on._]

### Slashing Conditions
* Minority data curators who do not challenge results.
* Those on the losing side of challenges lose their challengeDeposits (perhaps to challenge winners).
* Forking conditions as described above

### [Rewards]
_More to come_

### Quasi-Finality
#### Market Reputation
* Agents can flag data they find inaccurate, inappropriate or otherwise erroneous. Update metadata associated with that data. “Yelp review” for data registries.

#### Random Challenge
* Spot checking random registry data and issuing staked challenges to test registries
* Purposefully inserting fake data to test registries

#### Liveness
* Systematic and comprehensive checks to see that data listed on data registries is actually accessible, available, queryable, etc.



## Protocol Roadmap
### Phase I
Develop and launch the Data Registry Protocol described above. Incentivize communities to form around crowdsourcing and curating useful and valuable data sets. (Alpha in 2018)

### Phase II
Create a Data Terminal protocol so that the data collected into Data Registries can be securely shipped to users and buyers. This enables active data markets in the near term, but these data markets will include data leakage since raw data is transferred to buyers. Early implementation will focus on encrypted end-to-end data transfer from local clients. Local clients as defined here can mean local computers but also personal storage services like Google Drive, Dropbox, AWS and more. The intention is to also expand storage nodes to decentralized providers like Filecoin and others when those networks are technologically ready. Data Registry interoperability relies on the Data Terminal protocol to create a single query layer and enable a universal data market that cuts across all registries.

### Phase III
Build on the ability to securely ship data from Phase II to realize privacy properties through secure blockchain-coordinated distributed computing. Achieve privacy-preserving computation so that use cases are unlocked for highly sensitive data where data leakage is intolerable.
[Note: _We have some very early, but also very exciting plans in the works for this..._]

![Computable protocol roadmap](https://github.com/computablelabs/wiki/blob/master/images/Roadmap_20180323.png)


[Applications]

[Economics]

