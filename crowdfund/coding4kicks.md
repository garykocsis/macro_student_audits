https://github.com/ShipyardDAO/student.coding4kicks/tree/5012031693446de7fc29303a30c2a588494c54db/crowdfund

Audited By: Gary


# General Comments

Solid effort!  Remember to use the call function to transfer ETH (Here is another article referencing the different 
  https://medium.com/coinmonks/solidity-transfer-vs-send-vs-call-function-64c92cfc878a)   

I believe you are on right track on your approach to designing and coding smart contracts. Keep up the good work. 


# Design Exercise

It would be interesting to see how you rework the minting logic inside `contribute`.  More details on that would have been good to 
share. 

# Issues

**[H-1]** Owner can steal money
(This is a FYI as no points have been added.   The Crowdfundr specs was not completely clear on the cancel function)

In `cancel()`, you are allowing the creator to cancel a project even after the project is fully funded. This opens up the 
vulnerability of creator taking all the money and not being heard from again.   

Consider this scenerio.  The project is fully funded within the first 30 days and the creator withdraws some or even all of the ETH
in the project. The creator could then cancel the project before 30 days is up.  As a result, the contributors will not be able to 
get all their ETH back because some or all of the ETH has been emptied out of the project. 
 
If you did allow the project to be canceled within the first 30 days and the project is fully funded, you would need to ensure that
the creator has not withdrawn any ETH.  

**[M-1]** Contributors can exploit NFT awards to get more than deserved

A contributor should be awarded an NFT for each 1 ETH contributed to a project.

When you calculate the number of NFTs to award, you're basing it on a
contributor's total contributions to date and the number of NFTs they 
currently own. (line 51: balanceOf(msg.sender)

Edge cases where this can be manipulated: 
1. A contributor buys NFTs from someone else
2. A contributor sells previously awarded NFTs or transfers them away 

This exposes an exploit whereby a contributor can continually 
transfer NFTs to an associate or to another account they own, while getting 
replacement NFTs in exchange for minimal subsequent contributions.

Consider checking deserved NFTs against past NFTs awarded instead of NFTs
currently owned.

**[L-1]** Using `transfer()` to send ETH  instead of `call()`

Your contract uses the `transfer()` function to send ETH. Although this will work it is no longer the recommended approach.
 `transfer()` limits the gas sent with the transfer call and has the potential to fail due to rising gas costs. `call()` is currently
 the best practice way to send ETH.

For a full breakdown of why, check out [this resource](https://consensys.net/diligence/blog/2019/09/stop-using-soliditys-transfer-now/)
 
For example: instead of using

```
payable(someAddress).transfer(amount);
```

The alternative, admittedly somewhat clumsy looking, recommendation is:

```
(bool success,) = payable(someAddress).call{value:amount}("");
require(success, "transfer failed"
```

Consider replacing your `transfer()` functions with `call()` to send ETH.

**[Technical-Mistake-1]** Reaching the goal is not based on the amount contributed by contributors.  (1 point) 

The project goal should be based on amount that individual contributors contribute to the project.  You are using the balance of the
contract `address(this).balance`.  This amount can contain ETH that was sent to it by a selfdestruct. This amount should not be 
considered when determing if a project has reached its goal.   

**[Q-1]** Needless setting of storage variables' initial values

This is not needed (and wastes gas) because every variable type has a 
default value it gets set to upon declaration. 

For example:
```
address a;  // will be initialized to the 0 address (address(0))
uint256b;  // will be initialized to 0
bool c;     // will be initialized to false
```
Consider not setting initial values for storage variables that would
otherwise be equal to their default values.


**[Q-2]** Use immutable variables

There are a number of variables (owner and goal)  set in the constructor that don't change. These can be made immutable. See https://docs.soliditylang.org/en/v0.8.12/contracts.html#constant-and-immutable-state-variables

FYI 

Unchanged variables should be marked constant or immutable

Contracts that includes storage variables that are not updated by any functions
and do not change can save gas and improve readability
by marking these variables as either `constant` or `immutable`.

What's the difference? In both cases, the variables cannot be modified after 
the contract has been constructed. For `constant` variables, the value has to 
be fixed at compile-time, while for `immutable`, it can still be assigned at 
construction time.

Compared to regular state variables, the gas costs of `constant`and `immutable` 
variables are much lower. For a `constant` variable, the expression assigned to 
it is copied to all the places where it is accessed and also re-evaluated 
each time. This allows for local optimizations. `Immutable` variables are 
evaluated once at construction time and their value is copied to all the 
places in the code where they are accessed. For these values, 32 bytes are 
reserved, even if they would fit in fewer bytes. Due to this, `constant` values 
can sometimes be cheaper than `immutable` values.

Consider marking unchanged storage variables as either `constant` or `immutable`.

**[Q-3]** Modifiers should be used if reference in more than one function

Modifiers are useful because they reduce code redundancy. You should use modifiers if you are checking for the same condition in
multiple functions

Consider adding a modifier for checking for `goalReached` and `msg.sender == owner` and for checking if
 blocktimestamp has reached 30 days since the creation of the project. 

**[Q-4]** Project state not queryable

You do a great job designing your contracts for gas efficiency and compactness/readability. You manage project "state" (active/failed)
via require checks in each function instead of a storage variable, which cuts down on gas costs and contract size.

That said, this approach makes it difficult for a front end or outside user to query the status of a contract: "is this Project
 active? Can I contribute to it?".

Consider using an enum data type to represent your contract status (active/failed/cancelled). You could pair the enum with a public 
view function that returns the correct enum based on the logic checks that you include in each of your functions. This way you can use 
the same base logic in each function to determine contract state, as well as query contract state externally. Other approaches also 
work, this is just a suggestion!


# Nitpicks

- goal should be stored in as ETH  1**18 .  You would therefore not have to multiply goal by 1 ETH on line 44 in 
  `Project.sol`  

     In your test, consider sending goal in ETH not Wei in your test cases when creating project.

    values are represented like: 
    assert(1 wei == 1);
    assert(1 gwei == 1e9);
    assert(1 ether == 1e18);

# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | 3 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 1 |

Total: 4

Good job! 
