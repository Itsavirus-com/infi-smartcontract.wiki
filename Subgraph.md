# API Overview
This section explains the INFI Subgraph and how to interact with it. The INFI subgraph indexes data from the INFI contracts over time. It organizes data about Offers, Requests, Covers, Claims and more. The subgraph updates any time a transaction is made on INFI. The subgraph runs on The Graph protocol's hosted service and can be openly queried.
<br><br>


# Resources
### Mumbai Testnet
[Subgraph Sandbox](https://thegraph.com/legacy-explorer/subgraph/developerinfi/infi) - sandbox for querying data and endpoints for developers.

[INFI Subgraph](https://github.com/Itsavirus-com/infi/tree/backend-solidity/packages/subgraph) - source code for deployed subgraph.
<br><br>


# Usage
The subgraph provides a snapshot of the current state of INFI and also tracks historical data. It is currently used to power [app.insured.finance](https://app.insured.finance/) . It is not intended to be used as a data source for structuring transactions (contracts should be referenced directly for the most reliable live data).
<br><br>

# Making Queries
To learn more about querying a subgraph refer to [The Graph's documentation](https://thegraph.com/docs/about/introduction).