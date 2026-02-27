https://github.com/0xMacro/student.brandonjunus/tree/efb03684fe232b92b9deae6eec99a2478a2f55a4/interview-prep

Audited By: Gary

# Sudoku Challenge

Below you will find the staff audit for both of the interview question solutions you submitted. For the Sudoku Exchange problem, the audit 
will look a little different than you're used to. Instead of issues in the code you submitted, you will find several checklists of known 
vulnerabilities and known gas optimizations. We've added an `[x]` next to each item if you correctly identified that item in your 
submission, and a `[]` if not.

## General Comments

1. A gentle heads up: the Sudoku Exchange problem is intentionally very difficult. Usually only 1 student manages to find enough 
   vulnerabilities and gas optimizations to pass. Please, use this as a benchmark for how much you've learned in the last 6 weeks (only 6 weeks!). Even better, for those items you missed we hope you use it as a guide for the attack vectors to look out for on your next interview/audit.

2.  You found 3 high vulnerabilities.  Great job in identifying the re-entrancy issue.  Melville really stresses this vulnerability so it is good that you were able to point it out.  
   
3.  There are two vulnerabilities regarding checking the return value on the ERC20 transfer and transferFrom. These are vulnerabilities as the contract `SudokuExchange` does not know anything about how the ERC20 token contract was implemented.  If the ERC20 contract returned false on an issue without reverting, and the calling contract did not check the return code, then it's possible the transfer call could silently fail for some tokens.  Our SpaceCoin contract did not have this vulnerability because it implemented the Openzeppelin version of ERC20, which always reverted on any issues in the transfer or transferFrom functions. 

4. You only identified one Gas Optimization issue.  Review the items that you missed, expecially review the information regarding 
   storage vs memory vs calldata.  Also, don't forget `hardhat/console.sol` should not be in production code. 

5. Overall good effort in a challenging exercise. I am sure you will learn from it as you start your interviewing process. 

## Issues

### High Severity Vulnerabilities

- [ ] `createReward()`'s `ERC20.transferFrom` call does not check the return value for success.

- [ ] `createReward()` allows overwriting of existing challenge reward/token/solved.

- [x] Need to change the `.transfer` call to transfer to `msg.sender` so that it rewards the caller.

- [ ] Need to change data type from `memory` to `storage` so that it changes the storage value of the `ChallengeReward`.

- [ ] `claimReward` can be front-run. `SudokuExchange` needs to change the `claimReward` logic to use a 2-stage commit-reveal process where the first transaction commits `keccak256(msg.sender + random_salt)`, and then, after some number of a blocks, in a second transaction the actual solution is provided. The `msg.sender + random_salt` hash ensures that the second transaction cannot be front-run.

- [x] Can be double-claimed. Need to check that it's not solved (or remove it from mapping).

- [x] `claimReward` is vulnerable to a reentrancy attack. (It would not be if it followed checks-effects-interactions.)

### Low Severity Vulnerabilities

- [ ] `claimReward`'s `ERC20.transfer` call does not check the return value for success.

- [ ] `createReward()` allows creating an already solved challenge (`solved=true`), locking tokens.

- [ ] The `challenge` argument in `claimReward` is controlled by the user, so they could pass in a contract address with a `validate` function that always returns `true`.

### Gas Optimizations

