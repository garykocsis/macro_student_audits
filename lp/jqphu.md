https://github.com/0xMacro/student.jqphu/tree/d77809a1830e29364e4517ad15865d946c39c61c/lp

Audited By: Gary

# General Comments

Beautiful!  Code is elegant and simple.  It is well documented.  It shows the amount of knowledge you gained over the
course of a few weeks. Brilliant idea with attaching a video of the demo of the front end utility. 

# Design Exercise

I like your idea of providing additional reward for LP to lock up their LP tokens for a certain length of time.  Just have 
to make sure it receives value so it further incentivizes liquidity providers to deposit into the pool. 

# Issues

**[extra-feature]**  import third-party contracts

Only third-party contracts allowed to import is the Openzeppelin ERC-20 contract. You imported
"solmate/utils/FixedPointMathLib.sol"

**[Q-1]** Leaving "forge-std/Test.sol" in production project

Your contract imports "forge-std/Test.sol"  which is a development package.
Consider removing "forge-std/Test.sol" from your production code.

# Nitpicks

# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | 1 |
| Vulnerability              | - |
| Unanswered design exercise | - |
| Insufficient tests         | - |
| Technical mistake          | - |

Total: 1

Great job!
