https://github.com/0xMacro/student.LieAlbertTriAdrian/tree/93c5572938d6a73a670a353afaf7dd653db0f953/dao

Audited By: Diana and Gary 

# General Comments

Great work! Just be careful on the re-entrancy issue.  The executing of losing proposal might have been an oversight by you.
I like that you are showing improvement with each project.  Keep up the improvements into the next projects. 

# Design Exercise

Good explanation of how to set up non-transitive vote delegation.  Storing the info in a struct will keep track of the delegation. 
For the second question on transitive voting, you could have discussed more issues. 

On a more technical level, it's absolutely problematic because undelegation logic can get really tricky: Imagine A delegates to B, and then B delegates to C, then C delegates to A again. What if A wants to undo their delegation to C? We'd need a loop to keep track of all the delegation history, which at the time of undoing could become really expensive if there has been many delegations.

# Issues

**[H-1]** Losing proposals can be executed draining funds from the DAO

The function `execute` does not check if the proposal had more up votes than down votes.  It just checks that the quorum was met.
This will allow rejected proposals to be executed and thus unwanted NFTs will be purchased. 

Consider adding a check to ensure the up votes are greater than the down votes before executing the purchase. 

**[H-2]**  buyNFTFromMarketplace is vulnerable to a re-entrancy attack

In CollecterDao.sol at lines 263 and 266 the buyNFTFromMarketplace function calls the marketplace contract. A malicious contract could 
call back into the buyNFTFromMarketplace function requesting the purchase of other NFTs at any price, potentially draining the 
CollectorDao contract of all funds.

Consider adding a re-entrancy guard to buyNFTFromMarketplace

**[L-2]** Members may pay more than 1 ETH when joining the DAO

In your `buyMembership` function you have a greater-than-or-equal-to check for msg.value.  This means a user could accidentally supply 
something like 10 ETH when joining the DAO, and they would still buy 1 membership token.  In order to prevent this from happening 
entirely, that check should be a strict equality (==0).

**[Q-1]**  castVoteBySigBatch is brittle

If any one vote/signature passed to `castVotesBySigInBatch` is invalid, the entire transaction will fail. But more importantly
you won't know which one 

**[Q-2]** Unnecessary action limit

`propose` does not need to limit the number of actions it accepts.  If the caller can't pay for the gas, the transaction will revert
naturally. 

**[Q-3]** Leaving hardhat/console.sol in production project

Your contract imports hardhat/console.sol, which is a development package.

Consider removing hardhat/console.sol from your production code.

**[Q-4]**  Immutable / single nftMarketPlace variable

There are more than one marketplace that NFTs can be bought and sold, and your contract is limited to one. You are passing it in the constructor. Consider adding this as an argument passed in by the proposer, rather than the constructor.

**[Q-5]** No check for the proposal calldata length matches in `propose` and `execute`

If a proposal's calldata arrays (targets, values, calldatas) are not the same length, `propose` and `execute` will throw an 
EXECUTION_FAILED error.

Consider adding code to check the lengths

# Nitpicks


# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | 7 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | - |

Total: 7

Good effort!
