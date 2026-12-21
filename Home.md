# Tamil notification templates

[Problem statement](https://github.com/tossconf/TossHack26-ProblemStatements/issues/2) | [Issues](https://github.com/godisai-in/tamil-notify/issues) | [Project board](https://github.com/orgs/godisai-in/projects/10)

This is the intended approach. It is a starting point: change it through discussion on an issue.

## What we are building

A service that turns English notification templates into Tamil without ever breaking the placeholders.

## Intended approach

1. The translator never sees a placeholder name. Each `{placeholder}` is replaced by a token before translation and restored after it.
2. Validation is strict: a missing, extra, duplicated or renamed placeholder fails the request.
3. The translation model sits behind a small interface. IndicTrans2 (English to Indic, distilled model) is the first backend.
4. A glossary fixes recurring terms such as OTP and order.
5. Each translation records the hash of the English text it came from, so an edit marks it out of date.

## Design

```mermaid
flowchart LR
    U[API, CLI, preview page] --> M[Mask placeholders]
    M --> T[Translator interface]
    T --> I[IndicTrans2]
    T --> G[Glossary]
    I --> R[Restore placeholders]
    G --> R
    R --> V{Valid}
    V -- yes --> S[(Template store)]
    V -- no --> H[Human review queue]
    H --> S
```

Data: `template(key, english, english_hash, placeholders)` and `translation(template_key, language, text, source_hash, status)`, where status is draft, approved or stale.

## Sample workflow

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant API
    participant Model
    Dev->>API: Save "Hi {user_name}, order {order_id} has shipped"
    API->>Model: Hi <0>, order <1> has shipped
    Model-->>API: Tamil text with <0> and <1>
    API->>API: Restore and validate
    API-->>Dev: Tamil template, status draft
    Dev->>API: Approve
    Note over Dev,API: Later the English text changes
    Dev->>API: Update English
    API-->>Dev: Tamil marked stale
```

Sample command line use:

```bash
tamil-notify translate templates/en.json --out templates/ta.json
```

## Plan

| Stage | Issues | Done when |
|---|---|---|
| Safety first | [1](https://github.com/godisai-in/tamil-notify/issues/1), [2](https://github.com/godisai-in/tamil-notify/issues/2), [3](https://github.com/godisai-in/tamil-notify/issues/3) | Round-trip and validation tests pass |
| Translation | [4](https://github.com/godisai-in/tamil-notify/issues/4), [5](https://github.com/godisai-in/tamil-notify/issues/5) | Sample templates translate with the glossary applied |
| Store and access | [6](https://github.com/godisai-in/tamil-notify/issues/6), [7](https://github.com/godisai-in/tamil-notify/issues/7), [8](https://github.com/godisai-in/tamil-notify/issues/8) | Templates are managed through API and CLI |
| Review | [9](https://github.com/godisai-in/tamil-notify/issues/9), [10](https://github.com/godisai-in/tamil-notify/issues/10) | A person can preview and approve |

## Open questions

- Does the chosen token survive the model unchanged? Test this first.
- How should Tamil case endings attached to a placeholder be handled?
- Where will the model run, and is CPU speed acceptable?
