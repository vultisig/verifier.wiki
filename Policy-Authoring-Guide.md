# Policy Authoring Guide (v1)

## How to Use This Guide
This guide is for anyone writing, reviewing, or maintaining permission policies for Vultisig plugins using the verifier and policy system.

- For the full technical specification—including resource naming, constraint types, and evaluation logic—see: [Policy System Technical Specification (RaghavSood’s Gist)](https://gist.github.com/RaghavSood/8b5dbe969888d022049adcd83205b339).
- This guide focuses on practical authoring, best practices, and review. Always consult the [technical spec](https://gist.github.com/RaghavSood/8b5dbe969888d022049adcd83205b339) for canonical definitions and system behavior.

## Quick Start Guide

1. **Create a basic policy** with an ALLOW rule for the specific resource(s) your plugin needs:  

   ```json
   {
     "id": "my-first-policy",
     "name": "Basic Transfer Policy",
     "description": "Allow limited ETH transfers",
     "version": "1.0",
     "rules": [
       {
         "resource": "ethereum.eth.transfer",
         "effect": "ALLOW",
         "constraints": {
           "amount": { "type": "max", "value": "0.1", "denominated_in": "ETH" }
         }
       }
     ]
   }
   ```

2. **Test your policy** with sample transactions to verify it works as expected.

3. **Deploy the policy** through the verifier API when a user installs your plugin.

> **Remember:** Rules are matched in order (first match wins), and default behavior is DENY.

---

## 1. Policy Scope: One Policy per Plugin per User
- Each plugin, for each user, has its own policy.
- When a user installs a new plugin, the plugin requests policy approval and a new policy object is created for that user-plugin pair.
- If a user installs multiple plugins (even of the same type), each gets a separate policy.
- This ensures permissions are isolated, auditable, and easy to revoke or update per plugin.

> **Summary:** Every plugin for every user is governed by its own policy. There are no shared or global policies across plugins or users.

---

## 2. Policy Structure Overview
A policy is a JSON object with metadata and an ordered list of rules. Each rule specifies:
- The resource (action/endpoint) it applies to
- The effect (`ALLOW` or `DENY`)
- Optional constraints (parameter limits, address whitelists, etc.)
- Optional authorization (e.g., prompt user)

**Example:**
```json
{
  "id": "dca-policy-001",
  "name": "DCA ETH to USDC",
  "description": "Allows weekly ETH to USDC swaps on Uniswap V2 with strict limits.",
  "version": "1.0",
  "author": "plugin-dev-xyz",
  "rules": [
    {
      "resource": "ethereum.uniswap_v2.swapExactETHForTokens",
      "effect": "ALLOW",
      "constraints": {
        "amountOutMin": { "type": "min", "value": "100" },
        "to": { "type": "vault" },
        "frequency": { "type": "max_per_period", "value": 1, "period": "week" }
      }
    },
    {
      "resource": "ethereum.uniswap_v2.*",
      "effect": "DENY"
    }
  ]
}
```
See [Section 3 of the Technical Spec](https://gist.github.com/RaghavSood/8b5dbe969888d022049adcd83205b339#3-policy-structure) for full policy structure details.

---

## 3. Namespacing and Resource Registration
- Use `{chain}.{protocol}.{function}` for EVM/ABI-based protocols.
- Use `{chain}.{asset}.transfer` for basic transfers.
- Use wildcards (`*`) for broad rules, but always place specific rules first.
- Register new resources via ABI or module registration as needed.

> Reference: [Section 2.1](https://gist.github.com/RaghavSood/8b5dbe969888d022049adcd83205b339#21-resource-naming) and [Section 4.2](https://gist.github.com/RaghavSood/8b5dbe969888d022049adcd83205b339#42-resource-registration) of the Technical Spec

---

## 4. Rule Ordering and the First-Match Principle
- Rules are evaluated in order. The first matching rule determines the outcome.
- Place specific rules before broad or wildcard rules.
- If no rule matches, the default is `DENY`.
- **Pitfall:** A broad rule (e.g., `ethereum.uniswap_v2.*`) before a specific one will shadow the specific rule.

```mermaid
flowchart TD
    A[Incoming Transaction] --> B{Check Rule 1}
    B -->|Match| C[Apply Effect & Constraints]
    B -->|No Match| D{Check Rule 2}
    D -->|Match| E[Apply Effect & Constraints]
    D -->|No Match| F{Check Rule 3}
    F -->|Match| G[Apply Effect & Constraints]
    F -->|No Match| H[Apply Default: DENY]
    C --> I[Return Result]
    E --> I
    G --> I
    H --> I
```

> Reference: [Section 3.2 of the Technical Spec](https://gist.github.com/RaghavSood/8b5dbe969888d022049adcd83205b339#32-rule-evaluation)

---

## 5. Supported Constraints for Internal v1
To keep the system simple, auditable, and maintainable, only the following constraint types are supported in the first internal version:

### 5.1 Numerical Constraints
- `fixed`: Exact value match.
- `max`: Maximum allowed value.
- `min`: Minimum allowed value.

### 5.2 Address Constraints
- `fixed`: Exact address match.
- `whitelist`: List of allowed addresses.

### 5.3 Frequency Constraints
- `max_per_period`: Limit actions per period.
  - Supported periods: `hourly`, `daily`, `monthly` (no custom periods).

**Not Supported in v1:**
- `total_value` and other aggregate constraints.
- Complex or custom operators.
- Any constraint not listed above.

For advanced verification needs or complex flows, use the non-recipe policy workflow and write custom code.

### Constraint Selection Guide

```mermaid
flowchart TD
    A[What are you constraining?] --> B{Parameter Type?}
    B -->|Numeric Amount| C{Goal?}
    B -->|Address/Account| D{Goal?}
    B -->|Frequency/Rate| E[Use max_per_period]
    
    C -->|Exact Amount| F[Use fixed]
    C -->|Maximum Limit| G[Use max]
    C -->|Minimum Threshold| H[Use min]
    
    D -->|Single Address| I[Use fixed]
    D -->|Multiple Addresses| J[Use whitelist]
```

**Example:**
```json
"constraints": {
  "recipient": { "type": "whitelist", "value": ["0xabc...", "0xdef..."] },
  "amount": { "type": "max", "value": "0.5", "denominated_in": "ETH" },
  "frequency": { "type": "max_per_period", "value": 1, "period": "month" }
}
```

---

## 6. Best Practices

### Structure & Design
- **Keep policies modular and focused** - Write separate policies for different plugins or workflows.
- **Order rules carefully** - Place specific rules before wildcards. Use the linter to check for shadowed rules.
- **Use wildcards judiciously** - Only when necessary, and always document their intent.
- **Start simple with constraints** - Use only the supported types. Propose new types only after review and clear need.

### Documentation & Communication
- **Document thoroughly** - Add descriptions to policies and rules. Explain rationale for complex rules.
- **Educate users** - Provide clear summaries and risk levels during approval.
- **Make complex rules explicit** - If business logic is complex, document examples of what will and won't be allowed.

### Lifecycle Management
- **Validate and test policies** - Use automated tools to check structure, types, and reachability. Test with real and edge cases.
- **Version and audit policies** - Track changes, audit regularly, and update as needed.
- **Plan for policy lifecycle** - Define processes for updating, revoking, and expiring policies.
- **Prepare for future composition** - If you anticipate combining policies, design explicit precedence and merging logic.

---

## 7. Common Pitfalls and Edge Cases
- **Rule shadowing:** A broad rule before a specific one will make the specific rule unreachable.
- **Ambiguous wildcards:** Multiple wildcards can match the same resource. The first in order wins.
- **Constraint type mismatch:** Applying an address constraint to a numeric parameter will cause validation errors.
- **Policy bloat:** Large policies are hard to audit. Split them up and keep them focused.
- **Stale policies:** Remove or update policies when plugins are deprecated or upgraded.
- **User misunderstanding:** Users may approve risky policies if not clearly explained. Always provide summaries and risk assessments.

> Reference: [Section 9 of the Technical Spec](https://gist.github.com/RaghavSood/8b5dbe969888d022049adcd83205b339#9-pitfalls--edge-cases)

---

## 8. Plugin-to-Policy Mapping

This section provides guidance on how to structure policies for common plugin types. Each plugin category has specific resources, parameters, and constraints that should be considered.

### DCA (Dollar-Cost Averaging) Plugin Mapping

**Key Resources:**
- `{chain}.{dex_protocol}.swapExactNativeForTokens` - For swapping native assets to tokens
- `{chain}.{dex_protocol}.swapExactTokensForTokens` - For token-to-token swaps
- `{chain}.{dex_protocol}.swapExactTokensForNative` - For swapping tokens to native assets
- `{bridge_protocol}.{bridge_function}` - For cross-chain transfers when needed

**Cross-Chain Considerations:**
- Policies may need to allow actions on multiple chains with appropriate constraints on each
- Bridge protocols require their own resource namespaces (e.g., `axelar.transfer`, `wormhole.transferTokens`)

**Critical Parameters to Constrain:**
- `amount` - Maximum spend per transaction (native or token)
- `frequency` - Limit purchases to intended schedule (e.g., weekly, daily)
- `slippage` - Minimum acceptable output (protection against front-running)
- `path` - Token path for routing (should be fixed or whitelisted)
- `to` - Recipient address (typically should be the vault itself)
- `bridgeParams` - Parameters for cross-chain operations if applicable

**Recommended Constraint Structure:**

| Parameter | Constraint Type | Rationale |
|-----------|-----------------|------------|
| `amount` | `max` | Caps maximum spend per transaction |
| `frequency` | `max_per_period` | Enforces DCA schedule |
| `amountOutMin` | `min` | Protects against slippage |
| `to` | `fixed` (vault address) | Prevents external withdrawals |
| `path` | `whitelist` | Limits to approved token pairs |
| `targetChain` | `whitelist` | Restricts to approved chains for cross-chain swaps |

### Payroll Plugin Mapping

**Key Resources:**
- `{chain}.{token}.transfer` - For base token transfers to employees
- `{chain}.{token}.approve` - For approving token spends (if needed)
- `{chain}.{token}.transferBatch` - For bulk transfers (if supported)
- `{chain}.nativeAsset.transfer` - For sending native assets as payment

**Variable Payment Structure:**
- Each recipient may receive different amounts in different tokens
- Total payroll budget needs a cap regardless of individual payments
- Multiple tokens can be used for different recipients

**Implementation Approach:**
- Use parallel arrays where the Nth recipient receives the Nth amount in the Nth token
- Example: 
  - `recipients = [0xabc..., 0xdef...]`
  - `amounts = [1.0, 2.5]`
  - `tokens = ["0xUSDC...", "0xETH..."]`
  - This means 0xabc gets 1.0 USDC and 0xdef gets 2.5 ETH

> **Important Note:** The policy verifier MUST implement array validation to ensure `recipients.length == amounts.length == tokens.length`. This validation is critical for data integrity and prevents partial or misaligned payments.

**Critical Parameters to Constrain:**
- `recipients` - Array of employee addresses (whitelist of approved addresses)
- `amounts` - Array of payment amounts (must be same length as recipients)
- `tokens` - Array of payment tokens (one per recipient)
- `frequency` - Limit to payroll schedule (e.g., monthly, bi-weekly)

**Recommended Constraint Structure:**

| Parameter | Constraint Type | Rationale |
|-----------|-----------------|------------|
| `recipients` | `whitelist` | Limits to approved employee addresses |
| `amounts[i]` | `max` (per recipient) | Caps maximum payment to any individual |
| `amounts.sum()` | `max` | Caps total payroll budget per period |
| `tokens[i]` | `whitelist` | Ensures each token is from approved list |
| `frequency` | `max_per_period` | Enforces payroll schedule |

---

## 9. Templates

### DCA Policy Example
```json
{
  "id": "dca-policy-001",
  "name": "Cross-Chain DCA Strategy",
  "description": "Weekly native asset to stablecoin swaps with cross-chain support.",
  "version": "1.0",
  "rules": [
    {
      "resource": "ethereum.uniswap_v3.swapExactNativeForTokens",
      "effect": "ALLOW",
      "constraints": {
        "amount": { "type": "max", "value": "0.1", "denominated_in": "ETH" },
        "amountOutMin": { "type": "min", "value": "100", "denominated_in": "USDC" },
        "to": { "type": "fixed", "value": "0xUserVaultAddress..." },
        "path": { "type": "whitelist", "value": ["0xUSDC...", "0xWETH..."] },
        "frequency": { "type": "max_per_period", "value": 1, "period": "week" }
      }
    },
    {
      "resource": "arbitrum.sushiswap.swapExactNativeForTokens",
      "effect": "ALLOW",
      "constraints": {
        "amount": { "type": "max", "value": "0.1", "denominated_in": "ETH" },
        "amountOutMin": { "type": "min", "value": "100", "denominated_in": "USDC" },
        "to": { "type": "fixed", "value": "0xUserVaultAddress..." },
        "frequency": { "type": "max_per_period", "value": 1, "period": "week" }
      }
    },
    {
      "resource": "wormhole.transferTokens",
      "effect": "ALLOW",
      "constraints": {
        "amount": { "type": "max", "value": "100", "denominated_in": "USDC" },
        "targetChain": { "type": "whitelist", "value": ["ethereum", "arbitrum"] },
        "frequency": { "type": "max_per_period", "value": 1, "period": "week" }
      }
    }
  ]
}
```

### Payroll Policy Example
```json
{
  "id": "payroll-policy-001",
  "name": "Cross-Chain Monthly Payroll",
  "description": "Multi-chain payroll with per-recipient amounts and tokens across Ethereum and Bitcoin.",
  "version": "1.0",
  "rules": [
    {
      "resource": "ethereum.token.transferMultiple",
      "effect": "ALLOW",
      "constraints": {
        "recipients": { 
          "type": "whitelist", 
          "value": ["0xemp1...", "0xemp2..."]
        },
        "amounts": {
          "type": "max",
          "values": ["1000", "1500"],
          "denominated_in": ["USDC", "USDC"]
        },
        "tokens": {
          "type": "whitelist",
          "value": ["0xUSDC...", "0xUSDC..."]
        },
        "amounts.sum()": {
          "type": "max", 
          "value": "3000", 
          "denominated_in": "USDC"
        },
        "frequency": {
          "type": "max_per_period", 
          "value": 1, 
          "period": "month"
        }
      }
    },
    {
      "resource": "ethereum.nativeAsset.transfer",
      "effect": "ALLOW",
      "constraints": {
        "recipients": { 
          "type": "whitelist", 
          "value": ["0xemp3..."]
        },
        "amounts": {
          "type": "max",
          "values": ["0.5"],
          "denominated_in": ["ETH"]
        },
        "frequency": {
          "type": "max_per_period", 
          "value": 1, 
          "period": "month"
        }
      }
    },
    {
      "resource": "bitcoin.btc.transfer",
      "effect": "ALLOW",
      "constraints": {
        "recipients": { 
          "type": "whitelist", 
          "value": ["bc1emp4...", "bc1emp5..."]
        },
        "amounts": {
          "type": "max",
          "values": ["0.05", "0.08"],
          "denominated_in": ["BTC", "BTC"]
        },
        "amounts.sum()": {
          "type": "max", 
          "value": "0.15", 
          "denominated_in": "BTC"
        },
        "frequency": {
          "type": "max_per_period", 
          "value": 1, 
          "period": "month"
        }
      }
    }
  ]
}
```

---

## 9. Policy Review Checklist
- Are all rules ordered from most specific to most general?
- Are wildcards used only where necessary and documented?
- Are all constraints valid for their parameter types and supported in v1?
- Is the policy modular and focused?
- Are all rules and policies documented?
- Has the policy been tested with real and edge-case transactions?
- Is the policy versioned and auditable?
- Is there a plan for updating or revoking the policy if needed?
- Is the user approval summary clear and accurate?
