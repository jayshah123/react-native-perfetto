# TypeScript Public API

Source of truth: `src/index.tsx`

This is the primary supported API for app developers.

## Core Types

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

## Functions

### `isPerfettoSdkAvailable(): boolean`

- Returns sync availability from native module.

### `getActiveSession(): TraceSession | null`

- Returns the current active default session, or `null` when no recording is active.
- Useful for “instrument from anywhere” call-sites where threading a session parameter is awkward.

### `beginSection(name, options?): TraceSection`

- First-class manual lifecycle API.
- Resolves target session from `options.session` first, then falls back to `getActiveSession()`.
- Returns a no-op section if no active session is available (dev warning).

### `endSection(section): void`

- Convenience helper that calls `section.end()`.

### `startRecording(options?: RecordingOptions): Promise<TraceSession>`

- Starts a new active session.
- Rejects if another session is already active.
- Normalizes defaults:
  - `bufferSizeKb`: `4096`
  - `durationMs`: `0`
  - `backend`: `'in-process'`
  - `filePath`: empty string (native resolves default path)

### `withRecording(fn, options?): Promise<{ result, stop }>`

- Convenience helper:
  1. starts recording
  2. runs `fn(session)`
  3. always attempts `session.stop()`
- If task throws and stop also throws, stop error is dev-warned and task error is rethrown.

### `withSection(session, name, fn, options?): Promise<T>`

- Calls `session.section(...)`, runs `fn`, then always calls `section.end()` in `finally`.

### `createWebViewTraceBridge(options?)`

- Creates a dedicated bridge for `react-native-webview`.
- Returns:
  - `injectedJavaScriptBeforeContentLoaded`
  - `injectedJavaScript`
  - `onMessage(event)` relay handler
  - `getWebViewProps()`
  - `dispose()`
- In-page script exposes `window.ReactNativePerfetto` with:
  - `section`
  - `event`
  - `counter`
  - `withSection`

Options:

- `session?`: explicit target `TraceSession` (falls back to active default session if omitted).
- `sourceId?`: source identifier for this bridge.
- `defaultCategory?`: fallback category when page calls omit category.
- `mode?`: currently supports `'js-relay'`. `'native-direct'` throws `ERR_WEBVIEW_MODE_UNSUPPORTED`.
- `maxPayloadBytes?`: upper bound for single WebView message payload.

### `parseWebViewTracePayload(rawData, options)`

- Host-agnostic parser for WebView trace messages.
- Validates prefix, payload size, JSON, schema, protocol version, and optional source id.
- Returns:
  - `{ ok: true, operation, payload }`
  - `{ ok: false, reason, payload?, error? }`

Related exports:

- `WEBVIEW_TRACE_PROTOCOL_VERSION`
- `DEFAULT_WEBVIEW_TRACE_MAX_PAYLOAD_BYTES`
- `WebViewWireOperation`
- `ParseWebViewTracePayloadOptions`
- `ParseWebViewTracePayloadResult`
- `ParseWebViewTracePayloadFailureReason`

## `TraceSession` Methods

### `isActive()`

- `true` until stop finalization executes.

### `stop()`

- Idempotent per session after success (returns cached stop result).
- If called on inactive session without cached result, throws `ERR_NO_ACTIVE_SESSION`.
- Any still-open sections are ended in LIFO order before native stop.

### `section(name, options?)`

- Starts a section immediately and returns `TraceSection`.
- Returns a no-op section when session is inactive (dev warning).
- Name fallback: `unnamed_section`.
- Category fallback: `react-native`.
- Args are normalized, filtered, key-sorted, and JSON serialized.
- With the Perfetto SDK bundled, slice names are `<category>:<name>` and args are emitted as typed debug annotations queryable via Perfetto SQL (`args` table / `extract_arg`). The flattened `|args=` suffix only remains on ATrace/signpost fallback paths, which cannot carry structured metadata.
- End order is strict LIFO to match native Perfetto/ATrace semantics.
- Out-of-order `section.end()` calls are ignored (dev warning) to avoid native stack desync.

### `event(name, options?)`

- Emits instant event if session is active.
- Name fallback: `unnamed_event`.

### `counter(name, value, options?)`

- Emits counter if session is active and `value` is finite.
- Name fallback: `counter`.

## Usage Examples

Instrument a user flow with sections, events, counters, and args:

```ts
import {
  startRecording,
  withSection,
} from 'react-native-perfetto';

const session = await startRecording();

await withSection(
  session,
  'checkout',
  async () => {
    await loadCart();

    session.event('cart-loaded', {
      category: 'shop.checkout',
      args: { item_count: 3, cached: true },
    });

    session.counter('cart.total', 129.99, {
      category: 'shop.checkout',
    });
  },
  {
    category: 'shop.checkout',
    args: { source: 'checkout-screen' },
  }
);

const { traceFilePath } = await session.stop();
```

With the Perfetto SDK bundled, the trace contains:

- Slice `shop.checkout:checkout` with `category = 'shop.checkout'` and
  debug annotations `debug.source = 'checkout-screen'`.
- Instant slice `shop.checkout:cart-loaded` with `debug.item_count = 3`
  (int64) and `debug.cached = true` (bool).
- Counter sample `129.99` on the counter track `shop.checkout:cart.total`.

Query example (Perfetto SQL):

```sql
SELECT s.name, a.key, a.display_value
FROM slice s JOIN args a USING (arg_set_id)
WHERE s.category = 'shop.checkout';
```

Manual lifecycle without helpers (strict LIFO):

```ts
import { beginSection, endSection } from 'react-native-perfetto';

const s1 = beginSection('render-pass', {
  category: 'ui',
  args: { frame: 12 },
});
const s2 = beginSection('layout', { category: 'ui' });
endSection(s2); // innermost first
endSection(s1);
```

## Error Codes

Main exported semantic error codes:

- `ERR_PERFETTO_UNAVAILABLE`
- `ERR_RECORDING_ALREADY_ACTIVE`
- `ERR_NO_ACTIVE_SESSION`
- `ERR_RECORDING_START_FAILED`
- `ERR_RECORDING_STOP_FAILED`
- `ERR_WEBVIEW_MODE_UNSUPPORTED`

Native-layer codes are normalized into the above where possible.

## Deprecated Compatibility Wrappers

These still route through session-first internals and emit dev warnings:

- `beginTraceSection(category, name)`
- `endTraceSection()`
- `instantTraceEvent(category, name, args?)`
- `setTraceCounter(name, value, options?)`
- `stopRecording()`
- `withTraceRecording(task, options?)`

Prefer `startRecording` + `TraceSession` + `withRecording`/`withSection` or first-class manual `beginSection`/`endSection`.
