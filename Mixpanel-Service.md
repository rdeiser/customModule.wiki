# Mixpanel Service Reference

Centralized service for Mixpanel tracking in the Primo NDE custom module.

## File Location

Mixpanel JDK with GTM: [src/app/services/mixpanel.service.ts](https://github.com/rdeiser/customModule/tree/main/src/app/services/mixpanel.service.ts)

Mixpanel JDK without GTM: [src/app/services/mixpanel.service.ts](https://github.com/rdeiser/customModule/tree/mixpanel_standalone/src/app/services/mixpanel.service.ts)

## Overview

The `MixpanelService` provides:
- Single initialization of mixpanel-browser
- Super properties registration
- Automatic event enrichment

## API

### For Mixpanel JDK Without GTM
The Mixpanel project token lives in [src/app/state/mixpanel-token.generated.ts](https://github.com/rdeiser/customModule/blob/mixpanel_standalone/src/app/state/mixpanel-token.generated.ts) and is baked in at build time. The service no longer reads a token from `src/environments/environment.ts` (that file has been removed) and no GTM setup is required:

```ts
export const mixpanelProjectToken = 'YOUR_MIXPANEL_TOKEN';
```

`MixpanelService` auto-initializes Mixpanel in its constructor with this token, so simply injecting the service is enough to start tracking.

### init(projectToken?: string)

Initialize Mixpanel once. Safe to call multiple times. The token is optional and defaults to the baked-in `mixpanelProjectToken`.

Options:
- `debug: false` in production
- `autocapture: false` to avoid duplicate events
- `ignore_dnt: true ` to ignore browser tracking rules while testing. set to `false` for production



## Enriching events with Properties:
- `page`
- `page_url`
- `referrer`
- `timestamp`
- `time_on_page_ms`
- `vid`
- `user_type`

## Implementation

```ts
    const enriched = {
      ...properties,
      page: this.document.location.pathname,
      page_url: this.document.location.href,
      referrer: this.document.referrer,
      timestamp: new Date().toISOString(),
      time_on_page_ms: Date.now() - this.pageStartTime,
      vid: this.getVid(),
    };
```

## Usage in Components Example

```ts
import { Component } from '@angular/core';
import { MixpanelService } from '../services/mixpanel.service';

@Component({...})
export class ExampleComponent {
  constructor(private mixpanel: MixpanelService) {}

  doAction() {
    this.mixpanel.track('Custom Mixpanel Event Name', { event_specific_property: 'property_value' });
  }
}
```

## Testing

Enable debug mode during development:

```ts
mixpanel.init(token, { debug: true, autocapture: false });
```

Check browser console for Mixpanel debug output and Mixpanel Live View for events.

## See Also

- [Installation Guide](https://github.com/rdeiser/customModule/wiki/Installation)
- [Mixpanel Component Tracking](https://github.com/rdeiser/customModule/wiki/Mixpanel-Component-Tracking)
- [Tracking Guide](https://github.com/rdeiser/customModule/wiki/Tracking-Guide)
