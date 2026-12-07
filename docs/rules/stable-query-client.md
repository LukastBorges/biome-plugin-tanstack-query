# `@tanstack/query/stable-query-client`

Makes sure that the `QueryClient` is stable.

- Upstream rule: [`@tanstack/query/stable-query-client`](https://tanstack.com/query/latest/docs/eslint/stable-query-client)
- Plugin file: [`rules/stable-query-client.grit`](../../rules/stable-query-client.grit)
- Included in presets: `index.grit` (recommended), `recommended-strict.grit`

## Rule details

The `QueryClient` holds the `QueryCache`, so an application should create one
instance for its whole lifetime, **not** a new instance on every render. A
client created in the body of a component or custom hook is thrown away (with
its whole cache) every time that component renders.

> Exception: creating a client inside an **async** function component (a React
> Server Component) is fine, because it only runs once per request.

A client counts as "created on every render" when the **closest** function
around the `new QueryClient(...)` expression is a component or a hook, wherever
the expression sits in it: a variable initializer, a JSX prop, a hook argument,
a `return`.

The diagnostic is reported on the `new QueryClient(...)` expression, with the
upstream message:

```
@tanstack/query/stable-query-client: QueryClient is not stable. It should be either extracted from the component or wrapped in React.useState. See https://tkdodo.eu/blog/react-query-fa-qs#2-the-queryclient-is-not-stable
```

(Upstream puts the "See ..." link on a second line. In Biome 2.5.15 a `\n`
escape in a plugin message corrupts the rest of the string (every following
`t` becomes a tab, so `https` turns into `h\t\tps`), and a literal line break
does not compile, so this port keeps the message on one line.)

Examples of **incorrect** code for this rule:

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'

function App() {
  const queryClient = new QueryClient()
  //                  ^^^^^^^^^^^^^^^^^ reported here
  return (
    <QueryClientProvider client={queryClient}>
      <Home />
    </QueryClientProvider>
  )
}

export function useQueryClientSetup() {
  const client = new QueryClient({ defaultOptions: { queries: { retry: false } } })
  return client
}

const Root = () => <QueryClientProvider client={new QueryClient()} />
//                                              ^^^^^^^^^^^^^^^^^ reported here

const useClient = () => new QueryClient()
```

Examples of **correct** code for this rule:

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { useState } from 'react'

function App() {
  const [queryClient] = useState(() => new QueryClient())
  return (
    <QueryClientProvider client={queryClient}>
      <Home />
    </QueryClientProvider>
  )
}
```

```tsx
const queryClient = new QueryClient()

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Home />
    </QueryClientProvider>
  )
}
```

```tsx
async function App() {
  const queryClient = new QueryClient()
  await queryClient.prefetchQuery(options)
}
```

## Coverage vs. upstream

**Status: partial** (deliberately narrower than upstream; every case this port
reports is also reported by upstream, with one technicality: upstream records
imports as it walks the file, so it misses a component that appears *above*
the `import { QueryClient }` line, while this port reports it, as imports are
hoisted).

Mirrors `@tanstack/eslint-plugin-query` 5.108, which changed this rule: it now
looks at the *closest* function instead of the outermost one, names arrow
functions after their variable, and reports `new QueryClient()` anywhere in the
component, not only as a variable initializer.

What is detected, exactly like upstream:

- `new QueryClient(...)` (also `new QueryClient` without parentheses) anywhere
  in the component's own code: a variable initializer (any binding pattern,
  every declarator of a multi-declarator statement, any number of parentheses),
  an assignment, a JSX prop, a hook argument (`useRef(new QueryClient())`), a
  `return`, a conditional, a TS wrapper (`as`, `satisfies`, `!`), a default
  parameter value, a class field initializer of a class declared in the
  component.
- Only when the file imports a **value** binding named `QueryClient` from
  exactly `@tanstack/react-query` (`import { QueryClient } ...`,
  `import Def, { QueryClient } ...`, `import { Other as QueryClient } ...`).
  `import type { QueryClient }`, default and namespace imports, other packages
  (`@tanstack/solid-query`, `@tanstack/vue-query`, `@tanstack/query-core`,
  `react-query` v3, `other-library`, deep imports such as
  `@tanstack/react-query/build/modern`), CommonJS `require` and files without
  the import are never reported, as upstream. (`import { type QueryClient }`
  is not reported either; upstream would report it, but `new` on a type-only
  import does not compile anyway.)
- Only when the **closest** enclosing function is a component or a hook, and
  is **not async**. Its name is the variable it initializes
  (`const App = () => {}`, `const useClient = function () {}`, also typed or
  exported), or else its own name (`function App() {}`,
  `export default function App() {}`, `memo(function App() {})`). When both
  exist the variable wins: `const lower = function Upper() {}` is not a
  component. Names starting with an upper-case letter are components; see
  below for hooks.
- Functions without a name are never components: callbacks and HOC arguments
  (`memo(() => {})`, `describe('...', () => {})`), `export default () => {}`,
  functions assigned to something else than a variable declaration
  (`App = () => {}`), class and object methods.
- A client created in a **nested function** of the component (a lazy
  `useState(() => { ... })` initializer, `useMemo`, an effect, an event
  handler, a helper such as `function makeClient() {}`) is not reported: the
  closest function is the nested one. A component nested in a non-component
  function (a test wrapper such as `function createWrapper() { return function
  Wrapper() { ... } }`) *is* reported.
- Generators are not async, so `function* Gen()` is reported, as upstream.
- Blocks inside the component (`if`, loops, `try`) do not matter: the client is
  still created on every render that reaches it.

Known differences (all are **false negatives** compared with upstream, chosen
to avoid false positives):

