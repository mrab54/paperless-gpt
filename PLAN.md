# Plan: Add Token Usage Logging for LLM OCR Provider

## Context
When using `OCR_PROVIDER=llm` with Google Gemini (via `googleai` provider), the API response contains token usage metadata (`UsageMetadata` with `PromptTokenCount`, `CandidatesTokenCount`, `TotalTokenCount`), but both `GoogleAIProvider` implementations in this project discard it. The `GenerationInfo` field is returned as `nil`, so the existing token logging at `llm_provider.go:195` and the token count extraction at lines 169-175 have no data to work with. Other langchaingo providers (e.g., OpenAI) populate `GenerationInfo` with `TotalTokens`, `PromptTokens`, `CompletionTokens`, etc.

There are **two** `GoogleAIProvider` implementations that need fixing:
1. `ocr/google_ai_client.go` — used for OCR vision processing
2. `app_llm_googleai.go` — used for non-OCR LLM tasks (tagging, classification, titling)

## Changes

### 1. Populate `GenerationInfo` in OCR GoogleAIProvider
**File:** `ocr/google_ai_client.go`

In `GenerateContent()` (line ~185), extract token usage from `resp.UsageMetadata` and populate the `GenerationInfo` map on the `ContentChoice`:

```go
genInfo := map[string]any{}
if resp.UsageMetadata != nil {
    genInfo["PromptTokens"] = int(resp.UsageMetadata.PromptTokenCount)
    genInfo["CompletionTokens"] = int(resp.UsageMetadata.CandidatesTokenCount)
    genInfo["TotalTokens"] = int(resp.UsageMetadata.TotalTokenCount)
}

return &llms.ContentResponse{
    Choices: []*llms.ContentChoice{
        {
            Content:        sb.String(),
            GenerationInfo: genInfo,
        },
    },
}, nil
```

Uses the same key names (`TotalTokens`, `PromptTokens`, `CompletionTokens`) as the OpenAI langchaingo provider, ensuring compatibility with the existing token count extraction in `llm_provider.go:171-174`. The `int64` → `int` cast is safe (token counts won't overflow) and matches what the consumer expects at `llm_provider.go:172`.

### 2. Populate `GenerationInfo` in non-OCR GoogleAIProvider
**File:** `app_llm_googleai.go`

Same change in `GenerateContent()` (line ~92). This method currently delegates to `GenerateText()` which discards the raw response. Refactor to call `p.client.Models.GenerateContent(...)` directly (like the OCR version does) so we have access to `resp.UsageMetadata`, then populate `GenerationInfo` the same way.

### 3. No other changes needed downstream
The existing code already:
- Extracts `TotalTokens` from `GenerationInfo` at `llm_provider.go:170-175`
- Logs all `GenerationInfo` fields at INFO level at `llm_provider.go:195` via `WithFields(completion.Choices[0].GenerationInfo)`
- Stores `GenerationInfo` as JSON in the SQLite database per page (`local_db.go:31`)
- Exposes it via the HTTP API (`app_http_handlers.go:350`)

Once both providers populate `GenerationInfo`, token usage will automatically appear in logs, the database, and the API.

## Verification
1. Build: `go build ./...`
2. Run tests: `go test ./ocr/... && go test ./...`
3. With a live Gemini API key, run with `LOG_LEVEL=debug` and confirm log lines like:
   ```
   level=info msg="Successfully processed image" PromptTokens=1234 CompletionTokens=567 TotalTokens=1801 content_length=...
   ```
