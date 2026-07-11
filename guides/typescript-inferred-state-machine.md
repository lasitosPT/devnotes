# A type-safe state machine in TypeScript (invalid events are compile errors)

The goal: define a state machine as a plain config object and have TypeScript infer the state and
event names, so that `machine.send('NOPE')` fails to compile.

## Infer the unions from the config

```ts
type Transition = string | { target: string; guard?: (context: unknown) => boolean }

type Definition<Context> = {
  initial: string
  context?: Context
  states: Record<string, { on?: Record<string, Transition> }>
}

// State names are the keys of `states`:
type StateName<D> = D extends { states: infer S } ? keyof S & string : never

// Event names are every key that appears in any state's `on`:
type EventName<D> = D extends { states: infer S }
  ? { [K in keyof S]: S[K] extends { on: infer O } ? keyof O : never }[keyof S] & string
  : never
```

The `EventName` mapped type walks every state's `on` object and unions the keys. Matching against
`S[K] extends { on: infer O }` (required `on`, not `on?`) cleanly skips states that have no
transitions — otherwise `keyof never` leaks `string | number | symbol` into the union.

## Curry the context so guards are typed

Inferring the state/event names **and** a typed `context` in a single call fights the compiler
(circular inference: the context type depends on a value that's still being inferred). The fix is a
curried factory — fix `Context` first, infer the rest:

```ts
export function createMachine<Context = undefined>() {
  return function <const Def extends Definition<Context>>(definition: Def) {
    // ... returns a Machine typed with StateName<Def> / EventName<Def>
  }
}

// usage
const toggle = createMachine()({
  initial: 'off',
  states: { off: { on: { TOGGLE: 'on' } }, on: { on: { TOGGLE: 'off' } } },
})

toggle.send('TOGGLE') // ✅  argument type is 'TOGGLE'
toggle.send('NOPE') // ❌  compile error
```

`const Def` preserves the literal keys; the outer generic pins `Context` so guards and actions
receive a properly typed context.

## Prove the types in your tests

`@ts-expect-error` turns type safety into an assertion your typecheck enforces:

```ts
// @ts-expect-error 'NOPE' is not a valid event
toggle.send('NOPE')
```

If `send('NOPE')` ever stops being an error, `tsc` fails on the now-unused `@ts-expect-error`. Your
type guarantees become part of the test suite.
