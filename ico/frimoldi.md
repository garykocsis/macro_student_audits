https://github.com/0xMacro/student.frimoldi/tree/0c4f516af5e1ae5c0f00f193197c8b304ac2e737/ico

Audited By: Gary

# General Comments

Great code quality.  Code structure and flow is excellent.  I appreciate the effort you put forward in documenting the contract using Natspec.  It helps the auditor understand the contract better.  

You had one vulnerability which most students fail to address.  Unfortunately, you also imported an extra contract. The only allowed contract to import was ERC20.  In addition, you added an extra feature by introducing a minimum transfer amount. There should be no restriction on the amount to transfer.   

Otherwise excellent effort with this project!  Keep it up into the next set of projects.  


# Design Exercise

I appreciate the explanation on how you would update the SpaceICO contract on not transferring the tokens in the Open phase.  Good effort in demonstrating how a 1% per day over a 100 day period would be implemented. But as you stated, it would only work if the user only contributed once.  Given more time, think about a more comprehensive solution that would incorporate more than one contribution per user, and different vesting periods. 

# Issues

**[L-1]** Dangerous Phase Transitions

If the 'advancePhase' function is called twice, a phase can accidentally 
be skipped. There are a few situations where this might occur:

1. Front-end client code malfunction calling the function twice.
2. Human error double-clicking a button on the interface on accident.
3. Repeat invocations with intent - Uncertainty around whether or not a 
transaction went through, or having a delay before a transaction processes, 
are common occurrences on Ethereum today.

Consider refactoring this function by adding an input parameter that 
specifies either the expected current phase, or the expected phase to 
transition to.

**[Technical Mistake]** Importing code not specified in the project spec  (Ownable)

For this project you could only import ERC20. We want you to gain experience implementing functionality yourself, so that when you're writing code for production, you will understand how the OpenZeppelin contracts work.

**[Extra-Feature]** Minimum transfer amount 

Minimum transfer amount on a transfer was not part of the requirements.  The reason you added it according to your contract was to capture properly the tax amount.  However, if the tax switch is off, then it should not apply. This restriction would not allow a contributor in the ICO who contributed less than the minimum from claiming their tokens.  

**[Q-1]** Unnecessarily high divisor when calculating tax

Using 10000 for your divisor and 200 for tax (FEE_PERCENTAGE * 100)  instead of using 100 and 2 
increases the margin of error on the tax functionality without benefit.

Consider using smaller divisors and tax values, such as 100 and 2.

**[Q-2]** Unnecessary copying of calldata values to memory

The functions SpaceCoin initialize() and SpaceICO constructor() take arrays of addresses declared as memory. As a result, these arrays will be copied into memory from calldata. If it is declared as calldata, then this copying could be avoided.

# Nitpicks

- pause() and unpause() could be refactored into one function


# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | 1 |
| Vulnerability              | 1 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 1 |

Total: 3

Good job!
