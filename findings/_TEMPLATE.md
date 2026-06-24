# [Severity] <function>: <one-line impact>

- **Target:** <protocol / contest> — `<Contract.sol>`
- **Severity:** High | Medium | Low | Informational
- **Category:** reentrancy | access-control | signature/replay | front-running | arithmetic | DoS | business-logic
- **Status:** confirmed in official report? (yes/no) — added after debrief

## Summary
One or two sentences: what's wrong and why it matters.

## Root cause
The exact code path. Quote the vulnerable lines (`Contract.sol#L..`) and explain the flaw.

## Impact
What an attacker gains (funds drained, winner forced, withdrawals bricked, …).

## Proof of Concept
```solidity
// Foundry test that reproduces the exploit
function test_<Exploit>() public {
    // setup -> attack -> assertion proving the violation
}
```
```bash
forge test --match-test test_<Exploit> -vvvv
```

## Recommendation
The fix (CEI pattern, access modifier, SafeMath/checked cast, pull-over-push, etc.).
