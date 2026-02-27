https://github.com/0xMacro/student.carllippert/tree/fb3da3ddf6b699cea3726b2a0c87c54e47d05e40/ico

Audited By: Gary

# General Comments

Good job with this project.  Code flows nicely.

Initially, I was questioning the Token contract on why all the tokens were being minted to the treasury, and wondering how the ICO contract would be allocated it's initial supply. Then I read your README and saw your explanation regarding your design decision where you opted to separate the token contract from the ICO contract. And have the treasury transfer the tokens to the ICO contract prior to the ICO contract accepting its first contribution.  Thus, the reason for the extra feature of having the `initialize` function.  Thanks for this clarification in your README.  

You did have two vulnerabilities. The tax also needs to be applied on the transferFrom. The other vulnerability, most people fail to address this issue. 

Keep up the good work! 

# Design Exercise

Interesting take on how you would base your design on how Superfluid "streams" money.  Good effort in explaining how you would implement this in your code by giving examples.  

Consider though thinking about how this would work if different people had different vesting schedules (different vesting length, different beginning days, etc)

# Issues

**[M-1]** Transfer tax can be avoided.

The tax deduction is performed in an override of the `transfer()` 
function, but this will not catch all transfers. ERC-20's `transferFrom()` 
can still be used to transfer tokens and avoid the tax logic. Putting the 
same logic into the _transfer(address,address,uint) function would catch 
all transfers as the inherited ERC20 implementation always uses this internally.

Consider overriding both `transfer()` and `transferFrom()` and applying tax
logic, or override the `_transfer()` function, which is called from both of
ERC-20's `transfer()` and `transferFrom()`.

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

**[Technical-error]** Incorrect tax formula

In `Token.sol` line:40  you have the tax as;
```
tax = (amount / 100) * TAX_RATE
```
In Solidity there is no concept of fractions or decimal values. Division will compute out to the whole number
Thus, if amount = 150, the tax would calculate out to 2
150 / 100  which would be 1    then 1 * 2 would be 2

However, the correct rate should be 3.  To get this number, you should always multiply before dividing.
see [slither guide](https://github.com/crytic/slither/wiki/Detector-Documentation#divide-before-multiply).

The correct formula should be
```
tax = (amount * 2) / 100    
```
This would calculate to   (150 * 2) = 300     then 300/100  would equal 3. 

**[Q-1]** Unnecessary initialization of storage variables

This is not needed (and wastes gas) because every variable type has a default value it gets set to upon declaration. 

For example:

```solidity
address a;  // will be initialized to the 0 address (address(0))
uint256 b;  // will be initialized to 0
bool c;     // will be initialized to false
```

No need to initialize state variables in the constructor to its default value, as you did here:
```
// Line 24 in `Token.sol`
taxing = false;
```

**[Q-2]** Modifiers should be used if referenced in more than one function

Modifiers are useful because they reduce code redundancy. You should use modifiers if you are checking for the same condition in multiple functions

In `ICO.sol` the two modifiers are only being referenced once in the contract. 

Consider removing the modifiers and move the code inside the `contribute` function

**[Q-3]** Public vs. external functions

If a function is never called from inside your contract, but is designed to be called externally, it is best 
practice to mark its visibility `external` instead of `public`. This helps with gas savings on intitial contract
deployment.

Consider changing the relevant functions visibility to `external` from `public`. 
`advancePhase`  , `togglePause` , `initialize`

**[Q-4]**  Add comments, and use NatSpec format

Not all functions are documented  

It is recommended that Solidity contracts are fully annotated for all public interfaces (everything in the ABI). 
Solidity contracts can use a special form of comments to provide rich documentation for functions, return 
variables and more. This special form is named the Ethereum Natural Language Specification Format (NatSpec).

Using NatSpec will make your contracts more familiar for others to audit, as well as making your contracts look more standard.

For more info on NatSpec, check out 
[this guide](https://docs.soliditylang.org/en/develop/natspec-format.html).

Consider annotating your contract code via the NatSpec comment standard.

**[Q-5]** Unnecessary copying of calldata values to memory

The functions SpaceCoin initialize() and SpaceICO constructor() take arrays of addresses declared as memory. As a result these arrays will be copied into memory from calldata. If it is declared as calldata, then this copying could be avoided.

# Nitpicks

- Consider keeping separate mapping storage for allowlist and individual contributor.  Currently, you are keeping this information in one mapping using a struct.
```
      struct User {
        bool allowlist;
        uint256 withdraw_balance;
    }

    mapping(address => User) public user;
```
However, for all contributors after the seed phase, the contract will store an extra byte for each contributor because of the boolean value.  This would increase gas cost for the contract.   

- Optimize your code to reduce byte code and deployment cost by setting optimizer in the hardhat config file. Melville stressed this in class. Refer to: https://hardhat.org/config

Adding this to the hardhat config under solidity will save in gas:
```
settings: {
    optimizer: {
      enabled: true,
      runs: 200
```


# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | 3 |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 1 |

Total: 4

 Good job!