https://github.com/0xMacro/student.jonwalch/tree/08d1a03848f36e2a68fef8b17f0e1d9b4d372c9e/lp

Audited By: Gary

# General Comments

You did nice job of following Uniswap code, but still you were able to make the code your own! 

Make sure you follow the checks effects interactions pattern to guard against reentrancy even though you used a reentrancy guard. In burn and swap, you updated the reserves after making external call to send ETH back.  You should move the update of any state variables prior to making an external call.  

You made an interesting design decision with respect to adding the receive() function instead of making mint() or swap() payable. It's good that you didn't do both - that would have been a technical mistake. Your approach definitely works as designed, but it communicates a design that might mislead some users to try and just send ETH directly to the Pool, expecting a swap to happen. They'll just lose their ETH, to the delight of arbitrageurs. For this reason, it might be more beneficial to drop the receive() function and make swap() and mint() payable. This communicates more clearly how payments are to be accepted. Although, this presents a similar problem because directly calling the Pool's swap() or mint() without the Router can have it's own unexpected effects. This is a great reason to both select a clear, communicative design; as well as add comments to further enlighten users on the proper use of the API.

Quality of the code was excellent.  However, comments are still lacking.  Comments would really make your code standout! But great job overall. You are on your way to becoming a great web 3 software engineer!

# Design Exercise

I am not sure I understand your answer. What token would you emit, and what set schedule?  Would the LP need to withdraw from the LP to determine what they would be owed in this token?  So what is the incentive for the LP to continue to deposit into the pool? 

# Issues

## **[Extra feature-1]** Reentrancy guard not necessary for mint

You include a nonReentrant modifier in your mint function. I admire your caution and curiosity about guarding against reentrancy!

However, this function does not call out to any external contracts, so reentrancy is not possible.

Consider removing it to save on gas costs

## **[Technical Mistake]** addLiquidity does not take SPC's feeOnTransfer functionality into account

In `addLiquidity` (Router.sol) you call `quote` to determine the amounts of ETH and SPC you should transfer into the pool based on the reserve amounts and the SPC and ETH desired. `quote` effectively calculates the SPC and ETH to transfer to the pool by (amountDesiredSpc * ethReserve / spcReserve and spcReserve * msg.value / ethReserve). However, this does not take into account the SPC tax. So, in `Pool.mint` where the LP tokens to mint is based on the minimum of the amounts passed in, it will use the reduced SPC amount to calculate the liquidity, effectively donating ETH to the pool, at the cost of the LP.

Consider checking if the 2% fee is toggled on, and subtracting that from the SPC amount to be received by the pool when calculating the optimal amount of SPC and ETH to send.

## **[Q-1]** Switching from 0 to 1 on reentrancy guard 

Your reentrancy guard is implemented using the `entered ` storage variable, which switches between 1 and 0. It would be more efficient to switch between 1 and 2, because SSTORE'ing a variable from 0 to 1 is much more costly than a non-zero value to a non-zero value. See OZ's ReentrancyGuard https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/security/ReentrancyGuard.sol#L29

## **[Q-2]** Use NatSpec format for comments

Solidity contracts can use a special form of comments to provide rich documentation for functions, return variables and more. This special form is named the Ethereum Natural Language Specification Format (NatSpec).

It is recommended that Solidity contracts are fully annotated using NatSpec for all public interfaces (everything in the ABI).

Using NatSpec will make your contracts more familiar for others to audit, as well as making your contracts look more standard.

For more info on NatSpec, check out this guide.

Consider annotating your contract code via the NatSpec comment standard.

# Nitpicks

- One of the requirements of the project was to test the end-to-end process of raising funds via the ICO, withdrawing them to the treasury, and then depositing an even worth of ETH and SPC into your liquidity contract.

You added this test in Router.t.sol, but you ended up using constants with initial values in passing to the `addLiquidity` function instead of passing the eth value from the treasury balance, and the SPC from the ICO token contract. 

```
uint256 public constant ICO_SPC_AMOUNT = 150_000;
uint256 public constant ICO_ETH_AMOUNT = 30_000 ether

        hoax(treasury, treasury.balance);
        vm.expectEmit(true,true,true,true);
        emit Mint(address(router), treasury, ICO_SPC_AMOUNT * decimals, ICO_ETH_AMOUNT);
        router.addLiquidity{value: ICO_ETH_AMOUNT}(
            ICO_SPC_AMOUNT * decimals,
            ICO_SPC_AMOUNT * decimals,
            ICO_ETH_AMOUNT,
            treasury,
            DEADLINE);
```
  


# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | 1 |
| Vulnerability              | - |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 1 |

Total: 2

 Great job!