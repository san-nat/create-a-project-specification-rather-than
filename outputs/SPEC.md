# Project Specification: Credit Card Rewards MCP

## Goal

Build an MCP server that helps users track credit card rewards, recurring credits, used benefits, and expiring offers across multiple cards.

The server should expose structured tools that coding agents and MCP clients can use to answer questions such as:

- Which card should I use for groceries this month?
- What credits do I still have left this quarter?
- Which benefits are expiring soon?
- Have I already used my Uber, airline, dining, or streaming credit?
- Which of my cards gives the best reward rate for a planned purchase?

## Target Users

- Individuals with multiple credit cards and reward programs.
- Users who want an MCP-compatible personal finance assistant.
- Agents that need structured access to card reward data instead of scraping notes or spreadsheets.

## MVP Scope

The MVP should provide a local MCP server backed by SQLite. It should support manually entered cards, reward definitions, recurring credits, usage tracking, and basic card comparison.

The MVP does not need bank login, Plaid, Gmail, Apple Wallet, or automatic transaction ingestion.

## Core Capabilities

1. Store credit cards and their metadata.
2. Store reward multipliers by category, merchant, and time period.
3. Store monthly, quarterly, annual, and one-time card credits.
4. Track how much of each reward or credit has been used.
5. List unused or partially used benefits for a given period.
6. Identify benefits expiring soon.
7. Compare cards for a category, merchant, or purchase amount.

## MCP Tools

### `get_cards()`

Return all cards for the current user.

Response should include:

- Card ID
- Display name
- Issuer
- Network
- Annual fee
- Last four digits, if provided
- Active/inactive status

### `get_rewards(card)`

Return reward definitions and recurring credits for a card.

Input:

- `card`: card ID or card display name

Response should include:

- Category or merchant
- Reward type: points, miles, cashback, statement credit, other
- Multiplier or fixed amount
- Period: monthly, quarterly, annual, one-time, custom
- Start and end dates, if applicable
- Usage rules
- Expiration date, if applicable

### `get_remaining_rewards(card)`

Return remaining credits and benefits for a card in the current period.

Input:

- `card`: card ID or card display name
- Optional `period`: ISO date range, month, quarter, or year

Response should include:

- Reward or credit name
- Original amount
- Used amount
- Remaining amount
- Period start
- Period end
- Expiration date
- Status: unused, partially_used, used, expired

### `list_unused_rewards(period)`

Return all unused or partially used rewards across cards for a period.

Input:

- `period`: month, quarter, year, or explicit date range
- Optional `include_expired`: boolean
- Optional `include_partially_used`: boolean

Response should be grouped by:

- Card
- Reward or credit
- Remaining value
- Expiration date
- Suggested priority

### `mark_reward_used(...)`

Record usage against a reward, credit, or benefit.

Input:

- `card`: card ID or card display name
- `reward_id`: reward definition ID
- `amount_used`: number
- `used_at`: ISO date
- Optional `merchant`
- Optional `description`
- Optional `transaction_id`

Behavior:

- Validate that the referenced reward exists.
- Apply usage to the correct benefit period.
- Prevent usage from exceeding the available benefit amount unless explicitly allowed.
- Return the updated remaining amount.

### `compare_cards(...)`

Compare cards for a planned purchase.

Input:

- Optional `amount`
- Optional `category`
- Optional `merchant`
- Optional `date`
- Optional `reward_preference`: cashback, points, miles, statement_credit, any

Response should include:

- Ranked cards
- Expected reward value
- Matching reward rule
- Any relevant active credits
- Caveats, such as caps, enrollment requirements, or expiration dates

## Future Capabilities

- Plaid integration for transaction import.
- Gmail integration for reward offer detection.
- Apple Wallet import.
- CSV import and export.
- Automatic benefit detection from statements.
- Browser extension or desktop UI.
- Reward valuation settings by program.
- Multi-user support with separate encrypted local profiles.
- Reminder notifications for expiring benefits.
- Rule-based recommendations for upcoming purchases.

## Technical Stack

- Runtime: Node.js
- Language: TypeScript
- Protocol: Model Context Protocol SDK
- Database: SQLite
- ORM: Prisma
- Package manager: pnpm, npm, or yarn; choose one at implementation time and document it.
- Test framework: Vitest or Jest.

## Suggested Project Structure

```text
credit-card-rewards-mcp/
  README.md
  package.json
  tsconfig.json
  prisma/
    schema.prisma
    migrations/
    seed.ts
  src/
    index.ts
    server.ts
    db/
      client.ts
    tools/
      getCards.ts
      getRewards.ts
      getRemainingRewards.ts
      listUnusedRewards.ts
      markRewardUsed.ts
      compareCards.ts
    services/
      cards.ts
      rewards.ts
      periods.ts
      comparisons.ts
    types/
      mcp.ts
      rewards.ts
  tests/
    tools/
    services/
```

## Data Model

### `users`

