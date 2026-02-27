https://github.com/ShipyardDAO/student.ganzai-san/tree/68aaf28dae6f9295f20223da904ec36658fa875b/crowdfund

Audited By: Gary

# General Comments

Solid first project. Tests were comprehensive. Quality was good. Just one vulnerability on the minting. Also, only the ERC721 contract
is acceptable to be imported from Open Zeppelin. In future projects, refrain from inheriting other OZ contracts in your code
unless specified explicitly in the spec. We want you to learn implementing the code without importing other contracts.  Keep up the 
good work!   

# Design Exercise

No response found  

# Issues

**[L-1]** Use of _mint instead of _safeMint

In line 59 of Project.sol, NFT's are minted to users with the `ERC721._mint`  function. However, this function does not check if the 
`_to` address is able to handle/receive ERC721 tokens, which would not be the case if the msg.sender was a contract that does not
 implement the equivalent of the 
[IERC721Receiver](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC721/IERC721Receiver.sol) 
interface.

Consider using `_safeMint()` instead of `_mint()` to ensure receiving 
addresses can handle ERC721 tokens.

**[Technical-mistake-1]** Inheriting from contracts not in spec  (1 point)

In your contracts you inherit from Open Zeppelin's `ERC721.sol` and `ERC721URIStorage.sol`.
I admire your curiosity and resourcefulness in drawing from OZ's library of
battle tested contracts, but for the purposes of learning, it's important to
only use outside contracts in your course projects if the spec specifically
permits it.

Consider refraining from inheriting other OZ contracts in your code
unless specified explicitly in the spec.

**[EF-1]** Redundant getter functions

The `getCreator()` function returns the creator address which was not in the spec and is considered an extra feature. 

Also note:  Since `creator` (line 18) is public there is no need for the getter function. In solidity - If you have public 
state variables in your contract, the compiler will create getter functions for these automatically. Therefore, if you have already 
defined public state variables, you don't have to write getter functions explicitly for those variables. It isn't recommended to write 
getter functions for public state variables.

**[Q-1]** Private storage variables: 

Private variables are useful for when you don't want inherited contracts 
to alter those storage variables. For example, contract B imports contract A 
and contract A has a private variable V. From contract B, you can't change 
variable V. Since we aren't designing these contracts for inheritance, 
use of `private` is not required.

In other cases, you might be sure that a storage variable never needs
to be accessed outside of your contract functions (ex: in DAPP front ends,
other contracts that interact with yours), and in that case making a storage
variable `private` can reduce initial contract deploy gas because a 
default getter function will not be generated.

In addition, "private" doesn't actually mean those variables are un-readable; 
unless you encrypt storage variables then they are readable by anyone who has 
the technical skills to read contract's storage slots (e.g. using the JSON 
RPC function getStorageAt). In general, you want storage variables to be 
open so that other humans and other contracts can read important information 
about your contract. Only the clearly low-level, non-pertinent variables 
should be private.

Consider changing "projectOwner"  in `ProjectFactory`  (line 16) visibility to 'public'


**[Q-2]** Needless setting of storage variables' initial values

This is not needed (and wastes gas) because every variable type has a 
default value it gets set to upon declaration. 

For example:
```
address a;  // will be initialized to the 0 address (address(0))
uint256b;  // will be initialized to 0
bool c;     // will be initialized to false
```
Consider not setting initial values for storage variables that would
otherwise be equal to their default values.

**[Q-3]**  Modifiers should be used if reference in more than one function

Modifiers are useful because they reduce code redundancy. You should use modifiers if you are checking for the same condition in
multiple functions

Consider adding a modifier for `msg.sender == creator` and for checking the blocktimestamp against the deadline and for checking the 
raisedAmount against the goal

**[Q-4]** Functions visibility declared as public

Several of your functions can have external visiblity instead of public as these functions can only be called externally. 
`contribute()`, `getRefund()`, `cancel()`

**[Q-5]** Use immutable variables

There are a number of variables (creator and goal)  set in the constructor that don't change. These can be made immutable. See https://docs.soliditylang.org/en/v0.8.12/contracts.html#constant-and-immutable-state-variables

FYI 

Unchanged variables should be marked constant or immutable

Contracts that includes storage variables that are not updated by any functions
and do not change can save gas and improve readability
by marking these variables as either `constant` or `immutable`.

What's the difference? In both cases, the variables cannot be modified after 
the contract has been constructed. For `constant` variables, the value has to 
be fixed at compile-time, while for `immutable`, it can still be assigned at 
construction time.

Compared to regular state variables, the gas costs of `constant`and `immutable` 
variables are much lower. For a `constant` variable, the expression assigned to 
it is copied to all the places where it is accessed and also re-evaluated 
each time. This allows for local optimizations. `Immutable` variables are 
evaluated once at construction time and their value is copied to all the 
places in the code where they are accessed. For these values, 32 bytes are 
reserved, even if they would fit in fewer bytes. Due to this, `constant` values 
can sometimes be cheaper than `immutable` values.

Consider marking unchanged storage variables as either `constant` or `immutable`.

**[Q-6]** Project state not queryable

You do a great job designing your contracts for gas efficiency and compactness/readability. You manage project "state" (active/failed)
via require checks in each function instead of a storage variable, which cuts down on gas costs and contract size.

That said, this approach makes it difficult for a front end or outside user to query the status of a contract: "is this Project
 active? Can I contribute to it?".

Consider using an enum data type to represent your contract status (active/failed/cancelled). You could pair the enum with a public 
view function that returns the correct enum based on the logic checks that you include in each of your functions. This way you can use 
the same base logic in each function to determine contract state, as well as query contract state externally. Other approaches also 
work, this is just a suggestion!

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


# Nitpicks

- If you were to deploy this you would want to eventually delete the import "hardhat/console.sol";
  
- goal should be passed in as ETH  1**18 to ` ProjectFactory.create()` This would avoid multiplying it by 1 ETH before storing the 
  value. 


# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | 1 |
| Vulnerability              | 1 |
| Unanswered design exercise | 1 |
| Insufficient tests         | - |
| Technical mistake          | 1 |

Total: 4

Good job!