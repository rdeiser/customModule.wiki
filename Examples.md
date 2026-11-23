# Tracking Examples

Concrete examples from Kansas State University Libraries implementation.

## Library Alerts Panel

Tracks display, dismiss, and fetch errors for custom alerts.

**Events:**
- `Library Alert Displayed`
- `Library Alert Dismissed`
- `Library Alert Fetch Error`

**Properties:**
- `alert_type`: `informational` | `emergency`
- `severity`: `info` | `high`
- `message_length`: number
- `dismiss_method`: `x_button`
- `timestamp`

**Component:**
`library-alerts-pannel`

See full example in [Tracking Guide](Tracking-Guide.md#concrete-example-library-alerts-pannel)

## LibraryH3LP Chat

Tracks chat widget interactions using mixpanel-browser SDK.

**Events:**
- `LibraryH3LP Chat Opened`
- `LibraryH3LP Chat Toggled`
- `LibraryH3LP Chat Closed`

**Properties:**
- `widget_id`: `19250`
- `action`: `opened` | `closed` | `toggled`
- `state`: `open` | `closed`
- `page`
- `page_url`
- `user_type`

**Usage:**
```ts
this.mixpanel.track('LibraryH3LP Chat Opened', {
  widget_id: '19250',
  action: 'opened',
  state: 'open'
});

this.mixpanel.track('LibraryH3LP Chat Toggled', {
  widget_id: '19250',
  action: this.showChat ? 'opened' : 'closed'
});
```

## Naming Conventions

- Event names: Past tense, Title Case, descriptive
  - Good: `Library Alert Displayed`
  - Avoid: `displayAlert`

- Properties: snake_case
  - Good: `widget_id`
  - Avoid: `widgetId`

## Super Properties Used

- `vid`
- `library`
- `user_type`
- `library_branch`

## Testing Checklist

- [ ] Events appear in Mixpanel Live View
- [ ] Properties are correct type
- [ ] No PII sent
- [ ] Debug mode off in production
- [ ] No duplicate events with native Ex Libris tracking
