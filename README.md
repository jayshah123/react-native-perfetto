# react-native-perfetto

Perfetto-first tracing for React Native apps with a typed JS/TS API, dual-architecture native bridges, and a shared C++ core.

## What this library provides

- Session-based tracing API for safe lifecycle management.
- `withRecording` and `withSection` helpers that enforce `try/finally` semantics.
- First-class manual section lifecycle via `beginSection(...)` / `endSection(...)`.
- Flat scalar args support for events/counters/sections, emitted as typed Perfetto debug annotations (queryable via `args`/`extract_arg` in Perfetto SQL) with real per-event categories.
- Dual-architecture bridge support for Android/iOS: TurboModule (New Architecture) and legacy NativeModule bridge (Old Architecture).
- Compatibility wrappers for the previous global API.

## Installation

```sh
npm install react-native-perfetto
```

or

```sh
yarn add react-native-perfetto
```

Then install iOS pods in your app:

```sh
cd ios
bundle exec pod install
```

## vNext API (recommended)

### Types

```ts
type TraceBackend = 'in-process' | 'system';
type TraceArg = string | number | boolean | null;
type TraceArgs = Record<string, TraceArg>;

interface RecordingOptions {
  filePath?: string;
  bufferSizeKb?: number;
  durationMs?: number;
  backend?: TraceBackend;
}

interface EventOptions {
  category?: string;
  args?: TraceArgs;
}

interface CounterOptions {
  category?: string;
  args?: TraceArgs;
}

interface StopResult {
  traceFilePath: string;
  bytesWritten?: number;
}

interface TraceSection {
  end(): void;
}

interface TraceSession {
  isActive(): boolean;
  stop(): Promise<StopResult>;
  section(name: string, options?: EventOptions): TraceSection;
  event(name: string, options?: EventOptions): void;
  counter(name: string, value: number, options?: CounterOptions): void;
}

interface BeginSectionOptions extends EventOptions {
  session?: TraceSession;
}
```

### Entry points

- `isPerfettoSdkAvailable(): boolean`
- `getActiveSession(): TraceSession | null`
- `startRecording(options?): Promise<TraceSession>`
- `beginSection(name, options?)`
- `endSection(section)`
- `withRecording(fn, options?)`
- `withSection(session, name, fn, options?)`
- `createWebViewTraceBridge(options?)`

## Choose Your Integration Path

### Path A: React Native instrumentation only

Use this when all traced code runs in the React Native app runtime.

- Start here: section lifecycle APIs in this README under `Usage patterns` (examples 1-3).
- Primary API docs: `docs/ts-api.md`.
- Example app controls:
  - `runWithRecordingDemoButton`
  - `runOneSecondBusyLoopButton`
- Verification flow:
  - `yarn maestro:test:capture-busy-loop-1s`
  - `yarn playwright:test:verify-busy-loop-1s`

### Path B: React Native + WebView instrumentation

Use this when you need traces from `react-native-webview` JavaScript to feed the same trace session.

- Start here: `createWebViewTraceBridge(options?)` in this README (usage pattern 5).
- Full integration sample: `docs/webview-tracing-api.md`.
- Wire protocol details: `docs/webview-wire-protocol.md`.
- Example app control:
  - `runWebViewTracingDemoButton`
- Verification flow:
  - `yarn maestro:test:capture-webview-trace`
  - `yarn playwright:test:verify-webview-trace`

### Path C: Non-React-Native host + WebView protocol reuse

Use this when the host app is not RN but you still want compatible WebView message parsing.

- Reuse parser/types:
  - `parseWebViewTracePayload(...)`
  - `WebViewWireOperation`
- Docs:
  - `docs/webview-wire-protocol.md`
  - `docs/webview-tracing-api.md` (`Non-RN Reuse` section)

## Usage patterns

### 1) Manual `try/finally` section lifecycle

```ts
import { startRecording } from 'react-native-perfetto';

const session = await startRecording({ backend: 'in-process' });

const section = session.section('checkout-render', {
  category: 'checkout',
  args: { step: 'render', items: 3 },
});

try {
  // work
  session.event('checkout-render-done', {
    category: 'checkout',
    args: { status: 'ok' },
  });
  session.counter('checkout.items', 3, { category: 'checkout' });
} finally {
  section.end();
}

const stop = await session.stop();
console.log(stop.traceFilePath);
```

### 2) Helper-driven `try/finally`

```ts
import { startRecording, withSection } from 'react-native-perfetto';

const session = await startRecording();

try {
  await withSection(
    session,
    'api-fetch',
    async () => {
      // work
    },
    {
      category: 'network',
      args: { route: '/products' },
    }
  );
} finally {
  await session.stop();
}
```

### 3) Full helper lifecycle

```ts
import { withRecording, withSection } from 'react-native-perfetto';

const { result, stop } = await withRecording(async (session) => {
  return withSection(session, 'critical-path', async () => {
    return 'done';
  });
});

console.log(result, stop.traceFilePath);
```

