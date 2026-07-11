# Schema-validated JSON from the Claude API (structured outputs)

When you want an LLM to return **data**, not prose, don't scrape JSON out of free text and hope. The
Claude API can constrain the response to a schema and hand you a validated object.

## Use `messages.parse` with `output_config.format`

```ts
import Anthropic from '@anthropic-ai/sdk'
import { zodOutputFormat } from '@anthropic-ai/sdk/helpers/zod'
import { z } from 'zod'

const schema = z.object({
  summary: z.string(),
  findings: z.array(
    z.object({
      severity: z.enum(['high', 'medium', 'low']),
      message: z.string(),
    }),
  ),
})

const client = new Anthropic() // reads ANTHROPIC_API_KEY

const response = await client.messages.parse({
  model: 'claude-opus-4-8',
  max_tokens: 16000,
  output_config: { format: zodOutputFormat(schema) },
  messages: [{ role: 'user', content: 'Review this diff: ...' }],
})

const result = response.parsed_output // typed as z.infer<typeof schema> | null
```

`parsed_output` is validated against your Zod schema — no `JSON.parse`, no shape-guessing. It is
`null` only if the model couldn't produce valid output, so guard for it.

## Notes from shipping this

- **Schema support:** enums, nullable (`z.string().nullable()`), integers, and nested objects work.
  Numeric ranges (`min`/`max`) and string-length constraints are not enforced by the format — validate
  those yourself after parsing if you need them.
- **Timeouts:** run non-streaming with a bounded `max_tokens` (~16000). That stays under the SDK's
  request timeout without the complexity of streaming. Reach for streaming only when you genuinely
  expect very long output.
- **Model choice:** default to a capable model and expose it as a flag so callers can trade depth for
  cost (e.g. a smaller model for cheaper runs) — don't silently downgrade.
- **Testability:** take the client as an injected dependency. Then you can unit-test the surrounding
  logic against a mock that returns a fixed `parsed_output`, with no network and no API key.
