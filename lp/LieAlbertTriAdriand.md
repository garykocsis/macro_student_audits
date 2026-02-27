https://github.com/0xMacro/student.LieAlbertTriAdrian/tree/867effa391714f5fac58e67e9c56c491517376fa/lp

Audited By: Gary

# General Comments

Code was written well, but it suffers from the reentrancy vulnerability.  I feel most of the issues below were
mentioned to you in earlier audits.  If you are able to understand and correct these issues, your contracts would 
be top notch.  Please try to understand the auditors findings and implement the changes into your next projects.
Best of luck!  

# Design Exercise

How would adding a function to set the Tokenreward address incentivize liquidity providers to deposit more to the
pool? You need to spend a little more time thinking about these design questions. 

# Issues

**[H-1]** Reentrancy attack in `swap`

Your pool's swap function is vulnerable to a reentrancy attack. Swap makes an external call that allows for 
reentrancy, and the attacker can take advantage of that to get a more favorable trade than expected.

Consider adding a reentrancy guard or use the checks-effects-interactions pattern (ie move the `_update` function
 before the call out of the contract. 

**[H-2]** Reentrancy attack in `deposit`

Your pool's deposit function is vulnerable to a reentrancy attack. `deposit` makes an external call that allows 
for reentrancy, and the attacker can take advantage of that to get a more favorable trade than expected.

Consider adding a reentrancy guard or use the checks-effects-interactions pattern (ie move the `_update` function 
before the call out of the contract. 

**[H-3]** Reentrancy attack in `withdraw`

Your pool's withdraw function is vulnerable to a reentrancy attack. `withdraw` makes an external call that allows 
for reentrancy, and the attacker can take advantage of that to get a more favorable trade than expected.

Consider adding a reentrancy guard or use the checks-effects-interactions pattern (ie move the `_update` function 
before the call out of the contract. 

**[Technical-Mistake-1]** Proper ratio of ETH and SPC amounts is not checked in Router (+2)

In `SpaceRouter.addLiquidity`, there is no check to see that the `spcAmount` and `msg.value` arguments are in 
the correct ratio according to the current `reserveSPC` and `reserveETH` values when adding additional
 liquidity to the pool.  So assume that the current reserve amounts are

spcReserve = 100

ethReserve = 10

and the current LP token total supply is:

500

Then a call is made to addLiquidity with the args:

spcAmount = 20

msg.value= 1

then in `SpaceCoinLP` the `_min` check will ensure that liquidity shares are return based on the lower of 
the two calculated share amounts, and 10 SPC are effectively donated to the pool.

Even if you always ensure that the offchain client passes in the correct ratio, for instance in this example 1 
ETH and 10 SPC, it's possible the ratio of reserves will change due to swap transactions getting mined before the 
`addLiquidity` call, and those swap transactions may change the ratio such that the `addLiquidity` caller ends up
 donating a portion of their liquidity to the pool.

To prevent this, there needs to be a check in `addLiquidity` to make sure the amounts are in the proper ratio
 (within some bound determined by a slippage parameter like `amountSPCMin` and `amountETHMin`). See Uniswap V2's 
 [`quote`](https://github.com/Uniswap/v2-periphery/blob/master/contracts/libraries/UniswapV2Library.sol#L36) 
 function for how that ratio gets calculated and used.

**[Unfinished-feature-1]** Unable to remove partial liquidity for a liquidity provider. (+1) 

The `removeLiquidity` function in `SpaceRouter` and `withdraw` function in `SpaceCoinLP` removes the total 
liquidity for a liquidity provider.  It should be able to return partial liquidity similar to Uniswap. 

**[Q-1]** Storage variables have no explicit visibility

The state variables in SpaceRouter do not have explicit visibility.
Please consider adding public to the variables: `spacecoin`, and `spaceCoinLP`

[Q-2] Use immutable variables

There are a number of variables set in the constructor that don't change. These can be made immutable. 
See https://docs.soliditylang.org/en/v0.8.12/contracts.html#constant-and-immutable-state-variables

FYI

Unchanged variables should be marked constant or immutable

Contracts that includes storage variables that are not updated by any functions and do not change can save gas
 and improve readability by marking these variables as either constant or immutable.

What's the difference? In both cases, the variables cannot be modified after the contract has been constructed. 
For constant variables, the value has to be fixed at compile-time, while for immutable, it can still be assigned 
at construction time.

Compared to regular state variables, the gas costs of constant and immutable variables are much lower. For a 
constant variable, the expression assigned to it is copied to all the places where it is accessed and also 
re-evaluated each time. This allows for local optimizations. Immutable variables are evaluated once at 
construction time and their value is copied to all the places in the code where they are accessed. For these 
values, 32 bytes are reserved, even if they would fit in fewer bytes. Due to this, constant values can sometimes 
be cheaper than immutable values.

Consider marking unchanged storage variables from the constructor to immutable.

**[Q-3]** No events in Router or Pool contract

Without any events, your frontend engineers are going to be very frustrated working on your contracts. Events are 
what allow the state of your contract to be communicated offchain, and efficiently indexed by services like 
[The Graph](https://thegraph.com/en/). Next time please add events that capture all relevant data of the state 
transitions of your contract

**[Q-4]** Minimal documentation

Your contracts lack documentation. If you want to make your contracts more secure by making it easier for 
auditors to understand the intended purpose of your contracts, one of the easiest ways is to document them better.

If you're looking for a standardized way to do this check out [Natspec](https://docs.soliditylang.org/en/v0.8.9/natspec-format.html). You use @notice, @dev, @param, and @return to document all your contracts/functions/storage-variables

**[Q-5]** Leaving hardhat/console.sol in production project

Your contract imports hardhat/console.sol, which is a development package.

Consider removing hardhat/console.sol from your production code.

**Nitpick**

On the withdraw function in SpaceCoin, you provide opportunity to send the ETH to a different address than the 
treasury.  Just make sure that this adddress has enough SPC coins to be able to add to the LP pool in a 5-1 ratio.




hhhhhh

# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | 1 |
| Extra features             | - |
| Vulnerability              | 9|
| Unanswered design exercise | 1 |
| Insufficient tests         | - |
| Technical mistake          | 2 |

Total: 13

Good effort!
