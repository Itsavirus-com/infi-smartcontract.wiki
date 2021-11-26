## Create Listings
To make a Listing, users need to send 2 tokens (token that will be insured sum or token for premium And INFI token as fee). 

In the traditional way, we need to make 3 transactions. 
1. First, users need to make transactions to approve their stablecoins (token that will be insured sum or token for premium)  to be used by Pool Contract.
2. Second, users need to make transactions to approve their INFI token to be used by Pool Contract.
3. Third, user need to make a transaction to send detail about the listing

<img src="https://live.staticflickr.com/65535/51587188781_ff891221f4_h.jpg" width="400"><br>

It’s really bad from a UX perspective isn't it?

### Simplify the Process
Since INFI TOKEN Contract implements payable token https://eips.ethereum.org/EIPS/eip-1363, it will be seamless to transfer a token and then make a callback to another contract. Implementing this method makes step 2 and 3 (in the traditional way) to be one process.
We also apply the permit function https://eips.ethereum.org/EIPS/eip-2612 to make a better UX for sending tokens.<br>

<img src="https://live.staticflickr.com/65535/51587188856_d79ade7363_k.jpg" width="600"><br>
##### Flow Diagram for Creating a New Listing (DAI & USDC)

<img src="https://live.staticflickr.com/65535/51703520111_6630a911c4_k.jpg" width="600"><br>
##### Flow Diagram for Creating a New Listing (USDT)

<br>

### How to make transactions
1. Frontend need to encode transaction data that consists of **Keccak256 of payType** and **struct of transactions**.
2. Send the transactions to Infi smart contract by hitting **transferAndCall** function and put encode transaction data on previous step as the last parameter of **transferAndCall** function.
3. Infi smart contract then make a call to onTransferReceived function on INFI's Pool smart contract. And then the rest will handle by infi smart contract to store the transactions.

### Keccak256 of payType
```
// Pay Type for Create Request
bytes32 private constant CREATE_COVER_REQUEST = keccak256("CREATE_COVER_REQUEST");

// Pay Type for Create Offer
bytes32 private constant CREATE_COVER_OFFER = keccak256("CREATE_COVER_OFFER");
```

### onTransferReceived function
```
function onTransferReceived(
   address operator,
   address from,
   uint256 value,
   bytes memory data
) public override returns (bytes4)
```
<br><br>


### Transaction Data
To make a listing, users need to sign a transaction within the data. Here the data :

#### Data for Create Offer
```
{
     offer: {
       minCoverMonths: BigNumberish;
       insuredSum: BigNumberish;
       insuredSumCurrency: BigNumberish;
       premiumCostPerMonth: BigNumberish;
       premiumCurrency: BigNumberish;
       expiredAt: BigNumberish;
       coinId: string;
       coverLimit: { coverType: BigNumberish; territoryIds: BigNumberish[] };
       insuredSumRule: BigNumberish;
       funder: string;
     };
     assetPricing: {
       coinId: string;
       coinSymbol: string;
       coinPrice: BigNumberish;
       lastUpdatedAt: BigNumberish;
       sigV: BigNumberish;
       sigR: BytesLike;
       sigS: BytesLike;
     };
     depositPeriod: BigNumberish;
     feePricing: {
       coinId: string;
       coinSymbol: string;
       coinPrice: BigNumberish;
       lastUpdatedAt: BigNumberish;
       sigV: BigNumberish;
       sigR: BytesLike;
       sigS: BytesLike;
     };
     roundId: BigNumberish;
     fundingPermit: BytesLike;
}
```

