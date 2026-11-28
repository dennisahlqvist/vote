# Vote

`vote.sol` is a yes/no voting contract for a single question. Any account can cast, change, or withdraw its vote. The contract tallies the current votes three ways: one vote per address, a sum of each voter's balance of a hardcoded token, and a sum of each voter's ether balance.

The repository contains `vote.sol` and a `.gitattributes` file that marks `*.sol` as Solidity. It has no test suite, compiler config, package manifest, or deploy script, and it records no deployment address for `Vote`.

## Solidity version

```solidity
pragma solidity 0.4.25;
```

The pragma requires compiler version 0.4.25.

## How voting works

### Roles

- **Owner.** The constructor sets `owner` to the deploying account (`msg.sender`). That account is the only one that can call `kill`. `owner` has internal visibility, so the ABI exposes no `owner()` reader.
- **Voters.** Every address may call `voteYes`, `voteNo`, and `removeVote`. Token and ether balances are not checked when a vote is cast. They are read only by the weighted tally functions.

The owner votes under the same rules as every other account.

### State

| Name | Type | Visibility | Role |
| --- | --- | --- | --- |
| `question` | `string` | public | The ballot question, set in the constructor |
| `votes` | `mapping(address => VoteTypes)` | public | An address's current choice |
| `voters` | `address[]` | public | Accounts that have voted, in the order they were added |
| `owner` | `address` | internal | The deployer |
| `theDAO` | `ERC20` | internal | Token queried by `resultsWeightedByTokens` |

`VoteTypes` is an enum:

| Value | Name |
| --- | --- |
| 0 | `NotVoted` |
| 1 | `Yes` |
| 2 | `No` |

The constructor is `constructor(string _question)`. It stores `_question`, stores the deployer as `owner`, and sets `votes` of the zero address to `NotVoted`.

`question()` returns the question. `votes(address)` returns that address's `VoteTypes` value. `voters(uint256)` returns the address stored at that index. The array length has no getter of its own; an out-of-range index reverts.

### Functions

| Function | Caller | Behavior |
| --- | --- | --- |
| `voteYes()` | anyone | Sets the caller's vote to `Yes`. Appends `msg.sender` to `voters` when that address is absent from the array. Returns `true`. |
| `voteNo()` | anyone | Sets the caller's vote to `No`, with the same array rule as `voteYes`. Returns `true`. |
| `removeVote()` | an address currently in `voters` | Sets the caller's vote to `NotVoted` and overwrites each of that address's array slots with the zero address. Reverts when the caller is absent from the array. |
| `results()` | anyone (`view`) | Walks `voters` and counts entries whose current vote is `Yes` or `No`. Returns `(yesVotes, noVotes)`. |
| `resultsWeightedByTokens()` | anyone (`view`) | Walks `voters` and sums `theDAO.balanceOf(voter)` for current `Yes` and `No` votes. Returns those two sums as `(yesVotes, noVotes)`. |
| `resultsWeightedByEther()` | anyone (`view`) | Walks `voters` and sums each current voter's `address.balance` in wei. Returns those two sums as `(yesVotes, noVotes)`. |
| `kill()` | owner | Calls `selfdestruct(owner)`, which sends the contract's ether balance to the owner and removes the contract code. |

A second call to `voteYes` or `voteNo` overwrites `votes[msg.sender]`. An address that is already in `voters` is left as one entry, so switching from Yes to No (or the reverse) keeps a single slot and moves that slot's weight to the new side on the next tally.

`removeVote` leaves the array length unchanged. The zero address stays `NotVoted`, so a cleared slot adds nothing to either side. That account can vote again later; the new choice is appended as a new entry, and the old zero slot remains.

`addressInArray` is a private helper used by the vote and removal functions. It is not part of the ABI.

### Token balances

`resultsWeightedByTokens` reads this address, hardcoded on the `theDAO` state variable:

```solidity
ERC20 theDAO = ERC20(0xBB9bc244D798123fDe783fCc1C72d3Bb8C189413);
```

That address is the Ethereum mainnet The DAO token contract. The `ERC20` contract in `vote.sol` declares only `balanceOf(address) returns (uint)` and is the call interface `Vote` uses. The tally adds the raw `uint` values returned by `balanceOf`. This contract applies no decimal scaling.

The same file's `ERC20` contract has no function body, so the contract to deploy from this source is `Vote`.

### Events

`Vote` declares no events. Casting, changing, withdrawing a vote, and `kill` write no logs. Current choices are available from `votes`, `voters`, and the three result functions.

### Rules and limits

- The question is fixed at deployment. No function updates it.
- The ballot stays open until the owner calls `kill`. No function sets a deadline, a quorum, or a closed state.
- Weighted tallies use balances at the moment of the call. A later change in a voter's token balance or ether balance changes the next weighted result. `results()` counts addresses and ignores balances.
- Every vote, removal, and tally walks the full `voters` array, including slots that `removeVote` has zeroed. Gas grows with each cast and each removal. The contract sets no voter cap; the practical limit is the block gas limit.
- Solidity 0.4.25 wraps `uint` addition on overflow. The weighted sums use that arithmetic, so a total above `2^256 - 1` wraps.
- `resultsWeightedByTokens` reverts when the `balanceOf` call to the hardcoded token fails or returns data that does not decode as a `uint`. That call expects the mainnet contract at the address above.
- `voteYes` and `voteNo` return `true` when they succeed, including when the caller is only changing an existing vote.

## Compiling and deploying

This repository does not define a compile or deploy command. The following is a suggestion for building the source that is here.

Use Solidity **0.4.25**. The pragma matches that version only. Deploy the `Vote` contract. Pass the ballot question as the constructor `string`.

### Remix

1. Open `vote.sol` in [Remix](https://remix.ethereum.org).
2. Select compiler `0.4.25`.
3. Compile `vote.sol`.
4. Deploy `Vote` with the question string as the constructor argument.

### solc

With the `solc` 0.4.25 binary on your path:

```bash
solc --bin --abi vote.sol
```

The compiler prints bytecode and an ABI for both `Vote` and `ERC20`. Deploy the `Vote` bytecode. ABI-encode the question string and append it as the constructor argument. This repository does not name a target network or a deployment address for `Vote`.
