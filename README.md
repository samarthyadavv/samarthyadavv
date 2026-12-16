<h1>
<picture>
  <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/samarthyadavv/samarthyadavv/main/assets/macropad-mobile.svg" />
  <img src="./assets/macropad.svg" width="100%" alt="Samarth Yadav, Full-Stack / Platform Engineer in Mumbai. React, TypeScript, Go and Python." />
</picture>
</h1>

I’m **Samarth Yadav**, a full-stack and platform engineer in Mumbai. I build developer tools in Go and web applications with React, TypeScript and Python. At [ProjectBoard](https://projectboard.world/), I worked on classroom permissions and student notifications across the Go API and Vue UI.

**Open to remote full-stack and platform roles** · [LinkedIn](https://www.linkedin.com/in/thesamarthyadav/) · [Merged pull requests](https://github.com/search?q=author%3Asamarthyadavv+is%3Apr+is%3Amerged+is%3Apublic&type=pullrequests) · [Gauge demo](https://samarth-gauge-demo.netlify.app/)

## Selected open-source contributions

| Project | What changed |
| --- | --- |
| Telegraf | [Kept HTTP 200 visible when the response body times out](https://github.com/influxdata/telegraf/pull/20262) |
| Telegraf | [Added unordered MongoDB writes](https://github.com/influxdata/telegraf/pull/20255) so one duplicate key needn’t stop the batch |
| Telegraf | [Generated the CLI reference from the application](https://github.com/influxdata/telegraf/pull/20211) |
| ttt | Built [ghost text rendering in Go](https://github.com/eugenioenko/ttt/pull/1687) and [Ollama completions in Lua](https://github.com/eugenioenko/ttt/pull/1877) |
| AgentBus | [Redacted private keys from truncated error logs](https://github.com/StaysUp/agentbus/pull/229) |

## Full-stack projects and platform work

**[Relay](https://github.com/samarthyadavv/relay)** · A Go job queue with SQLite persistence and a React dashboard. If a worker crashes, another worker can reclaim the job after 15 seconds. The [restart test](https://github.com/samarthyadavv/relay/blob/main/main_test.go) checks that a late reply from the original worker can’t overwrite the new result.

**[Gauge AI](https://github.com/samarthyadavv/gauge-ai)** · Compare two model runs and see which prompts went from passing to failing. The [FastAPI endpoint](https://github.com/samarthyadavv/gauge-ai/blob/bf1635f2254305080a4b1846a39c5fafb35bf8d3/backend/app/main.py#L451-L482) checks that both runs used the same dataset before showing the outputs side by side. [Live demo](https://samarth-gauge-demo.netlify.app/) · [25-second walkthrough](https://github.com/samarthyadavv/gauge-ai/blob/main/docs/demo.mp4)

**[Sentinel](https://github.com/samarthyadavv/sentinel)** · Ask a question and expand the citation to check the source passage. The [PostgreSQL query](https://github.com/samarthyadavv/sentinel/blob/82bc3b09726774a1535a2ff644ed068ddeb43093/backend/app/main.py#L441-L459) checks workspace ownership on both the passage and its parent document before ranking results. [25-second walkthrough](https://github.com/samarthyadavv/sentinel/blob/main/docs/demo.mp4)

## Engineering notes

### What did the database actually write?

These are the last two assertions in my [MongoDB integration test for Telegraf](https://github.com/influxdata/telegraf/pull/20255/files). Both pass.

```go
require.True(t, mongo.IsDuplicateKeyError(err), "got %v", err)
require.NoError(t, collection.FindOne(ctx, bson.M{"_id": "valid"}).Err())
```

The first document in the batch has a duplicate key. The second is valid. By default, MongoDB stops at the first error. I added `write_batch_unordered` so operators can let MongoDB attempt the remaining writes while Telegraf still reports the error.

That distinction matters on retry. **A failed batch can contain successful writes.** Checking the returned error alone would miss half the behavior.

<details>
<summary><strong>Another case in Telegraf · HTTP 200 and a timeout in the same metric</strong></summary>

A server can send `200 OK`, flush a few bytes and stall. If the monitor records only the status code, the endpoint looks healthy. If it records only the timeout, you lose the fact that the server responded.

I changed the HTTP input to keep `http_response_code=200` alongside `result=timeout`. The test server flushes a partial body and waits for request cancellation. The test runs with and without response matching enabled.

[Read TestBodyReadTimeout and the fix →](https://github.com/influxdata/telegraf/pull/20262/files)

</details>

<img src="./assets/signal.svg" width="100%" alt="" />

### Where does a suggestion live before you accept it?

In [ttt](https://github.com/eugenioenko/ttt), I split inline completion between the editor and a plugin. The editor knows how to draw a suggestion. Only the plugin knows there’s a language model involved.

**Go · [Editor rendering](https://github.com/eugenioenko/ttt/pull/1687/files)**  
Ghost text takes up screen space without adding characters to the file. I added tests for wide characters at the pane edge, indentation guides and what happens when an edit moves or invalidates a suggestion.

**Lua · [Inline Suggestions](https://github.com/samarthyadavv/ttt-inline-suggestions)**  
The plugin sends up to 2 KiB before the cursor and 1 KiB after it to a local Ollama instance, with one request in flight at a time. Press <kbd>Tab</kbd> to accept the suggestion as one undoable edit or <kbd>Esc</kbd> to dismiss it.

#### Two cursors, one undo

The status bar could show two cursors while Paste changed text at only the primary one. I made the editor give each cursor one clipboard line when the counts match. It merges overlapping selections and applies edits from the bottom up so an insertion can’t shift the next target. The whole paste goes onto the undo stack as one edit.

<a href="https://github.com/eugenioenko/ttt/blob/e83e9fc22a30ba9b652227ca6b4f6d4363f80237/internal/ui/editor_widget_multicursor_clipboard_test.go#L171-L219">
<picture>
  <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/samarthyadavv/samarthyadavv/main/assets/clipboard-mobile.svg" />
  <img src="./assets/clipboard.svg" width="100%" alt="Two cursors in the ttt editor: pasting Q and R turns abc and xyz into aQbc and xRyz. One undo restores abc and xyz." />
</picture>
</a>

[Clipboard implementation](https://github.com/eugenioenko/ttt/pull/1095/files) · [Go regression tests](https://github.com/eugenioenko/ttt/blob/e83e9fc22a30ba9b652227ca6b4f6d4363f80237/internal/ui/editor_widget_multicursor_clipboard_test.go#L171-L219)

### When a log starts halfway through a private key

AgentBus keeps the tail of a failed tool’s stderr. By the time the redactor sees it, the opening line of a PEM private key may already be gone.

I tested both cuts. When the closing marker survives, the redactor can keep the diagnostic that follows it. When only the opening marker survives, it hides everything through the end of the text. That can cost us a useful error message, but guessing where the key ends risks logging part of it.

[Read the redaction patch and error-tail tests →](https://github.com/StaysUp/agentbus/pull/229/files)
