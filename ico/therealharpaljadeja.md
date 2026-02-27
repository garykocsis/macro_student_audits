https://github.com/0xMacro/student.therealharpaljadeja/tree/8ecf80824c202c88b13023621cb1b3cd1022eaeb/ico

Audited By: Gary

# General Comments

Great improvement!  You addressed all the issues except 3 quality issues. 

However, while addressing the phase advance feature, you introduced another vulnerability.  ie. bypassing phases, and
ability to return to a previous phase. You need to validate the current phase before processing.  Also, a new quality 
issue was introduced in the transfer of the tokens in `contribute` during the open phase.

But overall excellent work - tests were good.  Best of Luck! 

# Design Exercise

No change from last time

# Issues

**[L-1]**  Phase Transitions - Can skip phase and go backwards in phase 

In the `advancePhase` function you are passing in a value that you are assuming is the current phase ie: currentPhase.
However, you are not validating that it is truly the current phase.  Thus, it is possible to return to a previous status 
or skip a status. 

Ex.
```
Actual phase      currentPhase (parameter)    ->     New Phase

0 - Seed                1 - General           ->     2 - Open    (Skipped Phase) 
2 - Open                0 - Seed              ->     1 - General (Backwards in Phase)   
```

Consider adding a require statement to ensure that actual current phase is equal to the phase passed into the function

**[Q-1]** Requiring contributor to make extra transaction to redeem tokens

In `contribute` when a contributor contributes during the open phase, you are redeeming the tokens for the contributor
by transferring only the amount contributed in that transaction.  If the contributor contributed in previous phases, you are requiring the contribitor to call the redeem function to get their tokens increasing their gas cost.  

Consider transferring all available tokens when a contributor contributes in the open phase. 

**[Q-2]**  Modifier not needed in ICO.sol

Modifiers are useful because they reduce code redundancy. You should use modifiers if you are checking for the same 
condition in multiple functions. `whenNotPaused()` is only being checked in `contribute()`

Consider adding a require statement in `contribute()` for when paused instead. 

**[Q-3]** Event attributes not indexed

You can add the attribute 'indexed' to up to three parameters which adds them to a special data structure known as “topics” 
instead of the data part of the log.

Topics allow you to search for events, for example when filtering a sequence of blocks for certain events. You can also 
filter events by the address of the contract that emitted the event.

see: https://docs.soliditylang.org/en/develop/contracts.html#events

**[Q-4]** Use NatSpec format for comments

Solidity contracts can use a special form of comments to provide rich documentation for functions, return variables and 
more. This special form is named the Ethereum Natural Language Specification Format (NatSpec).

It is recommended that Solidity contracts are fully annotated using NatSpec for all public interfaces (everything in the 
ABI).

Using NatSpec will make your contracts more familiar for others audit, as well as making your contracts look more standard.

For more info on NatSpec, check out this guide.

Consider annotating your contract code via the NatSpec comment standard.



# Score

| Reason                     | Score |
| -------------------------- | ----- |
| Late                       | -     |
| Unfinished features        | -     |
| Extra features             | -     |
| Vulnerability              | 1     |
| Unanswered design exercise | -     |
| Insufficient tests         | -     |
| Technical mistake          | -     |

Total: 1

Great job!

---------------------------------------------------------------------------

## Original Mico-Audit  
https://github.com/0xMacro/student.therealharpaljadeja/tree/8ecf80824c202c88b13023621cb1b3cd1022eaeb/ico

Audited By: Gary


# General Comments

Good effort. Be careful how you mint tokens. Usually tokens are defaulted with 18 decimals to allow for fractional 
ownership. Try not to have any test cases failing.  There was one that failed. There were several quality isues which 
you should try to address for your next project.  You don't want to keep on having the same quality issues in your 
upcoming projects.     

Note: the README.MD should contain information regarding the requirements 
 
# Design Exercise
A Timelock contract is a good approach because then you don't need to write that code yourself, and it does One 
Thing Right. Though I expected more detail on exactly how that would work; pseudocode snippets are always appreciated!

# Issues

