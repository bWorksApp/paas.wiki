This proposal is to complete a developing mainnet MVP. We submit this proposal into this category because we believe free, available smart contracts with classified validation logics will back to grow diverse dApps that clearly adopt to identified use cases.

The platform named PAAS based on our developing Cardano mainnet MVP uses for smart contract developers to publish their smart contracts classified by validator logics then dApp developers can select the right ones to build dApps by fetching APIs each time dApp build transactions.

It also provides the utilities:

    Tools to compile Plutus, Marlowe and Aiken smart contract source code into Json objects.
    Audit tools to:
    Verify the source code of compiled smart contract.
    Audit smart contract's validators and features.
    Record meta data to track smart contract transactions which are built through platform.

The smart contracts should be classified by it validation logics:

    Time.
    Addresses.
    Signature.
    Harvest locked UTXOs.
    Logic with params in datum, redeemer.
    Combined validation logics.

Below are sample map smart contract validation logics to identified use case dApps:

    Addresses validation -> pay salaries to a group, dividends to stake holder dApps.
    Signature validation -> shipping, gift dApps.
    Harvest locked UTXOs -> live casino dApp.
    Logic with params in datum, redeemer -> DEX dApp.

So the idea is simple: if someone identified a use case to adopt dApp, they can go the platform select one smart contract that reflects the use case to build and launch its dApps.

The core logics of MVP is already worked for [bWorks](https://www.bworks.app/) project and other [dApp examples](https://paas.bworks.app/web#/examples).