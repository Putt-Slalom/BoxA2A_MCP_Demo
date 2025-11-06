# Agent Card Comparison: README vs Actual Required

## README Example (Simplified - Did NOT Work)

```json
{
  "provider": {
    "url": "<YOUR_CLOUD_RUN_URL>"
  },
  "name": "box_search_agent",
  "description": "A Box search assistant that helps you find content in your Box enterprise"
}
```

**Fields in README**: 3 fields total
- `provider.url`
- `name`
- `description`

---

## Actual Required Agent Card (What Worked)

```json
{
  "name": "box_content_discovery",
  "description": "A Box content discovery assistant that helps you find files and search Box content",
  "url": "https://box-a2a-agent-905020932302.us-central1.run.app",
  "version": "0.0.1",
  "provider": {
    "url": "https://box-a2a-agent-905020932302.us-central1.run.app",
    "organization": "Box"
  },
  "defaultInputModes": ["text/plain"],
  "defaultOutputModes": ["text/plain"],
  "protocolVersion": "0.3.0",
  "capabilities": {},
  "skills": []
}
```

**Fields Required**: 10 fields total
- `name`
- `description`
- `url` (new - not in README)
- `version` (new - not in README)
- `provider.url`
- `provider.organization` (new - not in README)
- `defaultInputModes` (new - not in README)
- `defaultOutputModes` (new - not in README)
- `protocolVersion` (new - not in README)
- `capabilities` (new - not in README)
- `skills` (new - not in README)

---

## Key Differences

### Missing from README Example:
1. **`url`** - Top-level agent URL endpoint
2. **`version`** - Agent version (e.g., "0.0.1")
3. **`provider.organization`** - Organization name
4. **`defaultInputModes`** - Array of supported input modes (must use camelCase)
5. **`defaultOutputModes`** - Array of supported output modes (must use camelCase)
6. **`protocolVersion`** - A2A protocol version (e.g., "0.3.0")
7. **`capabilities`** - Capabilities object (can be empty `{}`)
8. **`skills`** - Skills array (can be empty `[]`)

### Important Notes:
- **Field naming**: Must use **camelCase** (e.g., `defaultInputModes`) not snake_case (e.g., `default_input_modes`)
- **Protocol version**: Use "0.3.0" not "1.0"
- **Empty values**: `capabilities` can be `{}` and `skills` can be `[]`
- The API validates against the full A2A agent card schema, which has evolved since the README was written

---

## API Validation Order

The API validates fields in this order (based on error messages received):
1. `capabilities`
2. `defaultInputModes`
3. `defaultOutputModes`
4. `protocolVersion`
5. `skills`
6. `url`
7. `version`
8. `provider.organization`

Each missing field triggers a 400 error until all required fields are present.