- [ ] Turn solc gas optimizations on.
- [ ] Gas savings from shorter error strings or Solidity Custom Errors.
- [ ] Do not create new contract with every challenge, instead store within `Challenge` struct on `SudokuExchange`.
- [x] Use `external` instead of `public` on all of `SudokuExchange.sol`'s functions.
- [ ] Remove `hardhat/console.sol`. See the NPM package [hardhat-log-remover](https://www.npmjs.com/package/hardhat-log-remover)
- [ ] Eliminate duplicate information from `ChallengeReward` struct. The `challenge` struct member on line 20 is identical to the key of `rewardChallenges` on line 30. Consider removing the `challenge` struct member.
- [ ] Use `calldata` type in `createReward` to avoid unnecessary copying.
- [ ] Remove a memory variable allocation by getting rid of `isCorrect` function variable in `claimReward`. It can be passed directly to the `require` on the next line.


### Code Quality Issues

- [ ] There are no tests!
- [ ] The documentation is sparse. Consider using the NatSpec format for comments, and add more variable, function, and contract comments.
- [ ] Explicitly mark the visibility of contract fields like `rewardChallenges` to be `public`.
- [x] Add events to signify changes in the contract state.

## Score

1) You must find all but 1 of the High and Medium severity vulnerabilities in order to pass this interview.
2) You must have at least 3 of the Gas Optimizations to pass this interview.

H-3/7  L-0/3  G-1/8  Q-1/4 

"Interview failed. :slightly_frowning_face" -->


# Signature MerkleDrop

## General Comments

Don't forget that you should only be submitting production ready code for a security audit.  You still are importing
"hardhat/console.sol" and you added an additional function for testing -  `updateMerkleRoot`.  When you are ready to submit the code for the auditor, all development code should be removed. 

Take note of the issue with checking the return code from the ERC20 transfer function and the explanation of why the return code should be checked.  

In addition, you forgot to add the check for an address to only claim its Macro token once.  This opened up for a high vulnerability as the address could drain the ERC20 contract of tokens.

Best of luck as you enter the world of Web3! 

## Issues for `signatureClaim`

**[Technical Mistake]** `IERC20.transfer` return value is not checked

Airdrop.sol's `macroToken` variable uses the IERC20 interface, so it could be used with any ERC20-compliant token. MacroToken uses OZ's 
ERC20.sol implementation, which does not need to be checked for a return value (anytime the transfer or transferFrom function call would 
fail, it will use a REVERT opcode and throw an error). However, some ERC20 token implementations do communicate failure by returning false. 
So if Airdrop does not check the return value then it's possible the transfer call could silently fail for some tokens.

**[Technical Mistake]** `signatureClaim` prevents smart contract wallets from claiming their MACRO

In line 91 of `Airdrop.sol`, you call `ecrecover` on the passed in signature. This works fine for EOA addresses, but does not support 
EIP-1271 smart contract signatures. So if the airdrop included an address of a smart contract wallet like a Gnosis Safe, it would be 
un-claimable.

You can use something like OZ's [SignatureChecker.isValidSignatureNow](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/cryptography/SignatureChecker.sol#L25) function to handle EIP-1271 contract signatures.


## Issues for `merkleClaim`

**[H-1]** Address can claim more than once accumulating more tokens and draining the ERC20 contract. 

There is no check in the `merkleClain` to restrict the address to claim more than once.  This will drain the ERC contract of tokens. 

**[Technical Mistake]** `IERC20.transfer` return value is not checked

Airdrop.sol's `macroToken` variable uses the IERC20 interface, so it could be used with any ERC20-compliant token. MacroToken uses OZ's 
ERC20.sol implementation, which does not need to be checked for a return value (anytime the transfer or transferFrom function call would 
fail, it will use a REVERT opcode and throw an error). However, some ERC20 token implementations do communicate failure by returning false.
So if Airdrop does not check the return value then it's possible the transfer call could silently fail for some tokens.

**[Extra-Feature]**  extra function

`updateMerkleRoot`  is unnecessary.  merkleRoot should be passed in via the constructor.  It will be immutable.  The contract cannot be trusted if the merkleRoot is changable.   

## Quality isssues 

**[Q-1]** Only one event emitted 

Your Airdrop contract emits only one event.  Lack of additional event makes it hard for offchain clients to build their interfaces.

Next time do a pass through your non-static functions, looking for opportunities to add events

[Q-2] Leaving hardhat/console.sol in production project

Your contract imports hardhat/console.sol, which is a development package.

Consider removing hardhat/console.sol from your production code.


## Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | 1 |
| Vulnerability              | 3 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 3 |

Total: 7

Good effort!