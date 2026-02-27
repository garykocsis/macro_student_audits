https://github.com/0xMacro/student.mechanical-turk/tree/c67e13906dc55eedcd8cdf03365bdbb17492e342/crowdfund

Audited By: Gary

# General Comments

Nice first project. Your code had one vulnerability. Please always check the return value on all 'calls'.  
Good use of the factory pattern. I liked the fact that you emitted events in your functions. (except you missed `claimBadge`).  You guarded against re-entrancy by using the Checks Effects Interactions pattern. You did also have 3 technical issues that you can read below. 

Excellent text coverage.  

Keep up the good work into the next project! 

# Design Exercise

Well thought out answer to the design exercise. But maybe to keep down the complexity of a dynamic number of tiers, it 
could be limited to maybe just three like - Gold, Silver, and Bronze.  But your approach is otherwise reasonable. 

# Issues

**[M-1]**  Unchecked low-level calls

The return value is not being checked in the withdraw and refund function after the call to send ETH. 
If the call fails, the Ether will be locked in the contract forever. 

**[Technical-issue-1]** Not minting NFT badges when earned 

The NFT should be awarded and minted to the contributor at the time of their contribution. Whenever the total contribution plus the new contribution exceeds the total contribution by 1 ETH, then the NFT should be minted and awarded. 

You are requiring the contributor to keep track and then call the function `claimBadge` to get their badges.  It forces the 
contributor to execute two transactions to get the award. First to make the contribution, and then the second to claim the 
award.  If someone contributes 1 ETH, you are requiring he/she to execute another transaction to claim the badge instead
of minting it with the contribution transaction.  This would be poor customer experience. 

Consider adding the awarding of the NFT inside the `contribute` function

**[Technical-issue-2]** Requiring contributor to claim their badges multiple times

If the contributor has earned more than 1 badge, you are requiring the contributor to call `claimBadge` multiple times for 
each 1 badge earned.  

Consider adding while loop to mint the badges until to total amount of badges are minted.  

**[Technical-issue-3]**  Reaching the Goal amount not determined entirely on the total contributions.

In `contribute` you are checking if the balance of the ETH in the contract equals or exceeds the goal amount.  It should be
based on the total contributions not on the balance of the ETH.  ETH could be transferred to the contract by another 
contract calling the self-destruct function on itself.  This would bypass the `receive` function in Project.sol and 
forcefully send the ETH to Project.Sol 

Consider adding a new variable that would contain the total of contributions for the contract. 

**[Q-1]**  Event attributes not indexed

The following taken from: https://docs.soliditylang.org/en/develop/contracts.html#events

You can add the attribute 'indexed' to up to three parameters which adds them to a special data structure known as “topics” 
instead of the data part of the log. A topic can only hold a single word (32 bytes) so if you use a reference type for an indexed argument, the Keccak-256 hash of the value is stored as a topic instead.

Topics allow you to search for events, for example when filtering a sequence of blocks for certain events. You can also filter events by the address of the contract that emitted the event.

**[Q-2]** Needless setting of storage variables initial values

This is not needed (and wastes gas) because every variable type has a 
default value it gets set to upon declaration. 

For example:
```
address a;  // will be initialized to the 0 address (address(0))
uint256 b;  // will be initialized to 0
bool c;     // will be initialized to false
```
Consider not setting initial values for storage variables that would
otherwise be equal to their default values.

**[Q-3]** Needless receive function in Project.sol

Your receive function compiles to more or less the same bytecode as if you hadn't added receive at all. This is because the 
Solidity compiler, if no fallback or receive function is implemented on a contract, will revert a transaction call which 
tries to send ETH directly to the contract, or call a function that doesn't exist.

Consider removing this in order to not confuse readers with a needless function.

**[Q-4]** Private storage variables: 

Private variables are useful for when you don't want inherited contracts 
to alter those storage variables. For example, contract B imports contract A 
and contract A has a private variable V. From contract B, you cant change 
variable V. Since we aren't designing these contracts for inheritance, 
use of `private` is not required.

In other cases, you might be sure that a storage variable never needs
to be accessed outside of your contract functions (ex: in DAPP front ends,
other contracts that interact with yours), and in that case making a storage
variable `private` can reduce initial contract deploy gas because a 
default getter function will not be generated.

In addition, "private" doesn't actually mean those variables are un-readable; 
unless you encrypt storage variables then they are readable by anyone who has 
the technical skills to read contract's storage slots (e.g. using the JSON 
RPC function getStorageAt). In general, you want storage variables to be 
open so that other humans and other contracts can read important information 
about your contract. Only the clearly low-level, non-pertinent variables 
should be private.

Consider changing your storage variables that you have 'private' visibility to 'public'.


# Nitpicks


# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | 2 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 3 |

Total: 5

Good job!