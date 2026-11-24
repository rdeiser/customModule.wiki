# Mixpanel-Browser SDK Tracking

Example using mixpanel-browser SDK within a custom Angular Component.


## LibraryH3LP Chat

Tracks chat widget interactions using mixpanel-browser SDK.
[LibraryH3LP Chat](https://github.com/rdeiser/customModule/tree/production/src/app/libraryh3lp)

**Events:**
- `Library Chat Opened`
- `Library Chat Closed`

**Event Specific Properties:**
- `widget_id`: `19250`

**Usage:**
```ts
  this.mixpanel.track('Library Chat Opened', {
        widget_id: '19250',
  });

  this.mixpanel.track('Library Chat Closed', {
        widget_id: '19250',
  });
```

## Naming Conventions

- Event names: Past tense, Title Case, descriptive
  - Good: `Library Alert Opened`
  - Avoid: `displayAlert`

- Properties: snake_case
  - Good: `widget_id`
  - Avoid: `widgetId`

## Super Properties Used

- `page`
- `page_url`
- `referrer`
- `timestamp`
- `time_on_page_ms`
- `vid`
