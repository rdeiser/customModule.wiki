# Installation Guide

This guide covers the local setup for custom Mixpanel tracking in the Primo NDE custom module.

## Prerequisites

- Node.js and npm installed
- Angular CLI installed
- Existing custom module repo checked out

## 1. Install mixpanel-browser

```bash
npm install mixpanel-browser
```

Enable ES module interop in `tsconfig.json`:

```json
"compilerOptions": {
  "esModuleInterop": true
}
```

## 2. Add MixpanelService

Create or update the centralized service at:

`src/app/services/mixpanel.service.ts`

The service provides single initialization, super properties, and automatic event enrichment.

See the reference implementation:

```ts
// src/app/services/mixpanel.service.ts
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

Initialize the service once on app bootstrap with your Mixpanel project token.

## 3. Add GTM loader

Add Google Tag Manager loading to:

`src/assets/js/custom.js`

Example GTM snippet:

```js
(function () {
  var GTM_CODE = "GTM-PPW6CDM";

  (function (w, d, s, l, i) {
    w[l] = w[l] || [];
    w[l].push({ "gtm.start": new Date().getTime(), event: "gtm.js" });
    var f = d.getElementsByTagName(s)[0],
      j = d.createElement(s),
      dl = l != "dataLayer" ? "&l=" + l : "";
    j.async = true;
    j.src = "https://www.googletagmanager.com/gtm.js?id=" + i + dl;
    f.parentNode.insertBefore(j, f);
  })(window, document, "script", "dataLayer", GTM_CODE);
})();
```

## 4. Update Alma CSP Header Config

*Section left blank for updating Alma CSP header config.*

Add required script sources and connect domains for Mixpanel and GTM here.

## 5. Adding Mixpanel Template

*Section left blank for adding Mixpanel Template.*

Add steps for configuring Mixpanel template in GTM or Ex Libris admin console here.

## 6. Build and Test

```bash
npm run build
```

Verify no TypeScript errors for `mixpanel-browser`. Enable `debug: true` during development to see events in console.

## Next Steps

- Configure [Google Tag Manager Setup](Google-Tag-Manager.md)
- Review [Tracking Guide](Tracking-Guide.md)
