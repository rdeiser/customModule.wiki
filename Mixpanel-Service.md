# Mixpanel Service Reference

Centralized service for Mixpanel tracking in the Primo NDE custom module.

## File Location

[src/app/services/mixpanel.service.ts](https://github.com/rdeiser/customModule/tree/main/src/app/services/mixpanel.service.ts)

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
import { Injectable } from '@angular/core';
import mixpanel from 'mixpanel-browser';
import { DOCUMENT } from '@angular/common';
import { Inject } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class MixpanelService {
  private initialized = false;
  private pageStartTime = Date.now();

  constructor(@Inject(DOCUMENT) private document: Document) {}

  init(projectToken: string) {
    if (!this.initialized) {
      mixpanel.init(projectToken, { debug: false, autocapture: false });
      mixpanel.register({
        vid: this.getVid()
      });
      this.initialized = true;
    }
  }

  track(eventName: string, properties: Record<string, any> = {}) {
    const mp = (window as any).mixpanel ?? mixpanel;
    if (!mp?.track) return;

    const enriched = {
      ...properties,
      page: this.document.location.pathname,
      page_url: this.document.location.href,
      referrer: this.document.referrer,
      timestamp: new Date().toISOString(),
      time_on_page_ms: Date.now() - this.pageStartTime,
      vid: this.getVid(),
    };

    mp.track(eventName, enriched);
  }

  private getVid(): string {
    const params = new URLSearchParams(this.document.location.search);
    return params.get('vid') ?? 'UNKNOWN';
  }
}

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
- [Tracking Guide](https://github.com/rdeiser/customModule/wiki/Anuglar-Component-Tracking)
