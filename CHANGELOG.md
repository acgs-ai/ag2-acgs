# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/). Entries for new releases are generated with `cz bump`.

## [Unreleased]

### Security

- A control character inside a tool name, an argument name or an argument value could hide a rule keyword.
  Python treats several of them as whitespace (vertical tab, form feed, U+001C to U+001F, NEL), so inside a
  word they split the word in two: `del<VT>ete` did not match a `delete` keyword and the call was allowed.
  Removing the character is not enough either: in `del<ESC>[0mete`, the visible rest of the escape sequence
  stays inside the word.
- **Behaviour change:** a tool call is now denied if its tool name, any argument name or any argument value,
  at any nesting depth, contains a control character (category Cc, except tab, newline and carriage return),
  whether or not a rule keyword matches. This also denies text with a single form feed or a raw terminal
  colour code. Pass your own `tool_call_formatter` if your tools legitimately receive such values.
- Checking whether an argument value is a single identifier no longer takes exponential time on crafted
  values.

Not covered:

- Tab, newline and carriage return, and whitespace characters that are not control characters, such as
  no-break space, U+2028 or ideographic space. They are always read as word separators, like an ordinary
  space, so `del<CR>ete` and `del<NBSP>ete` do not match a `delete` keyword.
- Any other invisible character. Only control characters are handled here. Zero-width space and similar
  characters are not removed by acgs-lite 3.x, and characters such as the Hangul filler (U+3164) are not
  removed by any supported acgs-lite version.
- Values and argument names that are not strings, mappings or sequences (for example `bytes`, sets or
  dataclass instances). They are rendered with `str()`, which may escape control characters.

## 0.2.0 (2026-11-20)

### Added

- Offline `examples/deny_and_audit.py`: one allowed and one denied AG2 tool call, with an application decision trail.
- Compatibility tests for nested JSON-native arguments and bytes/bytearray formatting with acgs-lite 4.0.0.

### Changed

- Document the compatibility matrix: acgs-lite 4.0.0 is tested in the default environment, and the CI `test-min`
  job tests the 3.0.1 floor. Runtime support remains `acgs-lite>=3.0.1,<5`.
- Clarify that the adapter uses text-based validation and does not issue signed receipts.

## 0.1.0 (2026-10-23)

### Added

- `ACGSGuard` with `guard.middleware`: an AG2 middleware that checks each tool call's name and arguments against
  an ACGS constitution in `on_tool_execution`, before the tool runs, and returns the denial reason as the tool
  result.
- Review through AG2's human-input hook with `ToolApprovalRequest`; a missing hook, a failing hook or a timeout
  denies the call.
- Refusal of tools the middleware cannot check (provider-hosted tools, `tasks=`, sub-agents without the guard)
  before the model is called, and detection of hosted tool calls reported by the provider.
- `on_review="deny"`, `review_timeout=`, `allow_ungoverned=True` and `tool_call_formatter=` options.
