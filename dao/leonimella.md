https://github.com/0xMacro/student.leonimella/tree/de9635ff9877617847cfb59c79fc518244ff4329/dao

Audited By: Gary

# General Comments

Great job in keeping the vulnerabilities to a low amount. Hopefully, you will remember that contracts cannot sign 
messages as they do not have private keys.  

Couple things that you did well:
1. Prevented reentrancy on the `execute` function by following the checks, effects, interactions pattern 
   You updated the state of the proposal to executed prior to calling out to other contracts.
2. Implemented the onERC721Received function to be able to receive NFT's
3. Implemented Signature verification - The method of implementing with nonces is correct. It was not required to use EIP-712. The inclusion of nonces will help prevent replay attacks.
4. The quorum functionality to round up was good.  You were able to address Solidity's rounding down mechanism which could have made the quorum less than 25% of totalMembers. 

Couple of things for improvement
1. You created a Votes Struct with an address array of members. A better approach would have been to use a 
   mapping like mapping(address => bool) voted;

   The use of an array increases gas cost as you transverse through it. In `_vote` you loop through the members array to determine if the member has already voted.   The total membership could be large, and you would loop through every entry.  For instance, if total membership was a 1000, you would incur gas cost for every entry for every member to initially vote.  This is not a very efficient way to write a smart contract. 

   You can replace lines 213-215 with the following and put it after line 217
   require(voted[member], "Member already voted");

   This would save a significant amount in gas cost!

2. Another improvement would be combine the Proposal Struct and the Votes Struct. There is no need to have separate struct and mappings. The Votes are related to the proposal, so the information can be contained in the Proposals struct and mapping.  

Keep up the good work into your final project!    


# Design Exercise

Q-1 - Nice explanation on how you would implement an approve function for "A" to delegate to "B".  And how "A"s vote would return back to "A" if "B" transferred his vote to "C".  

Q-2 - Yes, one issue of implementing transitive delegation is that power could be centralized to a few members who might become abusive with this power.  But also think about the costs involved especially if undoing a delegation.  We'd need a loop to keep track of all the delegation history, which at the time of undoing could become really expensive if there has been many delegations.

# Issues

## **[L-1]** non-EOA addresses cannot vote

Your DAO contract only allows tallying votes using signatures, and your signature verification logic does not 
handle contract-based signatures (see https://eips.ethereum.org/EIPS/eip-1271). Contracts do not have private 
keys, so they cannot generate the signatures needed to tally votes.

This would be bad for a contract wallet which sends in 1 ETH to become a member, but then cannot vote.

To allow for this, you can add a public function for vote tallying that doesn't use signatures, but rather 
authenticates the usual way, by using `msg.sender`.

## **[Unfinished-Feature-1]** Did not implement NFT-buying functionality in DAO

In the Project Spec it says:

"Even though this DAO has one main purpose, write your proposal system to support calling arbitrary functions, then use this to implement the NFT-buying behavior."

However, there is no function that implements the NFT-buying behavior. You do have NftMarketplace contracts (`MarketplaceA.sol and MarketplaceB.sol`), but it is not implemented in `DAO.sol`.

The arbitrary function call in execute should be calling a public function in DAO that will get the price of the NFT from a NFTMarketplace and then call the function to buy the NFT. It should ensure that the price of the NFT is less than the max price the DAO is willing to pay for it.

Your contract calls an external contract based on your tests, but no checks are done on the price and it is only using one NftMarketplace. There are more than one NftMarketplace, and it should be passed as part of the proposal calldata.

Consider adding a function in DAO.sol for your NFT buying functionality that calls getPrice() and buyNft(). The parameters of the new function should include the NftMarketPlace address and maxPrice in addition to
the nftId and nft contract address.    

## **[Q-1]** Needless setting of storage variables initial values in the constructor

totalMembers is being set to 0 in the constructor

This is not needed (and wastes gas) because every variable type has a default value it gets set to upon declaration.

For example:
```
address a;  // will be initialized to the 0 address (address(0))
uint256 b;  // will be initialized to 0
bool c;     // will be initialized to false
```
Consider not setting initial values for storage variables in the constructor that would otherwise be equal to their default values.

Since there is no need to initialize totalMembers, the constructor function is not required. 
If there is no constructor specified in the contract, the contract will assume the default empty constructor,
equivalent to constructor() {}.

## **[Q-2]** quorum local variable misnamed

Your definition of quorum on line 154 in `state` is misleading
```
votes.yes + votes.no is total votes not a quorum
```

It confuses the reader of the contract especially when it is referenced in line 167
```
if (block.timestamp < proposal.voteEnd && totalMembers == quorum)
```

It appears this if statement would execute if the totalMembers equals the quorum (of 25% of totalMembers). In actuality it is total votes cast so far.

Consider renaming the quorum local variable to totalVotes. 


# Nitpicks

- Optimize your code to reduce byte code and deployment cost by setting optimizer in the hardhat config file. 
  Melville stressed this in class. Refer to: https://hardhat.org/config

Adding this to the hardhat config under solidity will save in gas:
```
settings: {
    optimizer: {
      enabled: true,
      runs: 200
```

- Misspelled `length` in `voteBySignBulk`
  
  int256 proposalsLenght
  uint256 votesLenght

    
# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | 1 |
| Extra features             | - |
| Vulnerability              | 1 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | - |

Total: 2

 Great job!

