https://github.com/0xMacro/student.matabeitt/tree/678313256465f1239a16ae67818e39fe896ec1ab/dao

Audited By: Gary

Excellent coding.  Well-documented code.  No vulnerabilities!  But there was an unfinished feature and one technical mistake. 
Thanks for documenting the features in the README.  I noticed however, the execute function was not documented in the README.  I suspect that part was a little bit unclear in regards how to implement the NFT-buying functions.  

In the execute function, just be careful with following the checks-effects-interactions pattern.  You updated the proposal to executed after calling the arbitrary function which could lead to re-entrancy.  However, you avoided it by adding an re-entrancy guard.   

Overall great improvement! Keep up the momentum into the final projects.  

# Design Exercise

For the first question on non-transitive vote delegation - How would it work if you want to delegate your vote to some delegate that already voted? Will you allow the delegate to vote again?

Good list of issues with transitive voting 

# Issues

**[Technical-Mistake-1]** `onERC721Received` not implemented correctly. 

In order for this function to work properly, the `CollectorDAO` contract needs to import
{IERC721Receiver} from "@openzeppelin/contracts/token/ERC721/IERC721Receiver.sol";
and inherit IERC721Receiver   

refer to: https://docs.openzeppelin.com/contracts/4.x/api/token/erc721  
```
IERC721Receiver: An interface that must be implemented by contracts if they want to accept tokens through safeTransferFrom.
```

**[Q-1]** State variables of contracts are not stored in storage in a compact way causing more gas usage.

In order to allow the EVM to optimize gas usage, ensure that you to order your storage variables such that they can be packed tightly. 
ie. Keep your uint256 variables together. Also, you stuck an uint8 variable on the very last line of the contact 

see: https://docs.soliditylang.org/en/v0.8.4/internals/layout_in_storage.html

**[Q-2]** No check for the proposal calldata length matches in `execute`

If a proposal's calldata arrays (targets, values, signatures, calldatas) are not the same length, execute() will throw an 
EXECUTION_FAILED error.

Consider adding code to check the lengths

# Nitpicks

- events located at end of the contract  (just a suggestion as indicated below) 

Inside each contract, library or interface, use the following order:

Type declarations
State variables
Events
Functions

see: https://docs.soliditylang.org/en/v0.8.4/internals/layout_in_storage.html
The goal of this guide is not to be the right way or the best way to write solidity code. The goal of this guide is consistency.

# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | - |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 1 |

Total: 1

Great Job! 
