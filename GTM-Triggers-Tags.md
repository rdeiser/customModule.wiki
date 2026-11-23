# GTM Triggers and Tags Examples

Practical examples for configuring GTM to send events to Mixpanel in Primo NDE.

## Tag Types

### Mixpanel Custom Event Tag

**Tag Configuration:**
- Type: Mixpanel → Custom Event
- Project Token: `YOUR_MIXPANEL_TOKEN`
- Event Name: `{{Event Name Variable}}`
- Properties: `{{Event Properties}}`

### Mixpanel Page View Tag

**Tag Configuration:**
- Type: Mixpanel → Page View
- Project Token: `YOUR_MIXPANEL_TOKEN`
- Track on: All Pages

## Triggers

### Page View Trigger

**Use case:** Track page loads for top-level NDE views

- Trigger Type: Page View
- This trigger fires on all Page Views
- Filter: Page URL contains `/discovery`

### Click Trigger

**Use case:** Track clicks on custom UI elements not accessible via Angular service

- Trigger Type: Just Links / All Elements
- Trigger fires on: Some Clicks
- Conditions:
  - Click Element matches CSS selector `.library-alert-dismiss`
  - Click Element matches CSS selector `.h3lp-chat-toggle`

### Custom Event Trigger

**Use case:** React to dataLayer pushes from Angular

- Trigger Type: Custom Event
- Event name: `mixpanel_custom_event`
- Fires when Angular calls `dataLayer.push({event: 'mixpanel_custom_event', ...})`

## Variables

### Data Layer Variables

Create Data Layer variables to pass properties to Mixpanel:

- `dlv - page_path`: `{{Page Path}}`
- `dlv - vid`: Extract from URL parameter `vid`
- `dlv - user_type`: Pushed from Angular on login

### URL Variables

- Auto Event Variable: `Page URL`
- Query Parameter: `vid`

## Example Configuration

### Library Alerts Dismiss via GTM

**Trigger:**
- Type: Click
- CSS Selector: `.alert-dismiss button`
- Fire once per page

**Tag:**
- Type: Mixpanel Custom Event
- Event Name: `Library Alert Dismissed GTM`
- Properties:
  - `alert_type`: `{{Click Element}}`
  - `dismiss_method`: `gtm_click`
  - `page_path`: `{{Page Path}}`

### Chat Toggle via Data Layer

**Angular code pushes to dataLayer:**

```js
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: 'libraryh3lp_toggle',
  widget_id: '19250',
  action: 'opened'
});
```

**Trigger:**
- Type: Custom Event
- Event name: `libraryh3lp_toggle`

**Tag:**
- Type: Mixpanel Custom Event
- Event Name: `LibraryH3LP Chat Toggled`
- Properties mapping from dataLayer

## Testing

1. Enable GTM Preview
2. Open Primo NDE test view
3. Perform actions
4. Verify tag firing in Summary tab
5. Verify event in Mixpanel Live View

## Best Practices

- Use descriptive trigger names
- Limit triggers to specific selectors to avoid noise
- Document tags in GTM notes
- Version container before publishing
