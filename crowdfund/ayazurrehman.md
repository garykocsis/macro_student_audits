https://github.com/0xMacro/student.ayazurrehman/tree/52477b188c7609dfdbe4c9b7e26bc5f0e3a8bbb4/crowdfund

Audited By: Gary

# General Comments

Good first project. As far as vulnerabilities are concerned, you had one low regarding the use of 
_mint instead of _safeMint.  However, you had several style and quality issues.  I recommend you to
understand these issues and apply the suggestions into your next set of projects.  

Good effort in trying to get all the tests to work even though you were unable to complete the last 
two tests.  

Unfortunately, you were late with the submission and you failed to answer the design exercise. 
Otherwise your score would have been lower.  

# Design Exercise

Not provided! 

# Issues

**[L-1]** Use of _mint instead of _safeMint

In line 90 of `Project.sol`, NFT's are minted to users with the `ERC721._mint` function. However, 
this function does not check if the `_to` address is able to handle/receive ERC721 tokens, which 
would not be the case if the msg.sender was a contract that does not implement the equivalent of the
 [IERC721Receiver](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC721/IERC721Receiver.sol) interface.

Consider using `_safeMint()` instead of `_mint()` to ensure receiving addresses can handle ERC721 
tokens.

Note, using `_safeMint()` opens up a reentrancy attack vector in your contract, so make sure you 
protect against this attack by following the [checks-effects-interactions](https://docs.soliditylang.org/en/v0.8.13/security-considerations.html?highlight=checks%20effect#use-the-checks-effects-interactions-pattern) pattern in any functions that 
end up calling `_safeMint`, or adding a ReentrancyGuard modifier

**[Q-1]**  Use of `uint` instead of `uint256`

Stylistically, `uint256` makes it clear that it is a 256 bit unsigned integer. 
Some readers (especially new contract devs) find `uint` ambiguous, 
mistaking it for a different, smaller numeric type.

Consider using `uint256` instead of  `uint`

**[Q-2]** Project state not queryable

You manage project "state" (active/failed) via require checks in each function instead of a storage 
variable, which cuts down on gas costs and contract size.
That said, this approach makes it difficult for a front end or outside user to query the status of a 
contract: "is this Project  active? Can I contribute to it?".

Consider using an enum data type to represent your contract status (active/failed/cancelled). You 
could pair the enum with a public view function that returns the correct enum based on the logic 
checks that you include in each of your functions. This way you can use the same base logic in each 
function to determine contract state, as well as query contract state externally. Other approaches 
also work, this is just a suggestion!

**[Q-3]** Unnecessary state variables

In `ProjectFactory` you have _owner defined as a state variable. It's value is only given and 
referenced in the Constructor. It is not referenced anywhere else.  Thus it is not needed.  
Therefore, the constructor function is also unnecessary.  

Consider removing the Constuctor function and also the state variable _owner. 

In `Project`, projectName is declared as a state variables but not used, except in the constructor.  Thus it is unnecessary.  

Consider removing projectName as a state variable.  

Remember, state variables are stored on the blockchain, and this cost gas to store.  If not 
referenced anywhere, then it should not be declared.  

**[Q-4]**  Missing visibility of state variables

Even though state variables default to public visibility, it is common practice to explicitly state
 the variables as public.

Public variables can be accessed by all parties within and outside the contract. 

**[Q-5]**  Use immutable variables

There are a number of variables set in the `Project.sol`constructor that don't change. These can be made immutable. See https://docs.soliditylang.org/en/v0.8.9/contracts.html#constant-and-immutable-state-variables

FYI
Unchanged variables should be marked constant or immutable
Contracts that includes storage variables that are not updated by any functions and do not change can save gas and improve readability by marking these variables as either constant or immutable.
What's the difference? In both cases, the variables cannot be modified after the contract has been constructed. For constant variables, the value has to be fixed at compile-time, while for immutable, it can still be assigned at construction time.
Compared to regular state variables, the gas costs of constant and immutable variables are much lower. For a constant variable, the expression assigned to it is copied to all the places where it is accessed and also re-evaluated each time. This allows for local optimizations. Immutable variables are evaluated once at construction time and their value is copied to all the places in the code where they are accessed. For these values, 32 bytes are reserved, even if they would fit in fewer bytes. Due to this, constant values can sometimes be cheaper than immutable values.
Consider marking unchanged storage variables after being updated in the constructor as immutable on `Project.sol`
```
    address public immutable owner;
    uint256 public immutable goal;
    uint256 public immutable deadline; 
```

Note:  In `ProjectFactory.sol`  - you set the constructor variable _owner correctly as immutable

**[Q-6]** Needless setting of storage variables initial values

This is not needed (and wastes gas) because every variable type has a 
default value it gets set to upon declaration. 
For example:
```
address a;  // will be initialized to the 0 address (address(0))
uint256 b;  // will be initialized to 0
bool c;     // will be initialized to false
```
Consider not setting initial values for storage variables that would
otherwise be equal to their default values in the constructor. 
```
        tokenId = 0;
        totalRaised = 0;
        totalAvailable = 0;
```

**[Q-7]** Public vs. external functions

If a function is never called from inside your contract, but is designed
to be called externally, it is best practice to mark its visibility
`external` instead of `public`. This helps with gas savings on initial contract
deployment.

Consider changing the relevant functions' visibility to `external` from
`public`. 


**[Q-8]** Modifiers should be used if referenced in more than one function

Modifiers are useful because they reduce code redundancy. You should use modifiers if you are checking for the same condition in multiple functions
Consider adding a modifiers in `Project` for checking for
```
msg.sender == owner
totalRaised < goal
block.timestamp < deadline
isProjectLive
```

**[Q-9]** Checks-Effects-Interaction pattern not always followed

The pattern is described here: https://docs.soliditylang.org/en/v0.8.9/security-considerations.html#use-the-checks-effects-interactions-pattern 
Both the `withdrawContributions` and `withdrawRaised` functions make an external call and then emit an event. It's easy to overlook emitting an event as an effect, since it doesn't change the contract storage, but it's better to do it before any external call. I can't see any serious vulnerability here, but the ordering of events could be messed about with by a reentrant claimer!

**[Q-10]** Use NatSpec format for comments

Solidity contracts can use a special form of comments to provide rich 
documentation for functions, return variables and more. This special form is 
named the Ethereum Natural Language Specification Format (NatSpec).
It is recommended that Solidity contracts are fully annotated using NatSpec 
for all public interfaces (everything in the ABI).
Using NatSpec will make your contracts more familiar for others audit, as well
as making your contracts look more standard.
For more info on NatSpec, check out [this guide](https://docs.soliditylang.org/en/develop/natspec-format.html).
Consider annotating your contract code via the NatSpec comment standard.

In addition, you left some comments from development in the production code.  You should remove them when submitting for audit  
   ex: line 19 in `ProjectFactory.sol`   you have 
```
// TODO: replace me with the actual Project's address
```

**[Q-11]** Long Error Messages

Long error messages cost you. Generally, try to keep error messages 
[below 32 ASCII characters](https://medium.com/@chebyk.in/how-big-is-solidity-custom-error-messages-overhead-1e915724b450).
If you feel you need longer error messages, it's best practice to store them
within your client/front end.
Instead of:
```
require(msg.value >= 0.01 ether,"Min Amount should be equal to .01 Ether");
```
Consider:
```
require(msg.value >= 0.01 ether,"MIN_AMT_ERROR);
```

**[Q-12]** Leaving hardhat/console.sol in production project

Your contract imports hardhat/console.sol, which is a development package.

**[Q-13]** extra line of code

The following two lines of code in `contribute` can be coded as one line
```
        uint currentContribution = contributions[msg.sender];
        contributions[msg.sender] = currentContribution + msg.value;
```
TO
```
contributions[msg.sender] += msg.value;;
```

**[Q-14]**  Unnecessary return value

Function `mintNft` in `Project`  returns uint value back to the caller function mintNftForSender,
but mintNftForSender does not check it.  Thus, no need to have `minNFT` to return the value. 

**[Q-15]** Ineffective tests

You have multiple tests that use a `.to.be.ok` assertion, such as:
```
        it("Prevents contributors from withdrawing any funds (though they can still refund)", async () => {
          ...
          ...
          await expect(project.connect(alice).withdrawContributions()).to.be.ok;
        });
```
AND
```
      it("Allows contributors to be refunded when a project fails", async () => {
        ...
        ....
        await expect(project.connect(alice).withdrawContributions()).to.be.ok;
```   
These will both pass even if the calls to `contribute` are reverted. The assertion `.to.be.ok` just checks for the JavaScript truthiness of whatever it is given (in this case a promise) and the Chai docs recommend not using it (see https://www.chaijs.com/api/bdd/#method_ok). 

To achieve the effect you want use `await expect(...).to.not.be.reverted` instead. Note also the order of `await` then `expect` to which you would need to change in the first example above. More generally, test your tests to make sure that they do fail if the condition they test for is not met. 


# Nitpicks

- Optimize your code to reduce bytecode and deployment cost by setting optimizer in the hardhat config file.
  Melville stressed this in class   refer to: https://hardhat.org/config
  ```
  settings: {
      optimizer: {
        enabled: true,
        runs: 200

    By adding this to the hardhat config will save in gas

- Your contract  has a `receive` method as an entry point for
processing contributions in addition to the `contribute()` function. There is nothing wrong with that. However we need to be aware that `receive` is slightly special as it is used to handle
specific cases. In my personal opinion, due to this purpose/mental overloading,
we should avoid using it as part of our contract ABI. 

# Score

| Reason | Score |
|-|-|
| Late                       | 3 |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | 1 |
| Unanswered design exercise | 1 |
| Insufficient tests         | - |
| Technical mistake          | - |

Total: 5

Good job!