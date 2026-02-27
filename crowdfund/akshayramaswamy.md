https://github.com/0xMacro/student.akshayramaswamy/tree/182d0928a5f1ef4ca8d49590b53470df16e173d2/crowdfund

Audited By: Gary

# General Comments

Great job on avoiding any vulnerabilities! Especially by using _safeMint instead of _mint.  Plus you 
avoided re-entrancy on the `_safeMint` by using the Checks-Effects-Interaction pattern inside of `claimNFT`.  However, you could have also moved line 125 - `tokenCounter++` to before the `_safeMint` to be consistent with the pattern - even though it does  not cause any vulnerability.  This would mean that the token id would start at 1 instead of 0.  

I have suggested several quality improvements in your code.  Several would have made you contract more practicable such as: 
   a)  Using Push method instead of the Pull method in claiming the NFT token.  
   b)  Allowing the contributor to claim all their tokens instead of 1 at a time. 
   c)  Making your contract queryable.  

I was very impressed that you were able to achieve 100% code coverage.  Good job with writing the 
additional test cases. 

On you next project, please make sure you address the quality issues I stated below.  I think you 
should be able build upon this project and continue to do well into your next set of projects.  

# Design Exercise

There are various possible approaches to this. Using metadata is one. Another would be to reserve different id ranges for different tiers of NFT.

# Issues

**[Technical-issue-1]**  Reaching the Goal amount not determined entirely on the total contributions.

In `contribute` you are checking if the balance of the ETH in the contract equals or exceeds the goal amount.  It should be based on the total contributions not on the balance of the ETH.  ETH could be transferred to the contract by another contract calling the self-destruct function on itself.  This would bypass the `receive` function in Project.sol and forcefully send the ETH to Project.Sol 

Consider adding a new variable that would contain the total of contributions for the contract.

**[Q-1]** Requiring contributor to claim their badges multiple times

If the contributor has earned more than 1 badge, you are requiring the contributor to call `claimNFT` multiple times for each 1 badge earned.  

Consider adding while loop to mint the badges until to total amount of badges are minted. 

**[Q-2]**  Token release

The pull pattern for NFT badges isn't needed for security - you can just have them minted immediately after a contribution is made in the contribute function. The pull pattern here also increases the number of transactions a user must make.

**[Q-3]** Project state not queryable

You do a great job designing your contracts for gas efficiency and compactness/readability. You manage project "state" (active/failed) via require checks in each function instead of a storage variable, which cuts down on gas costs and contract size. That said, this approach makes it difficult for a front end or outside user to query the status of a contract: "is this Project
 active? Can I contribute to it?".

Consider using an enum data type to represent your contract status (active/failed/cancelled). You could pair the enum with a public view function that returns the correct enum based on the logic checks that you include in each of your functions. This way you can use the same base logic in each function to determine contract state, as well as query contract state externally. Other approaches also work, this is just a suggestion!

**[Q-4]** Checks-Effects-Interaction pattern not always followed

The pattern is described here: https://docs.soliditylang.org/en/v0.8.11/security-considerations.html#use-the-checks-effects-interactions-pattern 
Both the `withdrawFunds` and `refundContributors` functions make an external call and then emit an event. It's easy to overlook emitting an event as an effect, since it doesn't change the contract storage, but it's better to do it before any external call. I can't see any serious vulnerability here, but the ordering of events could be messed about with by a reentrant claimer!

**[Q-5]**  Unnecessary getter function

`ProjectFactory.sol`  Since projects (line 10) is public there is no need for the getter at line 22 . In solidity - If you have public 
state variables in your contract, the compiler will create getter functions for these automatically. Therefore, if you have already defined public state variables, you don't have to write getter functions explicitly for those variables. It isn't recommended to write getter functions for public state variables. However, for `public` state variable of array type there is an exception.  You can then only retrieve single elements of the array via the generated getter function. This mechanism exists to avoid high gas costs when returning an entire array. If would have been ok to code the getter function with an index parameter like:
```
        function getProjects(uint256 _projectId)) external view returns (Project) {
                return projects[_projectId];
```

**[Q-6]** Leaving hardhat/console.sol in production project

Your contract imports hardhat/console.sol, which is a development package.

**[Q-7]** Use NatSpec format for comments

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

**[Q-8]**  Use immutable variables

There are a number of variables set in the `Project.sol`constructor that don't change. These can be made immutable. See https://docs.soliditylang.org/en/v0.8.9/contracts.html#constant-and-immutable-state-variables

FYI
Unchanged variables should be marked constant or immutable
Contracts that includes storage variables that are not updated by any functions and do not change can save gas and improve readability by marking these variables as either constant or immutable.
What's the difference? In both cases, the variables cannot be modified after the contract has been constructed. For constant variables, the value has to be fixed at compile-time, while for immutable, it can still be assigned at construction time.
Compared to regular state variables, the gas costs of constant and immutable variables are much lower. For a constant variable, the expression assigned to it is copied to all the places where it is accessed and also re-evaluated each time. This allows for local optimizations. Immutable variables are evaluated once at construction time and their value is copied to all the places in the code where they are accessed. For these values, 32 bytes are reserved, even if they would fit in fewer bytes. Due to this, constant values can sometimes be cheaper than immutable values.
Consider marking unchanged storage variables after being updated in the constructor as immutable.
```
    address public immutable creator;
    uint256 public immutable goal;
    uint256 public immutable deadline; 
```

**[Q-9]** Needless setting of storage variables initial values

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
```
line 22:   uint256 public tokenCounter = 0; 
```

In addition, no need to initialize state variables in the constructor to its default value
```
            goalMet = false;
            projectCancelled = false;
```

**[Q-10]**  Event attributes not indexed

For easier off chain tracking and monitoring define indexable attributes.

You can add the attribute 'indexed' to up to three parameters which adds them to a special data structure known as “topics” instead of the data part of the log.

Topics allow you to search for events, for example when filtering a sequence of blocks for certain events. You can also filter events by the address of the contract that emitted the event. (thus no need to add the project address to the event)
see: https://docs.soliditylang.org/en/develop/contracts.html#events

**[Q-11]** Modifiers should be used if referenced in more than one function

Modifiers are useful because they reduce code redundancy. You should use modifiers if you are checking for the same condition in multiple functions.  However, you have several modifiers that are only being used once. For gas optimization, consider removeing the modifier and code the
require statement inside the function Modifiers that could be removed are:
```
goalIsMet()
projectRefundable()
goalAboveMin
```

**[Q-12]**  Unnecessary state variables

line 25: variable `goalMet` is unnecessary and costs gas to store.  Instead of storing this variable, you could determine if the goal is met by checking
address(this).balance >= goal   (based on your code)

**[Q-13]** Long Error Messages

Long error messages cost you. Generally, try to keep error messages 
[below 32 ASCII characters](https://medium.com/@chebyk.in/how-big-is-solidity-custom-error-messages-overhead-1e915724b450).
If you feel you need longer error messages, it's best practice to store them
within your client/front end.
Instead of:
```
require(badgesClaimed[msg.sender] < (contributors[msg.sender] / 1 ether), "Contributor has claimed all NFT badges they are eligible for");
```
Consider:
```
require(badgesClaimed[msg.sender] < (contributors[msg.sender] / 1 ether), "ALL_BADGES_CLAIMED");
```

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

- Consider emitting an event in the ClainNFT() function. 


# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | - |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | 1 |

Total: 1

 Great job!
