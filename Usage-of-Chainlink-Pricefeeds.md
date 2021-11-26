INFI implement [Chainlink Pricefeeds](https://docs.chain.link/docs/using-chainlink-reference-contracts/) as a single source of truth for decide price of an assets. Chainlink Data Feeds are the quickest way to connect smart contracts to the real-world market prices of assets. They enable smart contracts to retrieve the latest price of an asset in a single call.

INFI using chainlink price feeds to gather historical price on assets, and then INFI smart contract will calculate the Wighted Median Price based on  the list of prices that already gathered. The function called **getMedian** on ClaimHelper contract.

### getMedian function
```
function getMedian(address _priceFeedAddr, uint80 _startRoundId)
        public
        view
        returns (uint256 medianPrice, uint8 decimals)
```

**_priceFeedAddr** is address of [Data Feed ](https://docs.chain.link/docs/ethereum-addresses/) contract of an asset. **_startRoundId** is a round id that coming from Chainlink Price feeds, this roundId will used as a start point of gather historical data .