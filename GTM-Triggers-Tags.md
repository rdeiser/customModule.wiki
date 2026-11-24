# GTM Triggers and Tags Examples

Practical examples for configuring GTM to send events to Mixpanel in Primo NDE.

## Tag Types

### Mixpanel Custom Event Tag

**Tag Configuration:**
- Type: Mixpanel → Custom Event
- Project Token: `YOUR_MIXPANEL_TOKEN`
- Tag Type `-Track`
- Event Name: `{{Event Name Variable}}`
- Properties: `{{Event Properties}}`

### Mixpanel Page View Tag

**Tag Configuration:**
- Type: Mixpanel → Page View
- Project Token: `YOUR_MIXPANEL_TOKEN`
- Track on: All Pages

### GTM Tag Image
![alt=Tag Configuration](https://github.com/rdeiser/customModule/blob/main/src/assets/images/GTM_Tag_Configuration.png?raw=true)

## Triggers

### Page View Trigger

**Use case:** Track page loads for top-level NDE views

- Trigger Type: Page View
- This trigger fires on all Page Views

### Click Trigger

**Use case:** Track clicks on custom UI elements not accessible via Angular service

- Trigger Type: Click / All Elements
- Trigger fires on: Some Clicks
- Conditions:
  - Click Text equals `Map It`
  - Click Classes equals `springy-button`

### Custom Event Trigger

**Use case:** React to dataLayer pushes from Angular

- Trigger Type: Custom Event
- Event name: `mixpanel_custom_event`
- Fires when Angular calls `dataLayer.push({event: 'mixpanel_custom_event', ...})`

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