**[H-1]** Can redeem for more tokens than contributed

In  `contribute` when a contributor contributes in the open phase, you are sending the contributor the tokens based on that
contribution. (msg.value) and adding to the contributors total contribution (`amountContributedBy[msg.sender)`).
However, the contributor could then call `redeem` and the contract will transfer tokens to the contributor based on the 
value in `amountContributedBy[msg.sender]`  As a result, the contributor will double their tokens. 

Consider not adding to `amountContributedBy[msg.sender)` in `contribute` when the Phase is Open.  Or you can have the
contributor in the open phase claim all their tokens up to that point instead of just the current contribution. 

**[M-1]** Transfer tax can be avoided.

The tax deduction is performed in an override of the `transfer()` function, but this will not catch all transfers. 
ERC-20's `transferFrom()` can still be used to transfer tokens and avoid the tax logic. Putting the same logic into the 
_transfer(address,address,uint) function would catch all transfers as the inherited ERC20 implementation always uses this
internally.

Consider overriding both `transfer()` and `transferFrom()` and applying tax logic, or override the `_transfer()` function,
which is called from both of ERC-20's `transfer()` and `transferFrom()`.

**[L-1]** Dangerous Phase Transitions

If the `advancePhase` function is called twice, a phase can accidentally be skipped. There are a few situations where 
this might occur:

1. Front-end client code malfunction calling the function twice.
2. Human error double-clicking a button on the interface on accident.
3. Repeat invocations with intent - Uncertainty around whether or not a transaction went through, or having a delay before
    a transaction processes, are common occurrences on Ethereum today.

Consider refactoring this function by adding an input parameter that specifies either the expected current phase, or
 he expected phase to transition to.

**[Technical Mistake-1]**  Not minting correct amount of tokens

ERC20 defaults with 18 decimals.  Thus by minting 500000 tokens, you are actually minting with implied decimals
 .000000000000500000

Consider changing line 14 to
```
 _mint(owner, 500_000 *  10**18);
```

As a result, trading fractional tokens will be permissable.  Without the 10**18, a fractional token like 1.5 SPC could not
be achieved. 

