# Shawn Phillip Thompson

Founder of [Sentinel Risk Intelligence LLC](https://www.sentinelriskintelligence.com). I spent about 30 years in OEM collision repair and now build control and verification tools for AI agents.

**Controls AI. Don't believe it? Check for yourself.**

## Start here: SRI Integrity Verifier

**[sri-integrity-verifier](https://github.com/2fastthompson/sri-integrity-verifier)** is the public package for controlling and checking AI agent actions.

- **What it protects:** actions that need permission, such as a high-risk change made by an AI agent.
- **The threat:** an AI agent reuses an approval, goes to a destination it was not allowed to use, acts without enough approvals, or leaves behind a decision record that is later changed.
- **How it helps:** each approved action can run only once. High-risk actions need approvals from separate approvers. If any check fails, the action is refused. Anyone can check the signed decision record offline, without private keys.

![Diagram showing an AI agent request being checked, allowed or refused, recorded, and verified offline](sri-integrity-diagram.png)

## Quick Start

Requires Git and Python 3.10 or newer.

```bash
git clone https://github.com/2fastthompson/sri-integrity-verifier.git
cd sri-integrity-verifier
pip install cryptography==43.0.0
python -m sri_integrity.cli verify examples/sample_bundle
```

On systems where Python 3 is called `python3`, use `python3` instead of `python`. The last line of the output should be **PASS**.

## Try a simple attack and see the defense

1. Run the Quick Start on the original sample. The result is **PASS**.
2. Copy the `examples/sample_bundle` folder to another location.
3. In the copy, open `audit_log.json` and change one character in the file.
4. Run `python -m sri_integrity.cli verify` followed by the path to your copy. The result is **FAIL**, with a reason code.

The included sample also contains refused cases: an attempt to reuse an approval, a high-risk action with only one of the two required approvals, and a forged signature.

![Animated illustration of checking the original sample and a changed copy](sri-integrity-demo.gif)

*This animation is an illustration. Use the Quick Start above to see the actual output.*

## Related projects

- **[The-Discovery](https://github.com/2fastthompson/The-Discovery):** public kit that checks AI agent actions against the authority the agent was given, with earlier versions and test results you can check yourself.
- **[sri-toolguard](https://github.com/2fastthompson/sri-toolguard):** a wrapper that applies fixed rules to Python and MCP-style tool calls before they run.

## Verify it yourself

This public package does not include SRI's private core detection engine, weights, or commercial products. All results published so far by SRI were run by the founder and **have not yet been independently verified**. Independent reviewers are welcome to run the public checks and share what they find.

Website: [sentinelriskintelligence.com](https://www.sentinelriskintelligence.com)