### 4) Manual lifecycle from anywhere (active-session fallback)

```ts
import { beginSection, endSection, getActiveSession } from 'react-native-perfetto';

const activeSession = getActiveSession();
if (activeSession) {
  activeSession.event('checkout-started', { category: 'checkout' });
}

const section = beginSection('checkout-db-write', {
  category: 'checkout',
});

try {
  // work across callbacks / boundaries
} finally {
  endSection(section);
}
```

`beginSection(...)` prefers `options.session` and falls back to the active default session. Section ends are strict LIFO (matching native Perfetto/ATrace semantics), and out-of-order ends are ignored with a dev warning to preserve stack correctness.

### 5) WebView tracing (`react-native-webview`)

```tsx
import React, { useMemo } from 'react';
import { WebView } from 'react-native-webview';
import { createWebViewTraceBridge, startRecording } from 'react-native-perfetto';

const session = await startRecording();
const bridge = createWebViewTraceBridge({
  session,
  sourceId: 'checkout-webview',
  mode: 'js-relay',
});

<WebView source={{ uri: 'https://example.com' }} {...bridge.getWebViewProps()} />;
```

Inside page JS:

```js
window.ReactNativePerfetto.withSection('checkout-render', () => {
  window.ReactNativePerfetto.event('checkout-ready', {
    category: 'checkout',
    args: { step: 'render' },
  });
});
```

Host-agnostic protocol details and parser contract:

- `docs/webview-wire-protocol.md`

## Compatibility wrappers (deprecated)

The previous global API is still available as thin wrappers and emits a dev-only deprecation warning:

- `beginTraceSection(category, name)`
- `endTraceSection()`
- `instantTraceEvent(category, name, args?)`
- `setTraceCounter(name, value, options?)`
- `stopRecording()`
- `withTraceRecording(task, options?)`

Prefer `TraceSession` + `withSection`/`withRecording` or first-class manual `beginSection`/`endSection` for new code.

## Error codes

Promise failures use coded errors where possible:

- `ERR_PERFETTO_UNAVAILABLE`
- `ERR_RECORDING_ALREADY_ACTIVE`
- `ERR_NO_ACTIVE_SESSION`
- `ERR_RECORDING_START_FAILED`
- `ERR_RECORDING_STOP_FAILED`

## Enabling full Perfetto recording

Recording requires vendored Perfetto SDK files:

- `cpp/third_party/perfetto/sdk/perfetto.h`
- `cpp/third_party/perfetto/sdk/perfetto.cc`

Helper command:

```sh
yarn vendor:perfetto-sdk
```

Without SDK files, instrumentation APIs still work, but recording start/stop will fail with a descriptive error.

## Running the example app

```sh
yarn
yarn example start
```

Then:

```sh
yarn example android
# or
yarn example ios
```

## Running the legacy example app (RN 0.75, old architecture)

```sh
yarn
yarn example:legacy start
```

Then:

```sh
yarn example:legacy android
# or
yarn example:legacy ios
```

## Maestro E2E

The repository includes a basic Maestro flow that validates trace capture in the example app.
For a complete end-to-end process with diagrams (including release-build caveats), see `docs/testing-and-verification.md`.

Preconditions:

1. Perfetto SDK files are vendored (`yarn vendor:perfetto-sdk`).
2. An emulator/simulator is running.
3. The target app is installed and open on device:
   - `perfetto.example` (main example app)
   - `com.perfettolegacyexample` (legacy RN 0.75 app)

Install Maestro CLI:

```sh
yarn maestro:install
```

Run capture flow:

```sh
yarn maestro:test:capture-trace
# legacy RN 0.75 app
yarn maestro:test:capture-trace:legacy
# or WebView bridge scenario
yarn maestro:test:capture-webview-trace
```

Flow files:

- `/.maestro/capture-trace.yaml`
- `/.maestro/capture-trace-legacy.yaml`
- `/.maestro/capture-webview-trace.yaml`

Android Maestro scripts use `MAESTRO_PLATFORM=android` and auto-select a single connected ADB device to avoid interactive device prompts.

Run the dedicated 1s busy-loop capture flow:

```sh
yarn maestro:test:capture-busy-loop-1s
```

The flow file is `/.maestro/capture-busy-loop-1s.yaml`.

Pull the latest Android trace from app cache into `output/playwright/`:

```sh
yarn trace:pull:android
```

Pull the latest iOS simulator trace into `output/playwright/`:

```sh
yarn trace:pull:ios
```

Verify captured begin/end sections via Playwright + Perfetto SQL (defaults to
`withRecording-demo` and latest local trace in `output/playwright/`):

```sh
yarn playwright:test:verify-trace
```

Run verification with visible browser UI:

```sh
yarn playwright:test:verify-trace -- --headed
```

Keep the browser open after verification (for inspection):

```sh
yarn playwright:test:verify-trace -- --headed --keep-open
```

Run capture + pull + verification in one command (opens browser UI during verify):

