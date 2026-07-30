# OmniRoute + OpenCode — Setup Guide

An unofficial, practical guide to connecting [OmniRoute](https://github.com/diegosouzapw/OmniRoute) to [OpenCode](https://opencode.ai) via the command-line interface on Linux/macOS. The configuration is performed manually, without the use of additional scripts.

> This guide is not official documentation for the OmniRoute or OpenCode projects.

## Prerequisites

- OpenCode installed and operational (the `opencode` command is available in the terminal)
- An API key obtained from the OmniRoute dashboard
- The address and port of the deployed OmniRoute instance (defaults to `http://localhost:20128`)

## Step 1. Create the configuration directory

Run the following command in the terminal:

```bash
mkdir -p ~/.config/opencode
```

This command creates the `.config/opencode` directory in the user's home folder if it does not already exist.

## Step 2. Create the configuration file

Open the file in a text editor:

```bash
nano ~/.config/opencode/opencode.json
```

If `nano` is unavailable, `vim` or any other text editor may be used.

## Step 3. Configuration file contents

Copy and paste the following:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "omniroute": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "OmniRoute",
      "options": {
        "baseURL": "http://localhost:20128/v1",
        "apiKey": "YOUR_API_KEY"
      },
      "models": {
        "auto": { "name": "Auto-Combo (recommended)" }
      }
    }
  }
}
```

**Parameters to modify:**

- `baseURL` — if OmniRoute is deployed at a different address or port, replace `http://localhost:20128` accordingly. The `/v1` path segment should remain unchanged.
- `apiKey` — replace `YOUR_API_KEY` with a valid key, preserving the surrounding quotation marks.

**Regarding the `models` parameter:** the value `"auto"` corresponds to a mode in which OmniRoute automatically selects an available model to process the request, including free-tier options. If specific models are required instead of `auto`, they should be listed explicitly:

```json
"models": {
  "auto": { "name": "Auto-Combo (recommended)" },
  "claude-opus-4-5-thinking": { "name": "claude-opus-4-5-thinking" },
  "claude-sonnet-4-5-thinking": { "name": "claude-sonnet-4-5-thinking" }
}
```

Model names should be taken from the list provided by the OmniRoute instance itself (see Step 6).

## Step 4. Save the file

In `nano`: press `Ctrl+O` to save, `Enter` to confirm the file name, and `Ctrl+X` to exit.

## Step 5. Verify JSON syntax correctness

```bash
python3 -m json.tool ~/.config/opencode/opencode.json
```

If the syntax is correct, the command outputs the formatted file contents. If an error occurs (for example, `Expecting ',' delimiter`), reopen the file and correct the issue — typically a missing comma or quotation mark.

## Step 6 (optional). Retrieve the list of available models

To obtain the exact list of models available through the OmniRoute instance in use:

```bash
curl -s http://localhost:20128/v1/models -H "Authorization: Bearer YOUR_API_KEY" -o models.json
python3 -m json.tool models.json
```

The first command saves the server response to `models.json`; the second displays its contents in a readable format. Model identifiers from this list may be added to the configuration file alongside or instead of the `auto` mode.

## Step 7. Restart OpenCode

If an OpenCode instance is running, it should be closed completely and restarted:

```bash
opencode
```

## Step 8. Select the OmniRoute model

Within the OpenCode interface, run:

```
/models
```

The `OmniRoute` provider should appear in the list along with its models (for example, `omniroute/auto`). Select the desired option.

## Step 9. Verify functionality

Send any message in the OpenCode chat and wait for a response. If no response is received within 1–2 minutes, refer to the Troubleshooting section below.

---

## Troubleshooting

### Error: `Stream ended before producing a non-ping SSE event [oc/<model> (502)]`

This error indicates that a specific model (often one of the free-tier models in the `auto` pool) is unavailable on the provider's side. This is not an OpenCode configuration issue.

**Recommended action:** retry the request. In `auto` mode, the system should automatically switch to an alternative model.

### The OmniRoute provider does not appear in `/models`

1. Confirm that the configuration file is located at `~/.config/opencode/opencode.json`.
2. Verify the JSON syntax as described in Step 5.
3. Fully restart OpenCode (close the application and relaunch it, rather than opening a new window).

### Syntax error when copying the key

A common mistake is a missing opening quotation mark:

```
"apiKey": sk-abc123"   — incorrect
"apiKey": "sk-abc123"  — correct
```

### No response from the OmniRoute server

To verify that the OmniRoute server itself (not OpenCode) is reachable, run:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:20128/v1/models -H "Authorization: Bearer YOUR_API_KEY"
```

A response code of `200` indicates that the server is operational. Values such as `000`, `502`, or a connection refused message indicate that the OmniRoute server is not running or is listening on a different port.

---

## API Key Security

It is not recommended to publish a valid API key in public sources (GitHub repositories, screenshots, chat transcripts), even when OmniRoute is deployed locally. If a key is inadvertently exposed, it should be regenerated immediately via the OmniRoute dashboard.

## License

MIT