Stores local users. The MVP may create a single default user.

Fields:

- `id`: string primary key
- `name`: string
- `created_at`: datetime
- `updated_at`: datetime

### `cards`

Stores credit card records.

Fields:

- `id`: string primary key
- `user_id`: foreign key to `users.id`
- `display_name`: string
- `issuer`: string
- `network`: string nullable
- `last_four`: string nullable
- `annual_fee`: decimal nullable
- `opened_at`: datetime nullable
- `closed_at`: datetime nullable
- `is_active`: boolean
- `created_at`: datetime
- `updated_at`: datetime

### `reward_definitions`

Stores reward multipliers, credits, and benefits.

Fields:

- `id`: string primary key
- `card_id`: foreign key to `cards.id`
- `name`: string
- `description`: string nullable
- `reward_kind`: enum: multiplier, fixed_credit, benefit, offer
- `reward_currency`: enum: cashback, points, miles, statement_credit, other
- `category`: string nullable
- `merchant`: string nullable
- `multiplier`: decimal nullable
- `amount`: decimal nullable
- `period_type`: enum: monthly, quarterly, annual, one_time, custom
- `period_start`: datetime nullable
- `period_end`: datetime nullable
- `cap_amount`: decimal nullable
- `requires_enrollment`: boolean
- `expires_at`: datetime nullable
- `is_active`: boolean
- `created_at`: datetime
- `updated_at`: datetime

### `reward_usage`

Stores usage events for rewards and credits.

Fields:

- `id`: string primary key
- `reward_definition_id`: foreign key to `reward_definitions.id`
- `card_id`: foreign key to `cards.id`
- `user_id`: foreign key to `users.id`
- `amount_used`: decimal
- `used_at`: datetime
- `merchant`: string nullable
- `description`: string nullable
- `transaction_id`: string nullable
- `created_at`: datetime
- `updated_at`: datetime

## Period Logic

The server should normalize reward periods before calculating remaining value.

Supported period types:

- Monthly: first day through last day of the calendar month.
- Quarterly: calendar quarters, unless a custom range is provided.
- Annual: calendar year by default.
- One-time: no reset after usage.
- Custom: explicit start and end dates.

For recurring credits, usage should only count against the matching period. For example, a monthly dining credit used in May should not reduce June's remaining balance.

## Reward Comparison Logic

`compare_cards(...)` should match cards in this order:

1. Exact merchant reward or credit match.
2. Category reward match.
3. General default reward rate.
4. Other active credits or benefits relevant to the merchant or category.

The result should include transparent reasoning so the client can explain why a card ranked higher.

Example:

```json
{
  "card": "Example Gold Card",
  "expectedRewardValue": 12.5,
  "reason": "4x points on dining matched category=dining",
  "matchedRewardId": "reward_123"
}
```

## Seed Data

Include a small seed dataset for local testing:

- One default user.
- Three example cards.
- At least one monthly credit.
- At least one quarterly credit.
- At least one annual travel credit.
- At least one merchant-specific reward.
- At least one category multiplier.
- At least one usage record.

## Non-Goals For MVP

- Do not connect to bank accounts.
- Do not store credentials for financial institutions.
- Do not make purchases or transfer money.
- Do not infer transactions from emails.
- Do not estimate tax or accounting impact.
- Do not provide financial advice beyond organizing user-provided reward data.

## Security And Privacy

- Store data locally in SQLite by default.
- Do not transmit financial data to third parties.
- Do not store full card numbers.
- Treat card metadata and usage history as private user data.
- Add clear documentation for database location and deletion.
- If future integrations are added, use explicit user consent and scoped credentials.

## Acceptance Criteria

The MVP is complete when:

- The MCP server starts locally without errors.
- Prisma migrations create the SQLite database.
- Seed data can be loaded.
- All six MVP tools are registered with the MCP server.
- Each tool validates inputs and returns structured JSON-compatible responses.
- Remaining reward calculations correctly reset by period.
- Usage records reduce remaining credit balances.
- Card comparison ranks cards using merchant, category, and default reward rules.
- Automated tests cover period calculation, usage tracking, and card comparison.
- README documents installation, setup, running the server, and example tool calls.

## Implementation Milestones

1. Initialize Node.js and TypeScript project.
2. Add MCP SDK, Prisma, SQLite, and test framework.
3. Define Prisma schema and migrations.
4. Add seed data.
5. Implement period calculation service.
6. Implement reward and usage services.
7. Register MCP tools.
8. Add unit tests for services.
9. Add integration tests for MCP tool handlers.
10. Write README with setup and usage examples.

## Open Questions

- Should reward values be normalized to dollars for comparison, or should the MVP preserve native currencies only?
- Should the project support multiple users in the first version, or use a single local default user?
- Should rewards support issuer-specific categories, such as rotating quarterly categories?
- Should the MCP server allow editing and deleting cards, or only reading and marking usage in the MVP?
- Should custom period definitions support fiscal years or anniversary years?

