https://github.com/0xMacro/student.dgca/tree/f52e77bdcc02532e838cf588359b70d20016f653/ico


Audited By: Gary

# General Comments

I think you might have mis-understood the requirements which caused you to have two significant vulnerabilities. Once 
in the open phase, contributions are still allowed up until the goal of 30,000 ETH is achieved.  You prevented any 
contributions in the open phase which is incorrect.  Also, redeeming should only be allowed once the contract is in the 
Open Phase. You are allowing the redemption to be both in the seed and general phase.  Again, this is incorrect.  

Good job taking the information on the last audit and adding documentation with NATSPEC.  However, you did not address the 
variables that are immutable from the constructor.  Please review the quality issues below and address them for the next
project. 

Overall good effort.  For your next project, please ask questions in the help desk or your private channel to ensure you
are understanding the requirements.  
 
# Design Exercise

Nice response.  I assume that you would update openTimestamp with the date of each 1 token release. That way, you 
could keep the logic of vesting one token per week until all the contributors tokens have been vested.     

# Issues

**[H-1]** Contributors unable to contribute in the Open Phase

The ICO does not end in the General Phase. Contributions should be allowed with no limit up until the goal of 30,000 Eth 
is achieved.  

Consider removing line 101 in `invest()` and adding code to handle the contributions for the Open Phase 

**[M-1]** Transfer tax can be avoided.

The tax deduction is performed in an override of the `transfer()` function, but this will not catch all transfers. 
ERC-20's `transferFrom()` can still be used to transfer tokens and avoid the tax logic. Putting the same logic into the 
_transfer(address,address,uint) function would catch all transfers as the inherited ERC20 implementation always uses this
internally.

Consider overriding both `transfer()` and `transferFrom()` and applying tax logic, or override the `_transfer()` function,
which is called from both of ERC-20's `transfer()` and `transferFrom()`.

**[L-1]** Able to redeem prior to the Open Phase

Contributors should only be allowed to claim their tokens in the Open Phase. 

***[L-2]** Dangerous Phase Transitions

If the `advancePhase` function is called twice, a phase can accidentally be skipped. There are a few situations where 
this might occur:

1. Front-end client code malfunction calling the function twice.
2. Human error double-clicking a button on the interface on accident.
3. Repeat invocations with intent - Uncertainty around whether or not a transaction went through, or having a delay before
    a transaction processes, are common occurrences on Ethereum today.

Consider refactoring this function by adding an input parameter that specifies either the expected current phase, 
or the expected phase to transition to. 

**[Q-1]** Use immutable variables

There are a number of variables set in the constructor that don't change. (owner, treasury) These can be made immutable. See https://docs.soliditylang.org/en/v0.8.9/contracts.html#constant-and-immutable-state-variables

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


**[Q-3]** Checking address parameters for 0 address is unnecessary

Latest versions of solc, this is checked for automatically. This check was more common in earlier versions of solidity 
where sending wrong number of parameters was not prohibited and resulted in many 0 address sends, but this is no longer 
possible.

**[Q-4]** Private storage variables:

Private variables are useful for when you don't want inherited contracts to alter those storage variables. For example, contract B imports contract A and contract A has a private variable V. From contract B, you cant change variable V. Since we aren't designing these contracts for inheritance, use of private is not required.

In other cases, you might be sure that a storage variable never needs to be accessed outside of your contract functions (ex: in DAPP front ends, other contracts that interact with yours), and in that case making a storage variable private can reduce initial contract deploy gas because a default getter function will not be generated.

In addition, "private" doesn't actually mean those variables are un-readable; unless you encrypt storage variables then they are readable by anyone who has the technical skills to read contract's storage slots (e.g. using the JSON RPC function getStorageAt). In general, you want storage variables to be open so that other humans and other contracts can read important information about your contract. Only the clearly low-level, non-pertinent variables should be private.

Consider changing your private storage variables visibility to 'public'.

**[Q-5]** Branch coverage is low

Add more tests to increase the branch coverage to at least 85% to 95%

**[Q-6]** Several functions not emitting events

You have two functions emitting events.  However, it is also important to emit events for the other functions.  An event 
would help others be informed in what is happening in the contract.  Like when the contract is paused or have been moved
to next phase.  These have implications on whether if and when an investor would invest.  

# Nitpicks

# Score

| Reason                     | Score |
| -------------------------- | ----- |
| Late                       | -     |
| Unfinished features        | -     |
| Extra features             | -     |
| Vulnerability              | 7     |
| Unanswered design exercise | -     |
| Insufficient tests         | -     |
| Technical mistake          | -     |

Total: 7

Good job!