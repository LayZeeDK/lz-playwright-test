# stryker-playwright-runner

> [!IMPORTANT]
> This repository is superseded by [muirjs/muir](https://github.com/muirjs/muir) and is archived. New work,
> issues and pull requests go to muir.

A StrykerJS test runner for Playwright Test. One plugin runs Playwright e2e tests and
Playwright component tests (`mount()`) as Stryker tests, with per-test coverage, and starts the
`webServer` once instead of once per mutant. A second plugin adds mutators for the parts of
JSX that Playwright tests look at: text, labels, handlers, conditional elements, links, and disabled,
hidden, role, and ARIA state attributes.

The answer to whether this works, the evidence, and the limits are in `docs/VERDICT.md`.

## Packages

- `packages/stryker-playwright-runner/README.md`: the runner's requirements, Stryker config, options,
  and the Playwright settings it replaces on every run.
- `packages/stryker-jsx-mutators/README.md`: the ten JSX mutators and how to turn them on.
- `packages/stryker-playwright-mutators/README.md`: the mutators for Playwright test code, their tiers and
  limits, and why Stryker's built-in mutators are off in test code.

### Storybook and msw

Five packages mutate Storybook story files and msw handlers under Stryker's Vitest runner. Start with the first
README: it describes the setup that the other four share.

- `packages/stryker-storybook/README.md`: the CSF ignorer, the stub ignorer, the `lz-storybook` reporter and the
  sandbox plugin, with the Vite plugins and the two Stryker configurations.
- `packages/storybook-mock-transformer/README.md`: the Vite plugins that keep definition-time spy stubs through
  Storybook's mock reset and reset module mock spies before each test.
- `packages/stryker-storybook-mutators/README.md`: `LzStorybookArgs`, the opt-in mutator for story data.
- `packages/stryker-storybook-test-mutators/README.md`: the mutators for play functions, their tiers, and why
  Stryker's built-in mutators are off in story test code.
- `packages/stryker-msw-mutators/README.md`: `LzMswResponse`, the mutator for msw responses, with any test runner.

These packages ship built JavaScript in `dist`. The workspace's own Stryker runs load the runner and the JSX
mutators from there, so build first (the Nx targets below do).

## Layout

- `packages/stryker-playwright-runner`: the runner, package `@layzee/stryker-playwright-runner`.
- `packages/stryker-jsx-mutators`: the JSX mutators, package `@layzee/stryker-jsx-mutators`.
- `packages/stryker-playwright-mutators`: the mutators for Playwright test code, package
  `@layzee/stryker-playwright-mutators`.
- `packages/stryker-mutator-install`: the internal code that both mutator packages use to put their mutators into
  Stryker, package `@layzee/stryker-mutator-install`.
- `packages/stryker-storybook`: the Stryker plugins for Storybook stories and their play functions, package
  `@layzee/stryker-storybook`.
- `packages/storybook-mock-transformer`: the Vite plugin that keeps Storybook's definition-time spy stubs through the
  default mock reset, package `@layzee/storybook-mock-transformer`.
- `packages/storybook-core`: the internal code that the Storybook packages share, such as the story file reader,
  package `@layzee/storybook-core`.
- `packages/stryker-storybook-mutators`: the mutators for Storybook story data, package
  `@layzee/stryker-storybook-mutators`.
- `packages/stryker-storybook-test-mutators`: the mutators for Storybook story test code, package
  `@layzee/stryker-storybook-test-mutators`.
- `packages/stryker-msw-mutators`: the mutators for the responses of msw request handlers, package
  `@layzee/stryker-msw-mutators`.
- `packages/<package>/stryker.config.mjs`: in each of the ten packages, a Stryker config that mutates the
  package's own source. `storybook-core`'s config also runs `stryker-storybook`'s tests, and mutates in place, since
  those tests import the package through `node_modules`. The runner's hooks' tests install the hooks under test on
  their own global, `__stryker_hook_test__`, named by `LZ_STRYKER_PLAYWRIGHT_HOOK_TEST_NAMESPACE`, so an
  instrumented copy of a hook keeps Stryker's `__stryker__`. The runner never sets that variable.
- `apps/demo-app` (Nx project `@layzee/demo-app`): the demo app and its Playwright component tests
  (`playwright.components.config.mts`).
- `apps/demo-app-e2e`: the demo app's Playwright e2e tests.
- `stryker.e2e.config.ts`, `stryker.ct.config.ts`: Stryker configs for the demo.
  `stryker.e2e.ui.config.ts` adds the JSX mutators to the e2e run.
- `stryker.base.ts`: the settings that all four Stryker configs share. The package configs share its reporters
  and ignore list.
- `stryker.package.ts`: `packageConfig(name, tests?, otherTests?)`, the shared body of the nine package
  `stryker.config.mjs` files. `tests` names the test files when only some can run against Stryker's instrumented
  sources; `otherTests` adds other packages' test files.
- `stryker.e2e.command.config.ts`: the demo baselines on Stryker's `command` runner, selected with
  `STRYKER_BASELINE=define` or `STRYKER_BASELINE=off`.
- `oss/`: the configs, patches, and scripts that copies of four open-source repos needed for a Stryker
  run. `oss/README.md` describes each copy.
- `tools/`: the scripts that the Rerun section of `docs/VERDICT.md` calls: the benchmarks, the Linux
  container run (`linux-run.sh`), and the demo on the packed tarballs (`packed-demo/`).
- `GLOSSARY-MAP.md`: the workspace's contexts, each with its glossary at `packages/<package>/GLOSSARY.md`, and how
  they relate.
- `docs/adr/`: the decisions that span contexts; the `docs/adr/` next to a context's glossary holds the decisions
  inside that context.
- `AGENTS.md` and `references/`: the instructions for coding agents.
- `docs/research/`: the research behind the design.
- `docs/filings.md`: drafts of upstream issues found while validating the runner, none filed.
- `docs/design/`: the design for the JSX mutators.
- `spikes/`: throwaway experiments behind that design.

## Type-check and test the runner

Run these from the repo root. The `test` target needs no browser; `test-browser` starts Chromium, so
install it first.

```sh
npm install
npx playwright install chromium
npx nx run-many -t typecheck build
npx nx run @layzee/stryker-playwright-runner:test
npx nx run @layzee/stryker-playwright-runner:test-browser
```

`test/browser/jsx-mutators.test.ts` runs the runner against a page instrumented with the JSX mutators
and checks that a Playwright test kills each mutator's mutant.

The JSX mutators' tests need no browser:

```sh
npx nx run @layzee/stryker-jsx-mutators:test
```

Neither do the Playwright mutators' tests nor the install code's. To check that a package's tests catch a change to
its source, run Stryker on it with the package's own config, where `<package>` is `stryker-jsx-mutators`,
`stryker-playwright-mutators`, `stryker-mutator-install`, `stryker-playwright-runner`, `stryker-storybook`,
`storybook-mock-transformer` or `storybook-core`:

```sh
npx nx run @layzee/stryker-playwright-mutators:test
npx nx run-many -t build
npx stryker run packages/<package>/stryker.config.mjs
```

Build first: one of the JSX mutators' tests starts a process that loads the install code from its `dist` folder, so
without a build Stryker's first test run fails. The configs' thresholds are 100, so the run exits 1 when a mutant survives. To mutate only a change, add
`--mutate "packages/<package>/src/<file>.ts:<startLine>-<endLine>"`. Each config runs the tests with
Stryker's `command` runner and `node --test --test-concurrency=1`. Run in parallel, each Stryker worker would start
test files on every core, and mutants would time out without being killed. For the same reason each config sets
`timeoutMS` to 30000: on a loaded machine, Stryker's default of 5000 let mutants that no test kills pass as Timeouts.

Set `LZ_NODE_TEST_RUNNER` to the `src/index.ts` of an `@layzee/stryker-node-test-runner` checkout to run any of the
nine configs with that runner instead, which runs only the tests that cover each mutant; the default `command`
runner reruns the whole suite for every mutant. The runner is not on npm, so the command runner stays the default.
An empty `LZ_NODE_TEST_RUNNER` counts as unset. Use it for `stryker-storybook`: its suite takes about 80 seconds
in one process, and the command runner would run all of it for every mutant.

With that runner, add `--incremental` while you work on a change. Stryker then keeps each package's results in
`reports/stryker-incremental/<package>.src.json` and reruns only the mutants whose code or covering tests changed,
also when `--mutate` names a part of the package: the other files' results stay in the file. Stryker cannot see
changes outside the mutated files and the tests themselves: modules under `test/support`, other source the code
imports, fixtures, a tsconfig, Stryker or the runner. An incremental run, `--force` included, also copies the
results outside its `--mutate` scope into the report and the score, so before you call a change done, run the
same command without `--incremental`. Leave `--incremental` out with the default `command` runner: it reports no
coverage per test, so Stryker reuses every result whose mutant did not change, even after a test changed.

The TypeScript checker resolves the JSX mutators' `@babel/core` from `packages/stryker-jsx-mutators/node_modules`.
Stryker links only real `node_modules` folders into its sandbox. A copy of this workspace whose package
`node_modules` were junctions stopped the checker with TS7016 on `@babel/core`, most likely for that reason. Run
Stryker from the main checkout.

To run Stryker on the demo app, use `npx nx run @layzee/demo-app-e2e:mutate-e2e`,
`npx nx run @layzee/demo-app-e2e:mutate-e2e-ui`, or `npx nx run @layzee/demo-app:mutate-ct`. Each
target builds both packages first, because Stryker loads them from their `dist` folders.
`stryker.e2e.command.config.ts` has no target: it loads neither package, so it needs no build, and it
runs once per `STRYKER_BASELINE` value. The Rerun section of `docs/VERDICT.md` lists the commands for
the measured rows, and `oss/README.md` gives the steps for the open-source copies.
