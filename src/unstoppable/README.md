# Unstoppable

There's a tokenized vault with a million DVT tokens deposited. It’s offering flash loans for free, until the grace period ends.

To catch any bugs before going 100% permissionless, the developers decided to run a live beta in testnet. There's a monitoring contract to check liveness of the flashloan feature.

Starting with 10 DVT tokens in balance, show that it's possible to halt the vault. It must stop offering flash loans.


# Solution and thinking.

## What is this?
- A vault with a millition DVT
- It offers flashloans during a "grace period" of 30 days
- Aside the vault, there is a contract monitoring the livenness of the vault -> what does it mean "liveness"?


Let's see the protocol deployment flow by checking the `setUp` function on the test file:
1. `deployer` deploys the `UnstopeableVault` contract 
2. `deployer` Calls `deposit` to enter the initial 1 Million DVT. On this deposit function, happen some interesting stuff:
    - `deposit` receives a parameter `assets` which is the quantity of the vault asset that is being deposited. This value is used to calculate the correspondant shares to mint. 
    - To calculate the correspondant shares, `deposit` calls `previewMint` which is calling `convertToShares`. Since this is the first ever deposit, `convertToShares` returns the exact same amount of assets as shares (1:1 relation).
    - The vault transfers the correspondant shares to `deployer`

This is the initial state at which we are encountering the protocol, being more specific: 
- Total Assets of the protocol are the same as the balance of DVT of the contract, 1 million DVT.
- The total amount of shares (known as total supply) has a 1:1 with the currently holded assets, so are 1 million shares too. 

From this last point, we get the next **invariant: the relation shares:assets must always be 1:1**. Remember this, is very important. 

Now, our main task is to halt the vault, it should stop offering flashloans AKA block the happy path of the `flashloan` function. If we analize this `flashloan` function, it has some conditionals at it's very beginning that reverts the transaction if certain conditions aren't met. So, the most obvious way to halt the vault' flashloan functionality, is to make one of this conditionals to always revert. 

let's analize deeply this conditionals: 
```solidity
    if (amount == 0) revert InvalidAmount(0); // fail early
    if (address(asset) != _token) revert UnsupportedCurrency(); // enforce ERC3156 requirement
    uint256 balanceBefore = totalAssets();
    if (convertToShares(totalSupply) != balanceBefore) revert InvalidBalance(); // enforce ERC4626 requirement
```

The first two conditionals depends totally on "in-transaction" variables, I can send 0 as amount and it will revert, also I can send a different address than `asset` on the `_token` parameter. both of this will make the function to revert, but only for me on that transaction, so it is not totally halting the flashloans for any other user or other transactions. 

We have only one conditional left:
```solidity
if (convertToShares(totalSupply) != balanceBefore) revert InvalidBalance();
```

This conditional is enforcing the invariant mentioned above, the 1:1 relation between shares and assets.

To evaluate this invariant, the conditional gets the current existant shares by using the `convertToShares` function, and the `balanceBefore` variable to get the current amount of assets (notice that the line before the conditional sets `balanceBefore = totalAssets()` and `totalAssets()` returns the current balance of the contract).

No, here is the big mistake: the code is passing `totalSupply` as the `assets` parameter of `convertToShares`, instead of passing the actual assets. 

Why? maybe because a developer assumption like "Hey, if relation is 1:1 then we can say that `totalSupply==totalAssets` so I can use them interchangebly". 

But, is this assumption `totalSupply==totalAssets` actully right? NO. If we directly transfer tokens to the vault (using the token's `transfer` function) then such assumption will break, because total assets will be now the new balance of the contract after our "donation", but the amount of shares will remain unchanged.

Knowing this, the attack mechanisism is very simple: donating any amount of DVT via direct transfer (even dust amounts) will make the conditional `if (convertToShares(totalSupply) != balanceBefore) revert InvalidBalance();` always revert. 

Let's see the step by step of the attack:
1. Before donating, the current assets on the vault are 1_000_000, and the current shares are 1_000_000 too. 
2. We transfer to the vault our 10 DVT, so current shares stays at 1_000_000, but now the balance of the vault is 1_000_010 (+10).
3. When someone calls `flashloan`, the conditional `if (convertToShares(totalSupply) != balanceBefore) revert InvalidBalance();` will evaluate as follows:
    - `convertToShares(1_000_000)` returns the result of `assets.mulDivDown(supply, totalAssets())` which is the same as `1_000_000 * 1_000_000 / 1_000_010` rounded to the floor, this operation is equal to `999_990`
    - `balanceBefore` is equal to the contract balance, `1_000_010`.
4. Therefore, the condition is evaluating `if (999_990 != 1_000_010)...` which of course is true, so the revert executes.
5. At this point, the flashloan functionality is totally halted, the conditional will always revert. 

**Other vulnerabilities and must-knowns**
- The Owner of Monitor contract can pause the vault by calling `checkFlashLoan` if passes 0 as `asset` parameter, because this will cause the vault's flashloan function to revert, then the catch block on the monitoring function will be triggered and will pause the vault. 
- The only way to 'unhalt' the vault is to achive again this 1:1 relation between shares and assets. So owner can either mint more shares without depositing more (impossible) or substract assets from the contract. This last option is possible by using the `execute` function that can be called by the owner to perform a transfer of DVT from the vault. But, once "unhalted" and unpaused, the attacker can just donate again.

**possible fixes**
Do not rely on the balance of the contract to be the value returned on totalAssets, instead, override the ERC4626's `_deposit` function to capture the cumulative of the assets deposited only via `mint` and `deposit` functions. Then use this sum to be returned by the `totalAssets` function, this will exclude any tokens that were transfered directly to the contract. 
Also, instead of using `convertToShares` to get current total shares, use directly the storage variable `totalSupply`. 
Notice that this will gain control over acountability, but do not avoid any kind of direct donation. So, will be good to implement a direct way to recover this extra fund from the contract or use the `execute` function for such purpose. 


### Proof of code:
Just transfer some DVT to the vault:
```solidity
    function test_unstoppable() public checkSolvedByPlayer{
        token.transfer(address(vault), 1); // even with a bit of dust it will halt the vault
    }
```