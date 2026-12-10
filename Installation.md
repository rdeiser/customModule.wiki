# Installation Guide

This guide covers the local setup for custom Mixpanel tracking in the Primo NDE custom module.

## 1. Add GTM loader

Add Google Tag Manager loading to:

[src/assets/js/custom.js](https://github.com/rdeiser/customModule/blob/main/src/assets/js/custom.js)

Example GTM snippet:

```js
// src/assets/js/custom.js
(function () {
  var GTM_CODE = "YourGTM_Code";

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

## 2. Install mixpanel-browser

### Prerequisites

- Node.js and npm installed
- Angular CLI installed
- Existing custom module repo checked out

Navigate to `/custom` directory

```bash
npm install mixpanel-browser
```

Enable ES module interop in [tsconfig.json](https://github.com/rdeiser/customModule/blob/main/tsconfig.json):

```json
"compilerOptions": {
  "esModuleInterop": true
}
```

### Add MixpanelService

Create centralized service at:

[src/app/services/mixpanel.service.ts](https://github.com/rdeiser/customModule/tree/main/src/app/services/mixpanel.service.ts)

The service provides single initialization, super properties, and automatic event enrichment.

#### With GTM installed within NDE environment:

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
      this.initialized = true;
    }
  }

  track(eventName: string, properties: Record<string, any> = {}) {
    const mp = (window as any).mixpanel ?? mixpanel;
    if (!mp?.track) return;

    mp.track(eventName, enriched);
  }
}
```

#### Mixpanel Service without GTM:

The Mixpanel project token is baked in at build time via [src/app/state/mixpanel-token.generated.ts](https://github.com/rdeiser/customModule/blob/mixpanel_standalone/src/app/state/mixpanel-token.generated.ts); the service auto-initializes in its constructor, so no GTM setup is required.

The Mixpanel project token is baked in at build time via [src/app/state/mixpanel-token.generated.ts](https://github.com/rdeiser/customModule/blob/mixpanel_standalone/src/app/state/mixpanel-token.generated.ts); the service auto-initializes in its constructor, so no GTM setup is required.

```ts
// src/app/services/mixpanel.service.ts
import { Injectable } from '@angular/core';
import mixpanel from 'mixpanel-browser';
import { DOCUMENT } from '@angular/common';
import { Inject } from '@angular/core';
import { mixpanelProjectToken } from '../state/mixpanel-token.generated';

@Injectable({ providedIn: 'root' })
export class MixpanelService {
  private initialized = false;
  private pageStartTime = Date.now();

  constructor(@Inject(DOCUMENT) private document: Document) {
    // Auto-initialize with the token baked in at build time.
    this.init(mixpanelProjectToken);
  }

  init(token: string = mixpanelProjectToken) {
    if (!this.initialized && token) {
      mixpanel.init(token, { debug: false, autocapture: false });
      this.initialized = true;
    }
  }

  track(eventName: string, properties: Record<string, any> = {}) {
    const mp = (window as any).mixpanel ?? mixpanel;
    if (!mp?.track) return;

    mp.track(eventName);
  }
}
```

## 3. Update Alma CSP Header Config

## Within Alma Configuration*

1. Log into Alma
2. Navigate to Configuration → General → Security → CSP Header Configuration
3. Add domains below
4. The table auto-saves

## Required Domains

Add the following to Alma CSP allow list:

### Google Tag Manager
- Already integrated into the *Initial Allowed List*

### Mixpanel
- `https://api.mixpanel.com`
- `https://cdn.mxpnl.com`
- `https://mixpanel.com`

### Object Sources

Allow valid objet sources from:
- `*.mxpnl.com`
- `*.mixpanel.com`

### Worker Sources

Allow valid works from:
- `*.mxpnl.com`
- `*.mixpanel.com`

### Script Sources

Allow script execution from:
- `*.mxpnl.com`
- `*.mixpanel.com`

### Connect Sources

Allow connections to:
- `*.mxpnl.com`
- `*.mixpanel.com`

## References

- [Mixpanel GTM Integration Docs](https://docs.mixpanel.com/docs/tracking-methods/integrations/google-tag-manager)
- [Mixpanel SDKs: Javascript](https://docs.mixpanel.com/docs/tracking-methods/sdks/javascript#npm%2Fyarn)
- [CSP (Content Security Policy) Header Configuration](https://knowledge.ag-software.clarivate.com/alma/en-us/Product_Documentation/Administration/Security.html#CSP_Content_Security_Policy_Header_Configuration)

## Next Steps

- Configure [Google Tag Manager Setup](https://github.com/rdeiser/customModule/wiki/Google-Tag-Manager)
- Review and Configure [Mixpanel Service](https://github.com/rdeiser/customModule/wiki/Mixpanel-Service)
