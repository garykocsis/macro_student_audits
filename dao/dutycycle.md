https://github.com/0xMacro/student.dutycycle/tree/e962b2a147d811fbf1609be0126003626ffd4ebf/dao

Audited By: Gary

# General Comments

Nice job on this project.  You are on you way to becoming a great solidity engineer.  Couple takeaways from this project.  

1. Review the set up of the EIP-712. Make sure you know what values you need to protect against playback. 
2. Remember to always follow the checks, effects, interactions pattern
3. Know what visibility to have on your functions.  Public or external.
4. Remember contracts can not send in a transaction with a signature
5. Rounding issues with solidity

# Design Exercise

Q-1 - Good answer -  Keeping track of the delegate voting as you indicated is a very good approach. 

Q-2 - Good job in pointing out the issue when A delegates to B, and B delegates to C, and C delegates back to A and the cost of undoing delegations.

# Issues

## **[M-1]** NFT purchase price has no upper limit

When the DAO creates a proposal to purchase an NFT, the NFT seller could take advantage of that by raising the NFT price to some arbitrarily high amount.

Because the DAO does not call `NftMarketplace.getPrice` and check to make sure the price is reasonable, there is nothing stopping the DAO's funds from being drained by a malicious NFT seller.

Consider adding a maxPrice parameter to your `buyNft` function, and check the price from the marketplace to ensure it's below the maxPrice before attempting to buy the NFT.

## **[L-1]** non-EOA addresses cannot vote

Your DAO contract only allows tallying votes using signatures, and your signature verification logic does not 
handle contract-based signatures (see https://eips.ethereum.org/EIPS/eip-1271). Contracts do not have private 
keys, so they cannot generate the signatures needed to tally votes.

This would be bad for a contract wallet which sends in 1 ETH to become a member, but then cannot vote.

To allow for this, you can add a public function for vote tallying that doesn't use signatures, but rather 
authenticates the usual way, by using `msg.sender`.

## **[L-2]** Rounding issue on quorum

Solidity's rounding down mechanism will allow a fewer number of votes than would be expected.
You are capturing the quorum at proposal time on line 76 in `propose` as 
```
proposal.quorumVotes = memberCount / 4; 
```
This could result in quorumVotes to be rounded down.  
For instance;
memberCount = 10
would result in 2, but  2 is less than 25% of 10.  It should round up to 3.  

## **[Technical-Mistake-1]**  `castVotesBySignatures` requires the caller to be a member, but should be callable by anyone

Implementation requirements were:
  Write a function that allows `any address` to count a DAO member's vote using offchain-generated signatures.
  Then, write a function to do this in bulk. 

In line 141 of `DAO.sol` you use the onlyMembers modifier for castVotesBySignatures. Thus, only a member can send in a bulk of signature to vote.  It should be same as you did for `castVoteBySignature` where you did not require the caller to be a member.  Inside `castVoteBySignature` you do require that the voter is a member.  

Consider removing the modifier

## **[Technical-Mistake-2]**  Incorrect format of EIP-712 could cause re-play attack

The Domain Separator `domainSeparator`  ensures a signature is only utilized on the proper chain id for the 
provided token contract address. After the Ethereum Classic fork, which continued to utilize a chain id of 1, 
the chain id was introduced to precisely identify a network. Because after the hardfork there were contracts 
deployed to the same address on both networks, the chain id needs to be included to distinguish between them.
Otherwise an attacker could replay the same transaction on a different chain. 

In addition, the verifyingContract address should also be added.  A malicious actor could replay your signature
for another contract.  

You are protected in your contract, however, because you only allow one vote and you confirm that the member 
has not voted yet.  But technically, the EIP-712 should be set up properly. 

Consider adding the chainid and the address of the verifyingContract to 
```
bytes32 private constant DOMAIN_TYPEHASH = keccak256("EIP712Domain(string name)");
```
and adding block.chainid and address(this) to 
```
bytes32 domainSeperator = keccak256(abi.encode(DOMAIN_TYPEHASH, keccak256("DAO")));
```
See https://eips.ethereum.org/EIPS/eip-712   and  https://dev.to/zemse/ethersjs-signing-eip712-typed-structs-2ph8


## **[Q-1]** Public vs. external functions

If a function is never called from inside your contract, but is designed to be called externally, it is best practice to mark its visibility external instead of public.

Public functions copy args to memory, while external just reads from calldata. Public functions use a lot more gas because of this.

Consider changing the relevant functions visibility to external from 
public. 

propose()
execute()
castVotesBySignatures()
onERC721Received()

In addition consider changing `buyNft()`  from public to external.  It is being called from the arbitrary function on 'execute' which is making an external call to `buyNft`.

## **[Q-2]** execute function does not follow checks, effects, interactions pattern

Calls to the targets are made before the state variable of proposal.executed is updated to true.  All state variables should be updated prior to calling an external contract to avoid reentrancy.  However, you avoided this vulnerability by adding an reentrancy guard in setting the bool variable on prior to the external call, and setting it back to off after the external call.  

Consider moving line 105 - proposal.executed = true; to after line 90. 

## **[Q-3]** Events are not implemented

Though they are not an explicit requirement in the spec, it is a good practice to include events in your contract. Without them there is no easy way to track the history of the projects. In addition, they're useful for front end applications interacting with your contracts if you eventually implement them. In this case, contribution, refund, withdrawal, reaching the funding goal and project failure are all worthy of an event.

Consider adding events to your contract.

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
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | 4 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 2 |

Total: 6

 Good job!
