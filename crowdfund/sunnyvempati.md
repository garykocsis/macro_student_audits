https://github.com/ShipyardDAO/student.sunnyvempati/tree/02960fc1187f35804b953bd7acb2539e550a786b/crowdfund

The following is a micro audit of git commit 02960fc1187f35804b953bd7acb2539e550a786b by Gary

# General Comments

Nice first project.  Code was easy/simple to follow.  All requirements were satisfied with no high
vulnerabilities.  Good use of the factory pattern.  I liked the fact that you emitted events in every
function. You guarded against rentrancy by using the Checks Effects Interactions pattern.

# Design Exercise

I could not find an answer to the design exercise. Note: For next project, just add the answer to the Design exercise in the README.md

# Issues

**[M-1]** NFT reward tokens can be stolen/exploited

CrowdfunderProject.sol:121 (in_handleNftMint) You are deciding whether to mint an NFT by comparing the
number the contributor should have, based on their total contribution to date, with the number they 
currently have, obtained from balanceOf(msg.sender). However the NFT tokens are transferable, so the 
number an address currently has may be different to the number they have previously been given. You need
to track how many tokens you have awarded to each contributor. Without this there is a vulnerability 
whereby someone can make a 1 ETH contribution, then transfer their reward token to another address, then
either make a further 0.01 ETH contribution potentially repeating this many times.

**[Q-1]** Unnecessary variable declared

CrowdfunderProject.sol:138 (contribute function) No need for the senderContributions variable
Consider combining lines 138-139 and replacing line 144 like

        contributions[msg.sender] += msg.value;
        
        _handleNftMint(contributions[msg.sender]);

# Nitpicks

- SafeMath isn't needed from Solidity 0.8 onwards.
- If you were to deploy this you would want to eventually delete the import "hardhat/console.sol";

# Score

| Reason | Score |
|-|-|
| Late                       | - |
| Unfinished features        | - |
| Extra features             | - |
| Vulnerability              | 2 |
| Unanswered design exercise | 1|
| Insufficient tests         | - |
| Technical mistake          | - |

Total: 3
