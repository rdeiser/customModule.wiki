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

### init(projectToken: string)

Initialize Mixpanel once. Safe to call multiple times.

Options:
- `debug: false` in production
- `autocapture: false` to avoid duplicate events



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
