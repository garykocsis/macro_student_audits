https://github.com/0xMacro/student.chilldude/tree/1c64bb74652e25b33886781328970da2a102fe9c/dao

Audited By: Gary

# General Comments

Overall, good solution to this project. It was good to see that you ensured that there could be no reentrancy in the `execute` function in following the checks, effects, interactions pattern by updating the state of the proposal to executed prior to calling out to other contracts.  You also implemented the `onERC721Received` function to allow the contract to receive NFTs.  

Quality of code was very good.  I do have one suggestion.  You should implement a new public function that would return the status of the proposal. This would allow members to check if a proposal has enough votes prior to calling the `execute` function to make the NFT purchase.  You could replace lines 130-132 with the call to this public function too.  

Keep up the good work into your final project! 

# Design Exercise

Q-1 - Good detail on how delegation would work. I like your two approaches.  Great to see that you added 
some code to show how one could delegate to another.  The delegateBySig is a good way.  

Also you should think more about would happen to A's votes if A delegates to B and then B delegates to C? 
Should A's vote revert back to A given that it is non-transitive vote delegation? How would it be done?

Q-2 - Great perspective on this question. Because of lack of trust, you would require A to give consent to B 
to be able to delegate their votes to C.  But costs as you stated would increase to require this consent.  

Also an additional problem arises with transitive vote delegation - the possibility of loops: A delegates to B 
who delegates to C who delegates to A.

# Issues

## **[M-1]** Proposal can be executed prior to the Proposal voting period is completed

A proposal can be executed in `execute` when the quorum has been met and when there are more yes votes than 
no votes. This could happen anytime within the voting period of 7 days.  A member could campaign early to 
get enough yes votes to meet the quorum, and get it executed before the others who are not in favor could vote. 

Consider checking the end date of the proposal before executing the proposal

## **[L-1]** non-EOA addresses cannot vote

Your DAO contract only allows tallying votes using signatures, and your signature verification logic does not 
handle contract-based signatures (see https://eips.ethereum.org/EIPS/eip-1271). Contracts do not have private 
keys, so they cannot generate the signatures needed to tally votes.

This would be bad for a contract wallet which sends in 1 ETH to become a member, but then cannot vote.

To allow for this, you can add a public function for vote tallying that doesn't use signatures, but rather 
authenticates the usual way, by using `msg.sender`.

## **[Unfinished-feature-1]** Bulk Signature Vote Tallying missing 

Implementation requirements were to do the signature function in bulk 

## **[Technical-Mistake-1]**  `castVote` requires the caller to be a member, but should be callable by anyone

Implementation requirements were:
  Write a function that allows `any address` to count a DAO member's vote using offchain-generated signatures. 

In line 95 of `KaiDao.sol` you use the onlyMember modifier for castVote. Thus, only a member can send in their 
own signature to vote.

Consider removing the modifier and adding an additional require statement within the function after line 104
```
require(members[voter], "Not a member");
```
  
## **[Technical-Mistake-2]**  Incorrect format of EIP-712 could cause re-play attack

The Domain Separator `domainSeparator`  ensures a signature is only utilized on the proper chain id for the  
provided token contract address. After the Ethereum Classic fork, which continued to utilize a chain id of 1, 
the chain id was introduced to precisely identify a network. Because after the hardfork there were contracts 
deployed to the same address on both networks, the chain id needs to be included to distinguish between them.
 Otherwise an attacker could replay the same transaction on a different chain.  

You are protected in your contract, however, because you only allow one vote and you confirm that the member 
has not voted yet.  But technically, the EIP-712 should be set up properly.

Consider adding the chainid to 
```
bytes32 public constant DOMAIN_TYPEHASH = keccak256("EIP712Domain(string name,address verifyingContract)");
```
and adding block.chainid to
```
bytes32 domainSeparator = keccak256(abi.encode(DOMAIN_TYPEHASH, keccak256(bytes(name)), address(this)));
```
See https://eips.ethereum.org/EIPS/eip-712   and  https://dev.to/zemse/ethersjs-signing-eip712-typed-structs-2ph8

## **[Q-1]**  Event attributes not indexed

For easier off-chain tracking and monitoring define indexable attributes.

You can add the attribute 'indexed' to up to three parameters which adds them to a special data structure
 known as “topics” instead of the data part of the log.

Topics allow you to search for events, for example when filtering a sequence of blocks for certain events. 
You can also filter events by the address of the contract that emitted the event. (thus no need to add 
the project address to the event)

Reference: [Solidity Docs: Constant and Immutable State Variables](https://docs.soliditylang.org/en/v0.8.9/contracts.html#constant-and-immutable-state-variables)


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

- Constructors are optional
If there is no constructor specified in the contract, the contract will assume the default empty constructor,
equivalent to constructor() {}.


# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | 1 |
| Extra features             | - |
| Vulnerability              | 3 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 2 |

Total: 6

Good job!