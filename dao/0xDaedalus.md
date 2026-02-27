
https://github.com/0xMacro/student.0xDaedalus/tree/8bb3079afa6f6a3dba67869d336bda2265c6e60a/dao

Audited By: Gary

# General Comments

I appreciate the details in the README.  You documented the voting system well and explained the different tradeoffs associated with your design.  

Code is written and documented well.  There were two issues that need to be addressed.  The quorum calculation is incorrect and you missed a major feature of the project.  See below

I think the function `finalizeVote` is unnecessary.  You should be able to replace it with a status 'view' function that 
would return the status of the proposal without updating any storage variables.  You could use this function in the 
`execute` function to determine if the status returned is passed or executed before continuing. Thus, it would save in gas 
cost of updating the storage values of the status fields. It could also be called externally to determine the status of the 
proposal before anyone would try to execute the proposal.   

Good test coverage. Overall nice job with this project

# Design Exercise

Q-1 - Good detail on how delegation would work.  However, what would happen to A's votes if A delegates to B and then B delegates to C?  Should A's vote revert back to A given that it is non-transitive vote delegation? How would it be done? 

Q-2 - Excellent answer. Costs would be a big issue especially if undoing an delegation.  We'd need a loop to keep track of all the delegation history, which at the time of undoing could become really expensive if there has been many delegations.

# Issues

**[technical mistake]** Quorum calculation incorrect

Example:  Given 100 members.  Quorum would be 25 (based on 25% calculation) 
          Given 25 members voted

Line 131 -> 
```
           return totalVotes > (totalMembers / 4);    //would return false when it should return true. 

                   25        >   100  / 4            // This returns false 
```

If you change the greater than to a greater than equal comparison you would open up to a rounding division issue.
Thus consider changing line 131 to 

```
uint256 voteQuorum = 4 * totalVotes; 
return  = voteQuorum >= totalMembers;
```

**[Unfinished-Feature-1]** Did not implement NFT-buying functionality in CollectorDAO

In the Project Spec it says:

"Even though this DAO has one main purpose, write your proposal system to support calling arbitrary functions, then use 
this to implement the NFT-buying behavior."

However, there is no function that implements the NFT-buying behavior. You do have a NftMarketplace contract, but it is not implemented in CollectorDAO. 

The arbitray function call in execute should be calling a public function in CollectorDAO that will get the price of the NFT from a NFTMarketplace and then call the function to buy the NFT. It should ensure that the price of the NFT is less than the max price the DAO is willing to pay for it.

Your contract calls an external contract based on your tests, but no checks are done on the price and it is only using one NftMarketplace. There are more than one NftMarketplace, and it should be passed as part of the proposal calldata.

**[Q-1]** Leaving hardhat/console.sol in production project

Your contract imports hardhat/console.sol, which is a development package.

Consider removing hardhat/console.sol from your production code.

**[Q-2]**  Naming of constants

Constants should be named with all capital letters with underscores separating words. Examples: MAX_SEED_RAISE, 
MAX_GENERAL_RAISE, MAX_SEED_CONTRIBUTION, MAX_GENERAL_CONTRIBUTION

See:  [Naming styles](https://docs.soliditylang.org/en/v0.8.9/style-guide.html#naming-styles)

Consider changing name to NAME on line 21

**[Q-3]** - `tallyVotes` is fragile

If any of the votes are invalid, then the entire batch is reverted.  Even though you documented in the code that you will 
revert if one of the votes were invalid.  However, you should consider not reverting and emit an event on the error and 
continue with processing the rest of the voting.  

# Nitpicks


# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | 3 |
| Extra features             | - |
| Vulnerability              | 0 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 1 |

Total: 4

 Good job!