#### Data for Create Request
```
{
     request: {
       coverQty: BigNumberish;
       coverMonths: BigNumberish;
       insuredSum: BigNumberish;
       insuredSumTarget: BigNumberish;
       insuredSumCurrency: BigNumberish;
       premiumSum: BigNumberish;
       premiumCurrency: BigNumberish;
       expiredAt: BigNumberish;
       coinId: string;
       coverLimit: { coverType: BigNumberish; territoryIds: BigNumberish[] };
       insuredSumRule: BigNumberish;
       holder: string;
     };
     assetPricing: {
       coinId: string;
       coinSymbol: string;
       coinPrice: BigNumberish;
       lastUpdatedAt: BigNumberish;
       sigV: BigNumberish;
       sigR: BytesLike;
       sigS: BytesLike;
     };
     feePricing: {
       coinId: string;
       coinSymbol: string;
       coinPrice: BigNumberish;
       lastUpdatedAt: BigNumberish;
       sigV: BigNumberish;
       sigR: BytesLike;
       sigS: BytesLike;
     };
     roundId: BigNumberish;
     premiumPermit: BytesLike;
}
```

### Encode Data
The data which sign by users need to convert to bytes. It because later that data will be used in callback to calling Pool Contract (read more about EIP-1363). Here the code to encode the data:
#### Encode Offer Data
```
payDataBytes = ethers.utils.hexDataSlice(
     encode.interface.encodeFunctionData('encodeCreateCoverOfferData', [
       payData as CreateCoverOfferData,
     ]),
     4
   );
```
#### Encode Request Data
```
payDataBytes = ethers.utils.hexDataSlice(
     encode.interface.encodeFunctionData('encodeCreateCoverRequestData', [
       payData as CreateCoverRequestData,
     ]),
     4
   );
```

**'encodeCreateCoverRequestData'** and **'encodeCreateCoverOfferData'** are function's interface from a smart contract. We make a smart contract named **Encode** to help us encode the parameter easily.<br><br>

