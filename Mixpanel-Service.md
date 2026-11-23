# Mixpanel Service Reference

Centralized service for Mixpanel tracking in the Primo NDE custom module.

## File Location

`src/app/services/mixpanel.service.ts`

## Overview

The `MixpanelService` provides:
- Single initialization of mixpanel-browser
- Super properties registration
- Automatic event enrichment
- Fallback to `window.mixpanel` when loaded via GTM

## API

### init(projectToken: string)

Initialize Mixpanel once. Safe to call multiple times.

```ts
mixpanelService.init('YOUR_PROJECT_TOKEN');
```

Options:
- `debug: false` in production
- `autocapture: false` to avoid duplicate events

### track(eventName: string, properties: Record<string, any> = {})

Track an event with automatic enrichment.

```ts
mixpanelService.track('Library Alert Displayed', {
  alert_type: 'informational'
});
```

Enriched properties automatically added:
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
        vid: this.getVid(),
        library: 'Kansas State',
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

## Usage in Components

```ts
import { Component } from '@angular/core';
import { MixpanelService } from '../services/mixpanel.service';

@Component({...})
export class ExampleComponent {
  constructor(private mixpanel: MixpanelService) {}

  doAction() {
    this.mixpanel.track('Example Action', { action: 'clicked' });
  }
}
```

## Super Properties

Register once after init:

```ts
mixpanel.register({
  library: 'Kansas State',
  view_id: 'KSTATE_INST'
});
```

## Testing

Enable debug mode during development:

```ts
mixpanel.init(token, { debug: true, autocapture: false });
```

Check browser console for Mixpanel debug output and Mixpanel Live View for events.

## See Also

- [Installation Guide](Installation.md)
- [Tracking Guide](Tracking-Guide.md)
