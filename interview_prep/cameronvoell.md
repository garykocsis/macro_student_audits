Commit:(https://github.com/ShipyardDAO/student.cameronvoell/tree/cabe457e00c8ba9f396be676e97deb6ecf7541dc/interview-prep

Audited By: Gary


# Sudoku Challenge

## General Comments

Good job finding some of the vulnerabilities and gas optimization recommendations.  Below is a checklist of the items we expected the
 students to identify and the items marked 'x' are the ones that you found.   

Regarding this item that you identified:   "Check allowance before attempting transfer"
There is no need to add the check to see if there is an allowance.  The transferFrom will revert if this is the case.  Thus, it would
 be redundent to add the check.  

I encourage you to review the list and look at the contracts to identify the ones that you missed. If you are going on job interviews
 after this class, these are the types of questions that the interviewer could possibly ask.  You might fail some interviews in the 
 beginning, but learn from each and stay positive, you will eventually nail the interview.  Good luck in your Web3 career!   

## Issues

### High Severity Vulnerabilities

- [ ] `createReward()` does not validate that `ERC20.transfer` was successful.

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
- [x] Do not create new contract with every challenge, instead store within `Challenge` struct on `SudokuExchange`.
- [ ] Replace ERC20 with IERC20 to reduce bytecode size.
- [ ] Use `SudokuChallenge` interface in `SudokuExchange` in order to reduce bytecode size.
- [x] Use `external` instead of `public` on all of `SudokuExchange.sol`'s functions.
- [ ] Remove `hardhat/console.sol`.
- [ ] Eliminate duplicate information from `ChallengeReward` struct. The `challenge` struct member on line 20 is identical to the key of `rewardChallenges` on line 30. Consider removing the `challenge` struct member.
- [ ] Use `calldata` type in `createReward` to avoid unnecessary copying.
- [x] Save a memory variable allocation by getting rid of `isCorrect` function variable in `claimReward`. It can be passed directly to the `require` on the next line.

### Code Quality Issues

- [ ] There are no tests!
- [ ] Use NatSpec for comments.
- [ ] Add events to signify changes in the contract state.

## Score
"Interview failed. :slightly_frowning_face"

## Grading criteria
You must find all but 1 of the High and Medium severity vulnerabilities in order to pass this interview.
Be aware, one of the vulnerabilities is related to the design itself.
You must have at least 3 of the Gas Optimizations to pass this interview.
H - 3/7     L-  0/3     G-  3/10    Q- 0/3



# Signature MerkleDrop

## General Comments

Great job on identifying the claimer of the token as the msg.sender, and that the token would be transfered to the address that was
 passed into the function. 

Don't forget about emitting events when important non-static functions get called. This will improve the quality of the data available
 to offchain indexers

Tests are not complete. 

## Issues

[Technical Mistake] signatureClaim prevents smart contract wallets from claiming their ship

In line 95 of Airdrop.sol, you call ecrecover on the passed in signature. This works fine for EOA addresses, but does not support 
EIP-1271 smart contract signatures. So if the airdrop included an address of a smart contract wallet like a Gnosis Safe, it would be 
un-claimable.

You can use something like OZ's SignatureChecker.isValidSignatureNow function to handle EIP-1271 contract signatures.


## Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | - |
| Unanswered design exercise | - |
| Insufficient tests         | 1 |
| Technical mistake          | 2|

Total: 3
"Excellent work!"