```sh
yarn maestro:test:capture-and-verify-trace
```

Verify custom section substrings:

```sh
yarn playwright:test:verify-trace -- --event withRecording-demo --event manual-synthetic-work
```

Verify the 1s busy-loop slice duration (expects `busy-loop-1s` max duration
between 900ms and 1500ms):

```sh
yarn playwright:test:verify-busy-loop-1s
```

Browser-free verification is also available via `trace_processor` SQL
directly on the trace file (fetch the tool once, then verify):

```sh
yarn trace-processor:fetch
yarn sql:test:verify-trace           # slice + debug-annotation checks
yarn sql:test:verify-busy-loop-1s    # adds duration bounds
yarn sql:test:verify-webview-trace   # WebView bridge flow
```

`scripts/verify-trace-sql.py` accepts `--event <substring>` (repeatable),
`--arg <key=value>` (required debug annotation), `--category <name>`,
`--counter <name-substring=value>`, and `--min-dur-ms`/`--max-dur-ms`.

Run 1s busy-loop capture + pull + duration verification in one command:

```sh
yarn maestro:test:capture-and-verify-busy-loop-1s
```

Run the iOS simulator variant:

```sh
yarn maestro:test:capture-and-verify-busy-loop-1s:ios
```

## Viewing and querying traces

Open traces in Perfetto UI:

- <https://ui.perfetto.dev>

The UI's **Query (SQL)** page lets you run Perfetto SQL directly on a loaded
trace. You can also query a trace file from the CLI with `trace_processor`
(install once with `yarn trace-processor:fetch`):

```sh
.tools/trace_processor <trace-file>
```

### Trace shape with the bundled SDK

When the Perfetto SDK is bundled, slices and counters carry structured data
(see "Trace Payload Semantics" in `docs/cpp-public-api.md` for full details):

- Slice name is `<category>:<name>` and `slice.category` is your category.
- `args` are emitted as typed debug annotations — keys appear in the `args`
  table as `debug.<key>`.
- Nested sections have real `depth` values.
- Counters live on a `counter_track` named `<category>:<name>`.

Example queries against an example-app trace (category
`react-native.example`):

Slices by category:

```sql
SELECT name, category, depth, dur / 1e6 AS dur_ms
FROM slice
WHERE category = 'react-native.example'
ORDER BY ts;
```

All args on a slice:

```sql
SELECT s.name, a.key, a.display_value
FROM slice s JOIN args a USING (arg_set_id)
WHERE s.name = 'react-native.example:busy-loop-1s';
```

Extract a single arg value:

```sql
SELECT name,
       extract_arg(arg_set_id, 'debug.source') AS source,
       dur / 1e6 AS dur_ms
FROM slice
WHERE name LIKE 'react-native.example:%';
```

Counter samples:

```sql
SELECT t.name, c.ts, c.value
FROM counter c JOIN counter_track t ON c.track_id = t.id
WHERE t.name LIKE 'react-native.example:%'
ORDER BY c.ts;
```

### Behavior change: structured trace payloads

On SDK builds the trace payload format changed:

- Slice names no longer embed `|args=<json>` — queries or dashboards that
  matched on that suffix must use the `args` table / `extract_arg` instead.
- `slice.category` is now the caller's category; previously every event was
  emitted under the fixed `react-native.native` category.
- Sections now nest on the thread track (real `depth`); previously each
  section was emitted on its own track.
- Counters are now one stable `counter_track` per `<category>:<name>` with
  double values; previously args were part of the track/slice name and values
  were rounded to `int64`.
- Counter args are not emitted as annotations on the SDK path
  (`TRACE_COUNTER` has no annotation slot).
- ATrace / `os_signpost` fallback output is unchanged (still the flattened
  `<category>:<name>|args=<json>` string).

## Development

```sh
yarn test
yarn typecheck
yarn lint
yarn prepare
```

The unit test command runs:

- TypeScript protocol/parser tests under `tests/ts/` via Node's built-in test runner.
- Host C++ tracer tests under `cpp/tests/` via `scripts/test-cpp.sh`.

## API Documentation

- Cross-layer overview (TS -> Android -> C++): `docs/public-api-overview.md`
- TypeScript public API: `docs/ts-api.md`
- Android TurboModule + JNI API: `docs/android-api.md`
- C++ module public API: `docs/cpp-public-api.md`
- WebView tracing API: `docs/webview-tracing-api.md`
- WebView wire protocol: `docs/webview-wire-protocol.md`
- Direct native C API plan: `docs/direct-cpp-api-exposure-plan.md`

## References

- React Native Turbo Native Modules: <https://reactnative.dev/docs/turbo-native-modules-introduction>
- React Native C++ Turbo Modules: <https://reactnative.dev/docs/the-new-architecture/pure-cxx-modules>
- Perfetto tracing SDK: <https://perfetto.dev/docs/instrumentation/tracing-sdk>
- Perfetto track events: <https://perfetto.dev/docs/instrumentation/track-events>

## License

MIT
