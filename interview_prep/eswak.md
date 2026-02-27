Commit: https://github.com/ShipyardDAO/student.eswak/tree/aa74d3b2cc5fc8bfdc70efc48bbfe5ccccab5490/interview-prep

Audited By: Gary

# Sudoku Challenge

## General Comments

Great job finding many of the vulnerabilities and gas optimization recommendations.  Below is a checklist of the items we expected the
 students to identify and the items checked are the ones that you found.  Also, excellent job on finding additional issues not on the
  list.  Your explanations were in depth.  Good point about the whitelisted ERC20 tokens. 

I encourage you to review the list and look at the contracts to identify the ones that you missed.  Best of luck with your career in
 Web3!

## Issues

### High Severity Vulnerabilities

- [ ] `createReward()` does not validate that `ERC20.transfer` was successful.

- [x] `createReward()` allows overwriting of existing challenge reward/token/solved.

- [x] Need to change the `.transfer` call to transfer to `msg.sender` so that it rewards the caller.

- [x] Need to change data type from `memory` to `storage` so that it changes the storage value of the `ChallengeReward`.

- [ ] `claimReward` can be front-run. `SudokuExchange` needs to change the `claimReward` logic to use a 2-stage commit-reveal process where the first transaction commits `keccak256(msg.sender + random_salt)`, and then, after some number of a blocks, in a second transaction the actual solution is provided. The `msg.sender + random_salt` hash ensures that the second transaction cannot be front-run.

- [X] Can be double-claimed. Need to check that it's not solved (or remove it from mapping).

- [x] `claimReward` is vulnerable to a reentrancy attack. (It would not be if it followed checks-effects-interactions.)

### Low Severity Vulnerabilities

- [ ] `claimReward`'s `ERC20.transfer` call does not check the return value for success.

- [x] `createReward()` allows creating an already solved challenge (`solved=true`), locking tokens.

- [x] The `challenge` argument in `claimReward` is controlled by the user, so they could pass in a contract address with a `validate` function that always returns `true`.

### Gas Optimizations

- [ ] Turn solc gas optimizations on.
- [ ] Gas savings from shorter error strings or Solidity Custom Errors.
- [ ] Do not create new contract with every challenge, instead store within `Challenge` struct on `SudokuExchange`.
- [ ] Replace ERC20 with IERC20 to reduce bytecode size.
- [ ] Use `SudokuChallenge` interface in `SudokuExchange` in order to reduce bytecode size.
- [ ] Use `external` instead of `public` on all of `SudokuExchange.sol`'s functions.
- [x] Remove `hardhat/console.sol`.
- [ ] Eliminate duplicate information from `ChallengeReward` struct. The `challenge` struct member on line 20 is identical to the key of `rewardChallenges` on line 30. Consider removing the `challenge` struct member.
- [x] Use `calldata` type in `createReward` to avoid unnecessary copying.
- [ ] Save a memory variable allocation by getting rid of `isCorrect` function variable in `claimReward`. It can be passed directly to 
- [ ] the `require` on the next line.

### Code Quality Issues

- [ ] There are no tests!
- [x] Use NatSpec for comments.
- [ ] Add events to signify changes in the contract state.

## Score
Interview failed. :slightly_frowning_face

## Grading criteria
You must find all but 1 of the High and Medium severity vulnerabilities in order to pass this interview.
Be aware, one of the vulnerabilities is related to the design itself.
You must have at least 3 of the Gas Optimizations to pass this interview.
H - 5/7     L-  2/3     G-  2/10    Q- 1/3


# Signature MerkleDrop

## General Comments

Good test coverage. Code quality is good.  However you are claiming the token on the wrong address.  The claiming address should be 
the msg.sender.  See explanation below.   

## Issues

**[Technical Mistake]** Hashing incorrect address in verifying signature and merkle drop.  

In both signatureClaim and merkleClaim you are hashing the _recipient address (from the passed in parameter) with the amount in 
verifying the claim.  It should be the msg.sender address.  The msg.sender is the actual recipient of the successful claim, and the 
_recipient address is the address that the claimer will transfer the token to. It is just a convenient way for the claimer of the 
token to transfer to another address.  (Maybe for tax purposes)  

**[Technical Mistake]**  Wrong address is claiming the token (related to the issue above)

If you look at the comments on line 60 and 79  ("Allows a msg.sender to claim their $SHIP token by providing a") . It states that the msg.sender is to claim the token, not the address that is passed as a paramter to the functions of signatureClaim and merkleClaim

consider changing lines 188 and 123  to

                         uint256 _alreadyClaimed = alreadyClaimed[msg.sender];
                         alreadyClaimed[msg.sender] = _amount;
                                         

**[Technical Mistake]** signatureClaim prevents smart contract wallets from claiming their ship.

On line 72 of Airdrop.sol you call ECDSA.recover on the passed in signature. This works fine for EOA addresses, but does not support 
EIP-1271 smart contract signatures. So if the airdrop included an address of a smart contract wallet like a Gnosis Safe, it would be 
unclaimable.

You can use something like OZ's SignatureChecker.isValidSignatureNow function to handle EIP-1271 contract signatures.



## Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | - |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 6 |

Total: 6
Good Work!