### Permit Data
We apply EIP-2612 to make token (stablecoins) transfer seemlessly. In a nutsell permit allows for approvals to be made via secp256k1 signatures, so the smart contract able to call token contract to make transfer process. Permit only apply on DAI & USDC. To make the permit, we implement [https://eips.ethereum.org/EIPS/eip-712](EIP-712). These are code to encode the permit data: 

#### Permit for DAI
```
export async function signPermitDai(
 owner: SignerWithAddress,
 spender: string,
 nonce: number,
 expiry: number
): Promise<DAIPermit> {
 const daiToken = await getContract<UChildDAI>('DAI');
 const chainId = await owner.getChainId();
 const typedData = {
   types: {
     Permit: [
       {
         name: 'holder',
         type: 'address',
       },
       {
         name: 'spender',
         type: 'address',
       },
       {
         name: 'nonce',
         type: 'uint256',
       },
       {
         name: 'expiry',
         type: 'uint256',
       },
       {
         name: 'allowed',
         type: 'bool',
       },
     ],
   },
   domain: {
     name: '(PoS) Dai Stablecoin',
     version: '1',
     verifyingContract: daiToken.address,
     salt: await ethers.utils.hexZeroPad(ethers.utils.hexValue(chainId), 32),
   },
   message: {
     holder: owner.address,
     spender,
     nonce,
     expiry,
     allowed: true,
   },
 };

```

#### Permit for USDC
```
export async function signPermitUSDC(
 owner: SignerWithAddress,
 spenderAddr: string,
 nonce: number,
 amount: BigNumber,
 deadline: number
): Promise<EIP2612Permit> {
 const usdcToken = await getContract<UChildUSDC>('USDC');
 const chainId = await owner.getChainId();
 const typedData = {
   types: {
     Permit: [
       { name: 'owner', type: 'address' },
       { name: 'spender', type: 'address' },
       { name: 'value', type: 'uint256' },
       { name: 'nonce', type: 'uint256' },
       { name: 'deadline', type: 'uint256' },
     ],
   },
   domain: {
     name: '(PoS) USD Coin',
     version: '1',
     verifyingContract: usdcToken.address,
     salt: await ethers.utils.hexZeroPad(ethers.utils.hexValue(chainId), 32),
   },
   message: {
     owner: owner.address,
     spender: spenderAddr,
     value: amount,
     nonce,
     deadline,
   },
 };
 
 const signatureTypedData = await owner._signTypedData(
   typedData.domain,
   typedData.types,
   typedData.message
 );
 const signatureSplit = ethers.utils.splitSignature(signatureTypedData);
 const { v, r, s } = signatureSplit;
 
 const permitData: EIP2612Permit = {
   owner: owner.address,
   spender: spenderAddr,
   value: amount,
   deadline,
   sigV: v,
   sigR: r,
   sigS: s,
 };
 
 return permitData;
}

```
### Code Flow 
1. `onTransferReceived` function at `Pool` contract will call `ListingGateway` contract and call the function based on the request type

`Pool.sol`
```
if (payType == CREATE_COVER_REQUEST) {
    lg.createCoverRequest(from, value, payData);
} else if (payType == CREATE_COVER_OFFER) {
    lg.createCoverOffer(from, value, payData);
} else {
    revert("ERC1363Receiver: INVALID_PAY_TYPE");
}
```
2. `ListingGateway` will validate the payload based on the request type

For create cover offer

`ListingGateway.sol`
```
// expired at must between now and next 1 year
// add 1 day as buffer, in case transaction pending on mempool
require(
    payload.offer.expiredAt >= block.timestamp &&
        payload.offer.expiredAt <=
        (block.timestamp + (366 days) + 1 days),
    "ERR_LG_3"
);

// verify funder
require(payload.offer.funder == _from, "ERR_LG_1");

uint256 insuredSumCurrencyDecimal = cg.getCurrencyDecimal(
    uint8(payload.offer.insuredSumCurrency)
);

// minimal deposit $1000
require(
    payload.offer.insuredSum >= (1000 * 10**insuredSumCurrencyDecimal),
    "ERR_LG_5"
);
```

For create cover request

`ListingGateway.sol`
```
require(payload.request.holder == _from, "ERR_LG_1");
require(
    payload.request.coverMonths >= 1 &&
        payload.request.coverMonths <= 12,
    "ERR_LG_2"
); // Validate Cover Period

// expired at must between now and next 14 days
// add 1 day as buffer, in case transaction pending on mempool
require(
    payload.request.expiredAt >= block.timestamp &&
        payload.request.expiredAt <=
        (block.timestamp + (14 * 1 days) + 1 days),
    "ERR_LG_3"
);

// Set Listing Fee
uint256 listingFee = pool.getListingFee(
    payload.request.insuredSumCurrency,
    payload.request.insuredSum,
    payload.feePricing.coinPrice,
    payload.roundId
);

// Verify listing fee amount
require(listingFee == _value, "ERR_LG_4");
```

3. Transfer and burn INFI token, will burn half the listing fee, and the rest will distribute to **devWallet**

`ListingGateway.sol`
```
// Transfer 50% of listing fee to dev wallet and burn 50%
pool.transferAndBurnInfi(listingFee);
```  

`Pool.sol`
```
function transferAndBurnInfi(uint256 listingFee) public onlyInternal {
    // Calculation half of listing fee
    uint256 halfListingFee = listingFee / 2;
    if (listingFee % 2 == 1) {
        infiToken.burn(halfListingFee); // burn half of listing fee
        infiToken.transfer(devWallet, (halfListingFee + 1)); // transfer to dev wallet + 1
    } else {
        infiToken.burn(halfListingFee); // burn half of listing fee
        infiToken.transfer(devWallet, halfListingFee); // transfer to dev wallet
    }
}
```
4. validate the signature and accept the asset

`Pool.sol`
```
// Verify Coin Info Signature
pool.verifyMessage(payload.assetPricing, coinSigner); // Validate signature Asset Price
pool.verifyMessage(payload.feePricing, coinSigner); // Validate signature Fee Price
```
```
/**
 * @dev Used for transfer token from External Account to this smart contract
 * Called on Create Request, Create Offer, Take Request & Take Offer
 * Only accept DAI, USDT & USDC
 */
function acceptAsset(
    address _from,
    CurrencyType _currentyType,
    uint256 _amount,
    bytes memory _premiumPermit
) public onlyInternal {
    if (_currentyType == CurrencyType.DAI) {
        // Approve
        DAIPermit memory permitData = abi.decode(
            _premiumPermit,
            (DAIPermit)
        );
        IDaiPermit(daiTokenAddr).permit(
            permitData.holder,
            permitData.spender,
            permitData.nonce,
            permitData.expiry,
            permitData.allowed,
            permitData.sigV,
            permitData.sigR,
            permitData.sigS
        );
        // Transfer from member to smart contract
        IDaiPermit(daiTokenAddr).transferFrom(
            _from,
            address(this),
            _amount
        );
    } else if (_currentyType == CurrencyType.USDT) {
        ERC20(usdtTokenAddr).safeTransferFrom(
            _from,
            address(this),
            _amount
        );
    } else if (_currentyType == CurrencyType.USDC) {
        // Approve
        EIP2612Permit memory permitData = abi.decode(
            _premiumPermit,
            (EIP2612Permit)
        );
        IERC20Permit(usdcTokenAddr).permit(
            permitData.owner,
            permitData.spender,
            permitData.value,
            permitData.deadline,
            permitData.sigV,
            permitData.sigR,
            permitData.sigS
        );
        // Transfer from member to smart contract
        IERC20(usdcTokenAddr).transferFrom(_from, address(this), _amount);
    }
}
```
4. Store the listing data to `ListingData` contract

For cover request
`ListingData.sol`
```
/**
  * @dev Save listing data of cover request
  */
function storedRequest(
    CoverRequest memory _inputRequest,
    CoinPricingInfo memory _assetPricing,
    CoinPricingInfo memory _feePricing,
    address _member
) public onlyInternal {
    requests.push(_inputRequest);
    uint256 requestId = requests.length - 1;
    buyerToRequests[_member].push(requestId);
    coinIdToRequests[_inputRequest.coinId].push(requestId);
    requestIdToInsuredSumTaken[requestId] = 0; // set insured sum taken to 0 as iniitial value
    emit CreateRequest(
        requestId,
        _member,
        _inputRequest,
        _assetPricing,
        _feePricing
    );
}
```

For cover offer
`ListingData.sol`
```
/**
  * @dev Save cover offer listing data
  */
function storedOffer(
    CoverOffer memory _inputOffer,
    CoinPricingInfo memory _feePricing,
    CoinPricingInfo memory _assetPricing,
    uint8 _depositPeriod,
    address _member
) public onlyInternal {
    offers.push(_inputOffer);
    uint256 offerId = offers.length - 1;
    funderToOffers[_member].push(offerId);
    coinIdToOffers[_inputOffer.coinId].push(offerId);
    offerIdToInsuredSumTaken[offerId] = 0; // set insured sum remaining to 0 as initial
    emit CreateOffer(
        offerId,
        _member,
        _inputOffer,
        _feePricing,
        _assetPricing,
        _depositPeriod
    );
}
```

## Take Listings
To take the listing, user need to hit **buyCover function (for Take Offer)** or **provideCover function (for Take Request)** on **CoverGateway** contract.

### buyCover function to Take Offer
```
function buyCover(BuyCover calldata _buyCover)
        external
        minimumBalance(msg.sender, 0)
```

### provideCover function to Take Request
```
function provideCover(ProvideCover calldata _provideCover)
        external
        minimumBalance(msg.sender, 0)
```

[**BuyCover**](https://github.com/Itsavirus-com/infi/wiki/Structs#take-offer) and [**Provide Cover**](https://github.com/Itsavirus-com/infi/wiki/Structs#take-request) are structs for put the information about your take listing activity. minimumBalance modifier is a modifier to ensure user have sufficient infi token amount.
<br><br>


## Claim Cover
After users do a Create Requests and Take Offer, users will a cover over it. And userd can make a claim over their cover. To make the claim, user need to trigger submitClaim function on ClaimGateway contract (for Cover that coming from Take Offer) and trigger collectiveSubmitClaim function on CollectiveClaimGateway contract.

### submitClaim function
```
function submitClaim(uint256 _coverId, uint80 _roundId) external
```

### collectiveSubmitClaim function 
```
function collectiveSubmitClaim(uint256 _requestId, uint80 _roundId)
        external
```

**_roundId** parameter is a number that indicates as an event of price of the coins as certain time. _roundId value is a value that coming from [Chainlink Pricefeeds](https://docs.chain.link/docs/historical-price-data/).