https://github.com/0xMacro/student.rcstanciu/tree/db2b6cba1c130092188db50c11bbe0a00b1daf07/interview-prep

Audited By: Gary

# Sudoku Challenge

Below you will find the staff audit for both of the interview question solutions you submitted. For the Sudoku Exchange 
problem, the audit will look a little different than you're used to. Instead of issues in the code you submitted, you will
find several checklists of known vulnerabilities and known gas optimizations. We've added an `[x]` next to each item if 
 you correctly identified that item in your submission, and a `[]` if not.

## General Comments
1. A gentle heads up: the Sudoku Exchange problem is intentionally very difficult. Usually only 1 student manages to find 
enough vulnerabilities and gas optimizations to pass. Please, use this as a benchmark for how much you've learned in the 
last 6 weeks (only 6 weeks!). Even better, for those items you missed we hope you use it as a guide for the attack 
vectors to look out for on your next interview/audit.

2. Great job identifying 4 out of 7 high vulnerabilities.   It was nice to see that you identified the re-entrancy issue. Melville really stresses this vulnerability so it is good that you were able to point it out.  You identified an 
additional vulnerability regarding fee-on-transfer.  Based on the LP project that you did, this could be an issue if
the token had an fee-on-transfer.  Thus, you are correct in pointing this out. 

3. There are two vulnerabilities regarding checking the return value on the ERC20 transfer and transferFrom. These are vulnerabilities as the contract SudokuExchange does not know anything about how the ERC20 token contract was implemented. If the ERC20 contract returned false on an issue without reverting, and the calling contract did not check the return code, then it's possible the transfer call could silently fail for some tokens. Our SpaceCoin contract did not have this vulnerability because it implemented the Openzeppelin version of ERC20, which always reverted on any issues in the transfer or transferFrom functions. Best practices is to always check the return code. 

4. You found 50% of the gas optimization issues. Review the items that you missed, especially review the information regarding storage vs memory vs calldata. 

5. Overall good effort in a challenging exercise. Review the vulnerabilities/gas optimization, and code quality issues.
Hopefully, this exercise was beneficial.  I am sure you will learn from it as you start your interviewing process.

## Issues

### High Severity Vulnerabilities

- [ ] `createReward()`'s `ERC20.transferFrom` call does not check the return value for success.

- [x] `createReward()` allows overwriting of existing challenge reward/token/solved.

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
- [x] Do not create new contract with every challenge, instead store within `Challenge` struct on `SudokuExchange`.
- [x] Use `external` instead of `public` on all of `SudokuExchange.sol`'s functions.
- [x] Remove `hardhat/console.sol`. See the NPM package [hardhat-log-remover](https://www.npmjs.com/package/hardhat-log-remover)
- [x] Eliminate duplicate information from `ChallengeReward` struct. The `challenge` struct member on line 20 is identical to the key of `rewardChallenges` on line 30. Consider removing the `challenge` struct member.
- [ ] Use `calldata` type in `createReward` to avoid unnecessary copying.
- [ ] Remove a memory variable allocation by getting rid of `isCorrect` function variable in `claimReward`. It can be passed directly to the `require` on the next line.


### Code Quality Issues

- [ ] There are no tests!
- [ ] The documentation is sparse. Consider using the NatSpec format for comments, and add more variable, function, and contract comments.
- [ ] Explicitly mark the visibility of contract fields like `rewardChallenges` to be `public`.
- [ ] Add events to signify chana.

## Score

1) You must find all but 1 of the High and Medium severity vulnerabilities in order to pass this interview.
2) You must have at least 3 of the Gas Optimizations to pass this interview.

H-4/7  L-0/3  G-4/8  Q-0/4 

INTERVIEW_RESULT:
Interview failed. :slightly_frowning_face:


# Signature MerkleDrop

## General Comments

Code looks good except for the two issues that are both in `merkleClaim` and `signatureClaim`

Don't forget about emitting events when important non-static functions get called. This will improve the quality of the data available to offchain indexers

Congratulations on completing the Fellowship.  It was challenging, but now comes the reward!  
Best of luck as you enter the world of Web3! 

## Issues for `signatureClaim`

**[Technical Mistake]** `IERC20.transfer` return value is not checked

Airdrop.sol's `macroToken` variable uses the IERC20 interface, so it could be used with any ERC20-compliant token. MacroToken uses OZ's ERC20.sol implementation, which does not need to be checked for a return value (anytime the transfer or transferFrom function call would fail, it will use a REVERT opcode and throw an error). However, some ERC20 token implementations do communicate failure by returning false.  So if Airdrop does not check the return value then it's possible the transfer call could silently fail for some tokens.

**[L-1]** `signatureClaim` verifies signature against `_to`, when it should check `msg.sender`

In `signatureClaim` the address checked and then updated in the `alreadyClaimed` mapping is `_to` but it should be 
`msg.sender`. `msg.sender` is the address claiming tokens, `_to` is just the address the claimer wants to the tokens to be held in. Similarly, the address checked in the signature should be `msg.sender`. This is a Low Vulnerability because it implies that someone other than the msg.sender can submit a signature to claim the MACRO token, and since the signatures are held in some offchain database, it’s possible for those signatures to be obtained by a single user who then causes all the tokens to be claimed. The actual `_to` recipients may not want this, for example for tax purposes (an honest claimer could have waited until the next tax year to claim their token, and pay their capital gains tax).


## Issues for `merkleClaim`

**[Technical Mistake]** `IERC20.transfer` return value is not checked

Airdrop.sol's `macroToken` variable uses the IERC20 interface, so it could be used with any ERC20-compliant token. MacroToken uses OZ's ERC20.sol implementation, which does not need to be checked for a return value (anytime the transfer or transferFrom function call would fail, it will use a REVERT opcode and throw an error). However, some ERC20 token implementations do communicate failure by returning false. So if Airdrop does not check the return value then it's possible the transfer call could silently fail for some tokens.

**[L-1]** `merkleClaim` verifies signature against `_to`, when it should check `msg.sender`

In `merkleClaim` the address checked and then updated in the `alreadyClaimed` mapping is `_to` but it should be `msg.sender`. `msg.sender` is the address claiming tokens, `_to` is just the address the claimer wants to the tokens to be held in. Similarly, the address checked in the merkle proof leaf should be `msg.sender`. This is a Low Vulnerability because it implies that someone other than the `msg.sender` can submit a merkle proof to claim the MACRO token. This means it’s possible for a single user to cause all the tokens to be claimed. The actual `_to` recipients may not want this, for example for tax purposes (an honest claimer could have waited until the next tax year to claim their token, and pay their capital gains tax).


## Quality issues 

**[Q-1]** Only one event emitted 

Your Airdrop contract emits only one event.  Lack of additional event makes it hard for offchain clients to build their interfaces.

Next time do a pass through your non-static functions, looking for opportunities to add events

## Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | 2 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 2 |

Total: 4

Good effort!