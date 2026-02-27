https://github.com/0xMacro/student.abigger87/tree/f48dfa1078839141873aaa282298dbe837c4e0d1/interview-prep

Audited By: Gary

# Sudoku Challenge

Below you will find the staff audit for both of the interview question solutions you submitted. For the Sudoku Exchange problem, the audit
 will look a little different than you're used to. Instead of issues in the code you submitted, you will find several checklists of known
 vulnerabilities and known gas optimizations. We've added an `[x]` next to each item if you correctly identified that item in your submission, and a `[]` if not.

## General Comments

1. A gentle heads up: the Sudoku Exchange problem is intentionally very difficult. Usually only 1 student manages to find enough 
   vulnerabilities and gas optimizations to pass. Please, use this as a benchmark for how much you've learned in the last 6 weeks (only 6 weeks!). Even better, for those items you missed we hope you use it as a guide for the attack vectors to look out for on your next interview/audit.

2.  Very impressive that you identified 6 out of the 7 high vulnerabilities listed below. Melville really stresses the re-entrancy vulnerability so it is good that you were able to point it out. Also, good job on identifying and explaining the front-run vulnerability.  This is an issue we did not discuss much in detail during the course.

3. There are two vulnerabilities regarding checking the return value on the ERC20 transfer and transferFrom. These are vulnerabilities as the contract `SudokuExchange` does not know anything about how the ERC20 token contract was implemented.  If the ERC20 contract returned false on an issue without reverting, and the calling contract did not check the return code, then it's possible the transfer call could silently fail for some tokens.  Our SpaceCoin contract did not have this vulnerability because it implemented the Openzeppelin version of ERC20, which always reverted on any issues in the transfer or transferFrom functions. 
   
4.  You spotted 2 additional issues that are not listed below for gas optimization and code quality. But missed on most others. Please 
   review the items that you missed, expecially review the information regarding storage vs memory vs calldata.  

5. Overall great effort on a challenging exercise!

## Issues

### High Severity Vulnerabilities

- [ ] `createReward()`'s `ERC20.transferFrom` call does not check the return value for success.

- [x] `createReward()` allows overwriting of existing challenge reward/token/solved.

- [x] Need to change the `.transfer` call to transfer to `msg.sender` so that it rewards the caller.

- [x] Need to change data type from `memory` to `storage` so that it changes the storage value of the `ChallengeReward`.

- [x] `claimReward` can be front-run. `SudokuExchange` needs to change the `claimReward` logic to use a 2-stage commit-reveal process where the first transaction commits `keccak256(msg.sender + random_salt)`, and then, after some number of a blocks, in a second transaction the actual solution is provided. The `msg.sender + random_salt` hash ensures that the second transaction cannot be front-run.

- [x] Can be double-claimed. Need to check that it's not solved (or remove it from mapping).

- [x] `claimReward` is vulnerable to a reentrancy attack. (It would not be if it followed checks-effects-interactions.)

### Low Severity Vulnerabilities

- [ ] `claimReward`'s `ERC20.transfer` call does not check the return value for success.

- [ ] `createReward()` allows creating an already solved challenge (`solved=true`), locking tokens.

- [ ] The `challenge` argument in `claimReward` is controlled by the user, so they could pass in a contract address with a `validate` function that always returns `true`.

### Gas Optimizations

- [ ] Turn solc gas optimizations on.
- [x] Gas savings from shorter error strings or Solidity Custom Errors.
- [ ] Do not create new contract with every challenge, instead store within `Challenge` struct on `SudokuExchange`.
- [ ] Use `external` instead of `public` on all of `SudokuExchange.sol`'s functions.
- [x] Remove `hardhat/console.sol`. See the NPM package [hardhat-log-remover](https://www.npmjs.com/package/hardhat-log-remover)
- [ ] Eliminate duplicate information from `ChallengeReward` struct. The `challenge` struct member on line 20 is identical to the key of `rewardChallenges` on line 30. Consider removing the `challenge` struct member.
- [ ] Use `calldata` type in `createReward` to avoid unnecessary copying.
- [ ] Remove a memory variable allocation by getting rid of `isCorrect` function variable in `claimReward`. It can be passed directly to the `require` on the next line.
- [ ] Use `calldata` data location instead of `memory` when passing ChallengeReward in `SudokuExchange.createReward`

### Code Quality Issues

- [ ] There are no tests!
- [ ] The documentation is sparse. Consider using the NatSpec format for comments, and add more variable, function, and contract comments.
- [ ] Explicitly mark the visibility of contract fields like `rewardChallenges` to be `public`.
- [ ] Add events to signify changes in the contract state.

## Score

1) You must find all but 1 of the High and Medium severity vulnerabilities in order to pass this interview.
2) You must have at least 3 of the Gas Optimizations to pass this interview.