- **Hook names follow React's convention.** Upstream accepts any name matching
  `/^(use|[A-Z])/`, so `function user()` or `function useless()` count as hooks.
  This port requires `use` alone or `use` followed by an upper-case letter or a
  digit (`useClient`, `use2`). Component names (`/^[A-Z]/`) are unchanged.

  ```tsx
  function username() {
    const c = new QueryClient() // not reported (upstream reports it)
  }
  ```

- **A component that declares its own `QueryClient` binding is skipped.**
  Upstream has no scope check and reports `new QueryClient()` even when
  `QueryClient` is a parameter or a local variable, function or class of the
  component. This port skips the whole component as soon as a binding named
  `QueryClient` appears anywhere inside it (also in a nested function that does
  not enclose the `new` expression, which is a false negative). Destructuring
  that renames (`{ QueryClient: Other }`) binds `Other` and does not count.

  ```tsx
  import { QueryClient } from '@tanstack/react-query'

  function App({ QueryClient }: Props) {
    const client = new QueryClient() // not reported (upstream reports it)
  }
  ```

- **Only one level of parentheses** around a function assigned to a variable is
  recognized: `const App = (() => {})` is a component, `const App = ((() =>
  {}))` is not (upstream accepts both). Biome's formatter removes such
  parentheses anyway.

Shared with upstream (no scope or type information in either):

- **The flip side of "closest function"**: a helper defined in the component
  and called on every render is not reported.

  ```tsx
  function App() {
    function makeClient() {
      return new QueryClient() // not reported (nor upstream)
    }
    const client = makeClient()
  }
  ```

- **Aliases and namespaces are not followed.** `new RQ.QueryClient()` (namespace
  import) and `new Client()` after `import { QueryClient as Client }` are not
  reported.
- **Synchronous React Server Components are reported.** Only `async`
  components are recognized as server components. A non-async server component
  (Next.js App Router files without `'use client'`) runs once per request, so a
  client created there is fine, but neither upstream nor this port can tell it
  apart from a client component. Suppress it, or make the component `async`.
- **Wrapped components are not named.** `const App = memo(() => {})` and
  `const App = (() => {}) as FC` are not recognized: the function is not the
  variable's direct initializer.

## Fixes

None: the rule is report-only, so neither `biome lint --write` nor
`biome lint --write --unsafe` changes anything.

Upstream autofixes a declaration to

```diff
-  const queryClient = new QueryClient(options)
+  const [queryClient] = React.useState(() => new QueryClient(options))
```

(nothing for destructuring patterns, or for a client that is not a variable
initializer). This port does not ship that rewrite:

- it assumes `React` is in scope as a value, which is often false with the
  automatic JSX runtime, so the fixed code would throw a `ReferenceError`;
- it adds a hook call wherever the declaration is, including after an early
  `return` or inside an `if`, which breaks the rules of hooks;
- it drops a type annotation on the binding (`const c: MyClient = ...`);
- in Biome 2.5.15 every rewrite of a plugin file is merged into the fix of the
  first diagnostic of that plugin in the file. A rewrite marked
  `fix_kind="unsafe"` is therefore applied by plain `--write` when it is merged
  into a safe fix of another rule of the `index.grit` preset, and it is also
  applied to declarations that carry a `biome-ignore` comment. Both were
  reproduced with Biome 2.5.15.

Apply the upstream transformation by hand: move the client to module scope, or
use `const [queryClient] = useState(() => new QueryClient())` at the top of the
component.

## Suppressing

Put the comment on the line before the `new QueryClient(...)` expression.
When the declaration spans several lines, that is the line before `new`, not
the line before `const`:

```tsx
const queryClient =
  // biome-ignore lint/plugin/stable-query-client: rendered once, by design
  new QueryClient({ defaultOptions })
```

Standalone plugin (`rules/stable-query-client.grit` in `biome.json`):

```tsx
function App() {
  // biome-ignore lint/plugin/stable-query-client: this component is rendered once, by design
  const queryClient = new QueryClient()
}
```

Preset (`rules/index.grit` or `rules/recommended-strict.grit`): the category is
named after the plugin file, so this suppresses **every** rule of the preset on
that line:

```tsx
function App() {
  // biome-ignore lint/plugin/index: this component is rendered once, by design
  const queryClient = new QueryClient()
}
```

`// biome-ignore lint/plugin: <reason>` suppresses all plugins and works with
either setup.

## Severity

`error`, as in upstream's `recommended` and `recommended-strict` configs.

## Performance

The rule anchors on `new QueryClient` expressions, which are rare, and checks
the cheap, local parts first (closest enclosing function, its name) before
looking at the module's imports. The shadowing check
walks the component only when its text mentions `QueryClient` as a whole word
at least twice; most components mention it once (`new QueryClient()`) and
skip it.

Measured with Biome 2.5.15 (CPU time, whole `biome lint` run, this plugin
only):

| File | Time |
| --- | --- |
| 3,000 lines, 150 components, no violation | 0.26 s |
| 3,000 lines, 150 components, 2 violations | 0.49 s |
| 3,000 lines, 150 components, 15 violations | 1.2 s |
| 600 lines, 5 large components, each a violation with a `QueryClient` type annotation (shadowing walk runs) | 0.8 s |
| 600 lines, 150 tiny components, each a violation (contrived) | 2.5 s |

Each reported violation costs a few milliseconds plus a share that grows with
the file size, so the cost only shows in files with many violations.

The 5.108 sync (closest function, arrow components, any position) did not
change this: on Biome 2.6.4, a 3,000-line file with 150 components runs in the
same time with the previous and the current rule (0.06 s CPU, with 0, 2 or 15
violations).
