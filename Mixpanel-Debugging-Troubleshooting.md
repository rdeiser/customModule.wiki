# Debugging and Troubleshooting Mixpanel Custom Events

This guide covers how to verify, debug, and fix custom Mixpanel events tracked in Primo NDE via `mixpanel-browser` SDK in the Angular custom module or via Google Tag Manager.

## Quick Debug Checklist

1. **Is Mixpanel initialized?** Check console for `Mixpanel initialized` or debug output.
2. **Is debug mode on?** Set `debug: true` during development.
3. **Does the event fire in browser console?** `mixpanel.track` should log in debug mode.
4. **Is the event in Mixpanel Live View?** Check within 30-60 seconds.
5. **Are network requests going to api.mixpanel.com?** Look for `/track/` requests.
6. **Is CSP blocking Mixpanel?** Check console for CSP violations.

## Enable Debug Mode

### mixpanel-browser SDK

In `MixpanelService`:

```ts
mixpanel.init(projectToken, { debug: true, autocapture: false });
```

With debug enabled, Mixpanel logs every call to the browser console:
```
Mixpanel tracking: Library Chat Opened { ... }
```

Disable debug in production to avoid console noise.

### GTM Mixpanel Tag

In GTM Preview Mode, enable the Mixpanel tag's debug output. The GTM container preview console shows if tags fire and what values are passed.

## Verify in Browser

### Console
Open DevTools → Console. With debug on, you'll see Mixpanel logs. If `mixpanel` is undefined, the SDK didn't load.

Check for errors:
- `mixpanel is not a function` → SDK not loaded or multiple versions
- `Failed to load resource: api.mixpanel.com` → CSP or network block
- `Content Security Policy: The page's settings blocked...` → CSP needs updating

### Network Tab
Filter for `mixpanel` or `api.mixpanel.com`.

A successful event looks like:
```
POST https://api.mixpanel.com/track/
Payload: ... data=... event=Library%20Chat%20Opened ...
```

If you see 400 errors, inspect the payload for malformed properties or high cardinality.

### Application Tab
Check `window.mixpanel` exists. Run in console:
```js
window.mixpanel.get_config()
window.mixpanel.track('Test Event', { test: true })
```

## Mixpanel Live View

1. Go to Mixpanel → Live View
2. Filter by project and event name
3. Events appear within ~30 seconds of firing
4. Inspect properties: `page`, `page_url`, `vid`, `time_on_page_ms`, custom properties

If events appear here but not in reports, check ingestion delay and event naming.

## GTM Debugging

- Open GTM Preview mode
- Navigate Primo NDE pages
- Verify Mixpanel tag fires on expected triggers
- Check tag variables for correct values
- Compare GTM dataLayer pushes vs SDK enrichment

Avoid sending the same event from both GTM and SDK. See [Tracking Guide](https://github.com/rdeiser/customModule/wiki/Tracking-Guide) for decision framework.

## Common Issues

### Events not appearing

**Cause:** SDK not initialized
- Verify `MixpanelService.init()` is called once before `track()`
- Check token is correct for environment
- Ensure script loads before component renders

**Cause:** CSP blocking
- Add `https://api.mixpanel.com`, `https://cdn.mxpnl.com`, `https://mixpanel.com` to Alma CSP Header Configuration
- See [Installation Guide](https://github.com/rdeiser/customModule/wiki/Installation#3-update-alma-csp-header-config)

**Cause:** Wrong project token
- Events go to the project associated with the token
- Confirm token matches dev vs production

### Duplicate events

- Multiple `init()` calls create multiple trackers. Guard with `initialized` flag
- Both GTM and SDK tracking same interaction. Pick one method per event
- `autocapture: true` may capture clicks you already track manually

### `time_on_page_ms` is 0

`pageStartTime` is set when service is instantiated. If service is created per component, time resets.

- Ensure service is providedIn root singleton
- Do not recreate service on route changes

### Super properties missing

Super properties are registered on init:

```ts
mixpanel.register({ vid: this.getVid() })
```

If you register after first track, early events miss them. Init once at app start.

### Property naming errors

- Use snake_case for properties: `widget_id` not `widgetId`
- Avoid high-cardinality values like full URLs, timestamps with ms, free text
- Never send PII. Hash identifiers if needed

### Events fire in console but not in Mixpanel

- Check network tab for 200 response
- Verify Mixpanel project token and library name match
- Check Mixpanel ingestion queue / data processing delays
- Ensure event name is consistent: past tense, Title Case

## Testing Workflow

1. Enable debug mode locally
2. Perform action that should fire event
3. Confirm console log
4. Confirm network request to `api.mixpanel.com/track/`
5. Check Mixpanel Live View within 60 seconds
6. Disable debug before committing

## Tools

- **[Mixpanel Debugger Chrome Extension](https://docs.mixpanel.com/docs/tracking-methods/data-inspector)** – inspect events in real time
- **GTM Preview Mode** – validate tag firing
- **Browser DevTools** – console and network
- **Mixpanel Live View** – real-time validation

## References

- [Mixpanel Service Reference](https://github.com/rdeiser/customModule/wiki/Mixpanel-Service)
- [Mixpanel Component Tracking](https://github.com/rdeiser/customModule/wiki/Mixpanel-Component-Tracking)
- [Tracking Guide](https://github.com/rdeiser/customModule/wiki/Tracking-Guide)
- [Google Tag Manager Setup](https://github.com/rdeiser/customModule/wiki/Google-Tag-Manager)
- Mixpanel Debug Mode Docs: https://docs.mixpanel.com/docs/tracking-methods/sdks/javascript#debug-mode
