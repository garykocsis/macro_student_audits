https://github.com/0xMacro/student.orban/tree/8f7a92c031f7c9dd490af7372f64262cdeada4d7/interview-prep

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

2. Great job identifying 6 out of 7 high vulnerabilities.   It was nice to see that you identified the re-entrancy issue. Melville really stresses this vulnerability so it is good that you were able to point it out.  The one you missed is related to frontrunning which the class just touched on briefly.   

3. You identified the issue with not checking the return code on the transferFrom.  However, it is also an issue on a 
transfer in `claimReward`.  Best practices is to always check the return code on transfer and transferFrom.  

4. Overall very impressive effort in a challenging exercise. Review the vulnerabilities/gas optimization, and code quality issues that you missed, and try to understand why they are issues.  Hopefully, this exercise was beneficial.  I am sure you will learn from it as you start your interviewing process.

## Issues

### High Severity Vulnerabilities

- [x] `createReward()`'s `ERC20.transferFrom` call does not check the return value for success.

- [x] `createReward()` allows overwriting of existing challenge reward/token/solved.

- [x] Need to change the `.transfer` call to transfer to `msg.sender` so that it rewards the caller.

- [x] Need to change data type from `memory` to `storage` so that it changes the storage value of the `ChallengeReward`.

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
- [x] Use `calldata` type in `createReward` to avoid unnecessary copying.
- [ ] Remove a memory variable allocation by getting rid of `isCorrect` function variable in `claimReward`. It can be passed directly to the `require` on the next line.


### Code Quality Issues

- [ ] There are no tests!
- [ ] The documentation is sparse. Consider using the NatSpec format for comments, and add more variable, function, and contract comments.
- [ ] Explicitly mark the visibility of contract fields like `rewardChallenges` to be `public`.
- [x] Add events to signify changes in the contract state.

## Score

1) You must find all but 1 of the High and Medium severity vulnerabilities in order to pass this interview.
2) You must have at least 3 of the Gas Optimizations to pass this interview.

H-6/7  L-0/3  G-2/8  Q-1/4 

INTERVIEW_RESULT:
Almost passed.  You just needed one more gas optimization issue and you would have passed the interview. 
Great try but Interview failed. :slightly_frowning_face: 


# Signature MerkleDrop

## General Comments

Excellent work!. Just one issue regarding who is claiming the airdrop in both the `signatureClaim`  and  `merkleClaim`
function.  

Congratulations on completing the Fellowship.  It was challenging, but now comes the reward!  
Best of luck as you enter the world of Web3! 

## Issues for `signatureClaim`

**[L-1]** `signatureClaim` verifies signature against `_to`, when it should check `msg.sender`

In `signatureClaim` the address checked and then updated in the `alreadyClaimed` mapping is `_to` but it should be 
`msg.sender`. `msg.sender` is the address claiming tokens, `_to` is just the address the claimer wants to the tokens to be held in. Similarly, the address checked in the signature should be `msg.sender`. This is a Low Vulnerability because it implies that someone other than the msg.sender can submit a signature to claim the MACRO token, and since the signatures are held in some offchain database, it’s possible for those signatures to be obtained by a single user who then causes all the tokens to be claimed. The actual `_to` recipients may not want this, for example for tax purposes (an honest claimer could have waited until the next tax year to claim their token, and pay their capital gains tax).


## Issues for `merkleClaim`
 
 **[L-1]** `merkleClaim` verifies signature against `_to`, when it should check `msg.sender`

In `merkleClaim` the address checked and then updated in the `alreadyClaimed` mapping is `_to` but it should be `msg.sender`. `msg.sender` is the address claiming tokens, `_to` is just the address the claimer wants to the tokens to be held in. Similarly, the address checked in the merkle proof leaf should be `msg.sender`. This is a Low Vulnerability because it implies that someone other than the `msg.sender` can submit a merkle proof to claim the MACRO token. This means it’s possible for a single user to cause all the tokens to be claimed. The actual `_to` recipients may not want this, for example for tax purposes (an honest claimer could have waited until the next tax year to claim their token, and pay their capital gains tax).


## Quality isssues 


## Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | 2 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | - |

Total: 2

Great effort!