H-6/7  L-0/3  G-2/8  Q-1/4 

 "Interview failed. :slightly_frowning_face" -->


# Signature MerkleDrop

## General Comments

Code for signatureClaim and merkleClaim looks good except that you are hashing the incorrect address to identify the actual recipient of the token. The actual receiver is the msg.sender. See my explanation below.

Also take note that you should be checking the return code on the IERC20 transfer functions.  

Best of luck in your Web3 career! 


## Issues for `signatureClaim`

**[L-1]** `signatureClaim` verifies signature against `_to`, when it should check `msg.sender`

In `signatureClaim` the address checked and then updated in the `alreadyClaimed` mapping is `_to` but it should be `msg.sender`. 
`msg.sender` is the address claiming tokens, `_to` is just the address the claimer wants to the tokens to be held in. Similarly, the address checked in the signature should be `msg.sender`. This is a Low Vulnerability because it implies that someone other than the msg.sender can submit a signature to claim the MACRO token, and since the signatures are held in some offchain database, it’s possible for those signatures to be obtained by a single user who then causes all the tokens to be claimed. The actual `_to` recipients may not want this, for example for tax purposes (an honest claimer could have waited until the next tax year to claim their token, and pay their capital gains tax).

**[Technical Mistake]** `IERC20.transfer` return value is not checked

Airdrop.sol's `macroToken` variable uses the IERC20 interface, so it could be used with any ERC20-compliant token. MacroToken uses OZ's ERC20.sol implementation, which does not need to be checked for a return value (anytime the transfer or transferFrom function call would fail, it will use a REVERT opcode and throw an error). However, some ERC20 token implementations do communicate failure by returning false. So if Airdrop does not check the return value then it's possible the transfer call could silently fail for some tokens.

**[Technical Mistake]** `signatureClaim` prevents smart contract wallets from claiming their MACRO

In line 72 of `Airdrop.sol`, you call `ECDSA.recover` on the passed in signature. This works fine for EOA addresses, but does not support EIP-1271 smart contract signatures. So if the airdrop included an address of a smart contract wallet like a Gnosis Safe, it would be un-claimable.

You can use something like OZ's [SignatureChecker.isValidSignatureNow](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/cryptography/SignatureChecker.sol#L25) function to handle EIP-1271 contract signatures.


## Issues for `merkleClaim`

**[L-1]** `merkleClaim` verifies signature against `_to`, when it should check `msg.sender`

In `merkleClaim` the address checked and then updated in the `alreadyClaimed` mapping is `_to` but it should be `msg.sender`. 
`msg.sender` is the address claiming tokens, `_to` is just the address the claimer wants to the tokens to be held in. Similarly, the address checked in the merkle proof leaf should be `msg.sender`. This is a Low Vulnerability because it implies that someone other than the `msg.sender` can submit a merkle proof to claim the MACRO token. This means it’s possible for a single user to cause all the tokens to be claimed. The actual `_to` recipients may not want this, for example for tax purposes (an honest claimer could have waited until the next tax year to claim their token, and pay their capital gains tax).

**[Technical Mistake]** `IERC20.transfer` return value is not checked

Airdrop.sol's `macroToken` variable uses the IERC20 interface, so it could be used with any ERC20-compliant token. MacroToken uses OZ's ERC20.sol implementation, which does not need to be checked for a return value (anytime the transfer or transferFrom function call would fail, it will use a REVERT opcode and throw an error). However, some ERC20 token implementations do communicate failure by returning false. So if Airdrop does not check the return value then it's possible the transfer call could silently fail for some tokens.




## Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | 2 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 4 |

Total: 6

Good Job!