See [ERC20](https://docs.openzeppelin.com/contracts/2.x/erc20) on decimals


**[Extra Feature]** Removing whitelisted addresses is not part of the spec

This feature increases the attack surface of the contract and deviates from the spec. Being able to remove addresses means 
even after an address has been added, they are at the mercy of the owner of the ICO, who can
remove them at any time.

**[Q-1]** Use immutable variables

There are a number of variables set in the constructor on `SpaceCOin.sol` that don't change. (owner, treasury) These can be made immutable. See https://docs.soliditylang.org/en/v0.8.9/contracts.html#constant-and-immutable-state-variables

FYI

Unchanged variables should be marked constant or immutable

Contracts that includes storage variables that are not updated by any functions and do not change can save gas and improve readability by marking these variables as either constant or immutable.

What's the difference? In both cases, the variables cannot be modified after the contract has been constructed. For constant variables, the value has to be fixed at compile-time, while for immutable, it can still be assigned at construction time.

Compared to regular state variables, the gas costs of constant and immutable variables are much lower. For a constant variable, the expression assigned to it is copied to all the places where it is accessed and also re-evaluated each time. This allows for local optimizations. Immutable variables are evaluated once at construction time and their value is copied to all the places in the code where they are accessed. For these values, 32 bytes are reserved, even if they would fit in fewer bytes. Due to this, constant values can sometimes be cheaper than immutable values.

Consider marking unchanged storage variables after being updated in the constructor as immutable.

**[Q-2]** Needless setting of storage variables' initial values

This is not needed (and wastes gas) because every variable type has a 
default value it gets set to upon declaration. 

For example:
```
address a;  // will be initialized to the 0 address (address(0))
uint256 b;  // will be initialized to 0
bool c;     // will be initialized to false
```
Consider not setting initial values for storage variables that would
otherwise be equal to their default values. 

In `SpaceCoin'`do not initialize to false for `isTransferTaxed `in the constructor.
In `ICO` do not initialize to 0 for `totalRaised`, and do not initialize `phase` to `Phase.SEED` as phase is initialized 
to 0 which refers to the first element in enum which corresponds to SEED 

**[Q-3]**  Modifier not needed in SpaceCoin.sol

Modifiers are useful because they reduce code redundancy. You should use modifiers if you are checking for the same 
condition in multiple functions. onlyOwner() is only being checked in `toggleTax`

Consider adding a require statement in `toggleTax` for owner instead

**[Q-4]** Event attributes not indexed

You can add the attribute 'indexed' to up to three parameters which adds them to a special data structure known as “topics” 
instead of the data part of the log.

Topics allow you to search for events, for example when filtering a sequence of blocks for certain events. You can also 
filter events by the address of the contract that emitted the event.

see: https://docs.soliditylang.org/en/develop/contracts.html#events

**[Q-5]** Use NatSpec format for comments

Solidity contracts can use a special form of comments to provide rich documentation for functions, return variables and 
more. This special form is named the Ethereum Natural Language Specification Format (NatSpec).

It is recommended that Solidity contracts are fully annotated using NatSpec for all public interfaces (everything in the 
ABI).

Using NatSpec will make your contracts more familiar for others audit, as well as making your contracts look more standard.

For more info on NatSpec, check out this guide.

Consider annotating your contract code via the NatSpec comment standard.

**[Q-6]** Users can become contributors for free (+ gas)

There is no check that `msg.value > 0` in the `contribute()` function. This means 
users can get added to the contributors array without having contributed anything.

Consider checking to ensure users contribute a minimum amount of ETH to
be added to the contributors array.

**[Q-7]** redeem functionality is pauseable by owner

Pausing the ability for contributors to withdraw their funds is not part of the spec, but it makes sense to prevent 
potentially  malicious addresses from being able to withdraw more funds than their owed, so we won't add
points for this

**[Q-8]**  0 tokens could be transferred unnecessarily.

In `redeem()`, check to make sure amountContributedBy[msg.sender] is greater than 0 before transferring.

**[Q-9]** Unused variable/function   - goal

Unused storage variables and functions needlessly increase the cost of deployment, and confuse readers of the contract. Please remove them if they are not used.

**[Q-10]** Adding allow-listed addresses 1 by 1 is very gas inefficient

Each Ethereum transaction has an initial fixed cost of 21_000 gas, which
is in addition to the cost of executing computation and storing variables
in the contract. By only allowing a single allowed address to be added
per function call, this is going to waste a lot of gas compared to a function
which takes in an array of allowlisted addresses and adds them in a single
transaction.

Consider changing the function to accept an `address[]` as an argument, where the function loops through these addresses adding them all in a single function call.

# Nitpicks

- The following snippet of code could be re-written
  
```
    modifier whenNotPaused() {
        require(isFundraisePaused == false, "Fundraising Paused");
        _;
    }

    modifier whenPaused() {
        require(isFundraisePaused == true, "Fundraising Active");
        _;
    }
```

TO 

```
    modifier whenNotPaused() {
        require(!isFundraisePaused, "Fundraising Paused");
        _;
    }

    modifier whenPaused() {
        require(isFundraisePaused, "Fundraising Active");
        _;
    }
```

- The following snippet of code could also be re-written

```
    function pauseFundraise() external onlyOwner whenNotPaused {
        isFundraisePaused = true;
        emit FundraisingPaused(msg.sender);
    }

    function unpauseFundraise() external onlyOwner whenPaused {
        isFundraisePaused = false;
        emit FundraisingUnpaused(msg.sender);
    }
```

 TO   (passing in a parameter)

 ```
     function setPaused(bool _paused) external onlyOwner { 
        isFundraisePaused = _paused;        
    }
```

These would save in size of bytecode.  

# Score

| Reason                     | Score |
| -------------------------- | ----- |
| Late                       | -     |
| Unfinished features        | -     |
| Extra features             | 1     |
| Vulnerability              | 6     |
| Unanswered design exercise | -     |
| Insufficient tests         | -     |
| Technical mistake          | 1     |

Total: 8

Good effort!