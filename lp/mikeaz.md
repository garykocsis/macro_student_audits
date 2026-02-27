https://github.com/0xMacro/student.mikeaz/tree/c25bce7950ff3406ba51c154226d1ba4a4d6cc5b/lp

Audited By: Gary

# General Comments

You did nice job of following Uniswap code, up to the point of determining the initial liquidity and the reserves.  Awarding the first liquidity provider of only 1
LP token no matter how large or small the initial deposit  I believe would disincentivize subsequent deposits. Uniswap method uses the SQRT of the ETH and SPC. 
Why did you decide to award the first liquid provider less?   

In addition, you made an interesting design decision with respect to adding the receive() function instead of making mint() or swap() payable. It's good that you didn't do both - that would have been a technical mistake. Your approach definitely works as designed, but it communicates a design that might mislead some users to try and just send ETH directly to the Pool, expecting a swap to happen. They'll just lose their ETH, to the delight of arbitrageurs. For this reason, it might be more beneficial to drop the receive() function and make swap() and mint() payable. This communicates more clearly how payments are to be accepted. Although, this presents a similar problem because directly calling the Pool's swap() or mint() without the Router can have it's own unexpected effects. This is a great reason to both select a clear, communicative design; as well as add comments to further enlighten users on the proper use of the API.

Otherwise, code quality is excellent. The code and project shows the amount of knowledge you gained over the course of a few weeks. 


# Design Exercise

Well thought out answer to the design exercise.  I liked how you referenced the SushiSwap's MasterChef staking rewards contract.  As I was reading your explanation regarding giving more SPC tokens in the staking contract, I was thinking about how it would affect the price of SPC.  Then, you did mention that it could have a downward pressure on the price. 

# Issues

## **[H-1]** Adding liquidity after initial deposit can award liquidity provider no lp tokens 

Since you are only awarding the first liquidity provider only 1 LP token on the initial deposit no matter how small or large the deposit is, the second and subsequent deposit can lead to no additional tokens awarded to the new liquidity provider. 
Scenario:

First deposit:   ETH = 10,  SPC = 50    gives  LP = 1
Second deposit:  ETH = 2,   SPC = 10    gives  LP = 0

Calculations: in `mint` you calculate lpTokensToMint to be: the minimum of:
```
lpTokensToMint = ethAdded * _totalSupply / ethTotal        2 * 1 / 10  =  0  (rounds down) 
uint256 amountToMintSPC = spcAdded * _totalSupply / spcTotal;   10 * 1 / 50 = 0 (rounds down)
```
Thus you can see subsequent deposits would mint 0 LP tokens and no liquidity provider would use your pool. 


## **[M-1]** Router’s add liquidity function leaves excess ETH in the Router

When a user calls your add liquidity function, they have to send the desired amount of ETH `msg.value` in the transaction. When your router determines the right amounts of ETH/SPC to send into the pool, the amount sent to the pool may be less than `msg.value`. This occurs when the ratio of ETH:SPC has gone down in between when you broadcasted your transaction, and the transaction was mined in a block. Since you don’t refund the difference, the ETH will end up locked in your router.

See how Uniswap does the refund [here](https://github.com/Uniswap/v2-periphery/blob/master/contracts/UniswapV2Router02.sol#L99)

Consider sending any excess ETH back to the caller.

## **[Technical Mistake-1]** addLiquidity does not take SPC's feeOnTransfer functionality into account

In `addLiquidity` you call `lpContract.idealQuote` to determine the amounts of ETH and SPC you should transfer into the pool based on the reserve amounts and the SPC and ETH desired. `lpContract.idealQuote` effectively calculates the SPC and ETH to transfer to the pool by (amountSpcIn * ethTotal / spcTotal and 
spcTotal * msg.value / ethTotal). However, this does not take into account the SPC tax. So, in `mint` where you determine the LP tokens to mint based on the minimum of the amounts passed in, it will use the reduced SPC amount to calculate the liquidity, effectively donating ETH to the pool, at the cost of the LP.

Consider checking if the 2% fee is toggled on, and subtracting that from the SPC amount to be received by the pool when calculating the optimal amount of SPC and ETH to send.

## **[Technical Mistake-2]** Router’s swap function does not account for feeOnTransfer tokens such as SPC
When SPC transfer tax is on, the value returned by `getAmountOut()` will not include the 2% transfer tax. As a result, the SPC received by the Pool (for SPC-to-ETH swap) or received by the user (for ETH-to-SPC swap) will be less than expected. This creates the possibility that the minimum ETH or SPC received could be lower than the supplied miniumum threshold.

## **[Q-1]**  Events are not implemented

Though they are not an explicit requirement in the spec, it is a good practice to include events in your contracts. Without them, it can be challenging for off-chain tooling to monitor status changes of the projects. In addition, they're helpful for front-end applications interacting with your contracts if you eventually implement them.

## **[Q-2]**  Make unchanged variable immutable

`tokenAddress`  and `lpTokenAddress` are set in the constructor and does not change.  Both can be set as immutable. This will save gas as the compiler will not reserve storage for them and instead inline the values where they are used.

## **[Q-3 ]** Add more specific types to SpaceCoinLP and SpaceRouter

You defined the following variables for the SPC token contract and LP contract with type address:

SpaceCoinLP contract
```
address public tokenAddress;
```

SpaceRouter contract
```
    address public tokenAddress;
    address payable public lpTokenAddress;
```

This forces you to declare a local variable each time you need to access the contracts

From `addLiquidity` on line 179 you have
```
     SpaceCoinLP lpContract = SpaceCoinLP(lpTokenAddress);
```
From `mint` on line 38 you have
```
      SpaceCoin spaceCoin = SpaceCoin(tokenAddress);   
```

Consider using more specific types which will avoid creating the local variable each time

SpaceCoinLP contract
```
SpaceCoinLP public immutable lpContract
```

SpaceRouter contract
 ```
    SpaceCoin public immutable spaceCoin
    SpaceCoinLP public immutable lpContract
```

Then just set these variables the address being sent in on the constructor. 


# Nitpicks

- In `mint` you indicate that you are minting and returning 1 ETH on first deposit. This is misleading because actually you are returning the # of LP tokens (liquidity) 
  Consider updating lpTokensToMint to 1 lp token and changing lines 57 and 58 to
  ```  
  mint(_recipient, lpTokensToMint );
            return lpTokensToMint ;
  ```


# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | 5 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 2 |

Total: 7

 Good effort!
