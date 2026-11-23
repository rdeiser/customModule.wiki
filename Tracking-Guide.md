# Mixpanel Tracking Guide for CustomModule

This guide helps decide when to use the Mixpanel Browser SDK directly in Angular vs. sending events via Google Tag Manager, and how to structure events in `mixpanel-browser`.

## When to use Mixpanel SDK vs Mixpanel JS SDK via GTM

Reference: Mixpanel JavaScript SDK documentation https://docs.mixpanel.com/docs/tracking-methods/sdks/javascript.md

| Criteria | mixpanel-browser SDK in Angular | Mixpanel JS SDK via GTM |
|---|---|---|
| **Control & timing** | Full programmatic control. You can track SPA route changes, component lifecycle, and custom interactions exactly when they happen. | Limited to DOM events, clicks, page views, and custom HTML tags. Good for marketing tags, but hard to access Angular app state. |
| **App state access** | Can read NGRX store, router, `vid`, user type, etc. | Cannot access Angular services / store directly. Requires dataLayer pushes from Angular. |
| **Development velocity** | Requires code change in `src/app`, build and redeploy custom module. | No code deploy needed; tags can be created/edited in GTM UI. |
| **Governance** | Code reviewed, versioned with custom module. | GTM changes are outside code repo; risk of untracked changes. |
| **Performance** | One npm dependency, tree-shaken. No extra tag overhead. | Additional GTM container + Mixpanel tag load. |
| **When to choose** | Custom components like `library-alerts-pannel` and `libraryh3lp` where you need app-specific properties, SPA navigation, or widget state. | Marketing pixels, basic pageview/click tracking, or when vendor wants non-developer control. |

**Rule of thumb:** Use `mixpanel-browser` for product / UX events inside custom Angular components. Use GTM for marketing attribution and basic web analytics that don’t need app state.

## Event properties you can add with mixpanel-browser

Mixpanel stores all event properties as strings, numbers or booleans. You can add any custom properties. Examples:

```ts
this.mixpanel.track('LibraryH3LP Chat Opened', {
  widget_id: '19250',
  action: 'opened',
  state: 'open',
  page: location.pathname,
  page_url: location.href,
  referrer: document.referrer,
  timestamp: new Date().toISOString(),
  time_on_page_ms: Date.now() - pageStartTime,
  user_type: 'logged_in' | 'anonymous',
  library_branch: 'Manhattan',
  vid: 'KSTATE_INST',
  trigger_element: 'chat_button',
  session_depth: 3
});
```

Common property patterns:

* `timestamp: new Date().toISOString()`
* `page: location.pathname`
* `page_url: location.href`
* `referrer: document.referrer`
* `widget_id: '19250'`
* `alert_type: 'informational' | 'emergency'`
* `severity: 'low' | 'high'`
* `action: 'opened' | 'closed' | 'dismissed'`
* `time_visible_ms: number`
* `message_length: number`
* `user_type: 'logged_in' | 'anonymous'`
* `vid: string`
* `library_branch: string`

Avoid PII. Do not send names, emails, patron IDs, or full alert text.

## Best practices

* **Event naming:** Past tense, clear and consistent. `LibraryH3LP Chat Opened`, not `openChat`.
* **Property naming:** snake_case, no spaces, consistent across events.
* **Cardinality:** Avoid high-cardinality values like full URLs or free text in properties. Use `$current_url` for that.
* **PII:** Never send personally identifiable information. Hash IDs if you must.
* **Timestamps:** Mixpanel sets `$time` automatically. Send `timestamp` only if you need your own source time.
* **Don't duplicate:** Use Super Properties for values that repeat on every event.
* **Test in debug:** Enable `debug: true` during development, disable in production.
* **One init:** Initialize Mixpanel once, preferably in a service. Never init in every component.

## Super Properties

Super Properties are global event properties registered once and automatically added to all subsequent events.

```ts
// In MixpanelService after init
mixpanel.register({
  library: 'Kansas State',
  view_id: 'KSTATE_INST',
  app_version: '2.0.0'
});

// One-time only values
mixpanel.register_once({
  first_seen_page: location.pathname
});
```

Examples you can apply:

* `vid`, `library_branch`, `view_id` – set on app start
* `user_type` – update on login/logout via `identify()` / `reset()`
* `session_start` – set once per session

Then every `track()` call automatically includes them without repeating code.

## Automatic context helper

Avoid repeating page, vid and user type in every component. Add a wrapper in `MixpanelService`:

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
        user_type: this.getUserType()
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
      user_type: this.getUserType()
    };

    mp.track(eventName, enriched);
  }

  private getVid(): string {
    const params = new URLSearchParams(this.document.location.search);
    return params.get('vid') ?? 'UNKNOWN';
  }

  private getUserType(): string {
    // Replace with real check from your store / auth service
    return 'anonymous';
  }
}
```

Usage in components:

```ts
constructor(private mixpanel: MixpanelService) {}

toggleChat() {
  this.mixpanel.track('LibraryH3LP Chat Toggled', {
    action: this.showChat ? 'opened' : 'closed',
    widget_id: '19250'
  });
}
```

The helper automatically adds `page`, `page_url`, `referrer`, `timestamp`, `time_on_page_ms`, `vid` and `user_type` to every event.

## Concrete example: library-alerts-pannel

```ts
import { Component, OnInit } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { DomSanitizer, SafeHtml } from '@angular/platform-browser';
import { MixpanelService } from '../services/mixpanel.service';

@Component({
  selector: 'library-alerts-pannel',
  standalone: true,
  templateUrl: './library-alerts-pannel.component.html',
  styleUrls: ['./library-alerts-pannel.component.scss'],
})
export class LibraryAlertsPannelComponent implements OnInit {
  showAlertInfo = false;
  showAlertEmergency = false;

  constructor(
    private http: HttpClient,
    private sanitizer: DomSanitizer,
    private mixpanel: MixpanelService
  ) {}

  ngOnInit(): void {
    this.getAlerts();
  }

  private getAlerts(): void {
    this.http.get<any>('https://tools.lib.k-state.edu/data/website_alerts/').subscribe({
      next: (data) => {
        this.showAlertInfo = data?.informational?.active === true;
        this.showAlertEmergency = data?.emergency?.active === true;

        if (this.showAlertInfo) {
          this.mixpanel.track('Library Alert Displayed', {
            alert_type: 'informational',
            severity: data?.informational?.severity || 'info',
            message_length: data?.informational?.message?.length || 0,
            timestamp: new Date().toISOString()
          });
        }
        if (this.showAlertEmergency) {
          this.mixpanel.track('Library Alert Displayed', {
            alert_type: 'emergency',
            severity: data?.emergency?.severity || 'high',
            message_length: data?.emergency?.message?.length || 0,
            timestamp: new Date().toISOString()
          });
        }
      },
      error: () => {
        this.mixpanel.track('Library Alert Fetch Error', {
          timestamp: new Date().toISOString()
        });
      }
    });
  }

  closeAlert(type: 'info' | 'emergency'): void {
    this.mixpanel.track('Library Alert Dismissed', {
      alert_type: type,
      dismiss_method: 'x_button',
      timestamp: new Date().toISOString()
    });

    if (type === 'info') this.showAlertInfo = false;
    else this.showAlertEmergency = false;
  }
}
```

Events tracked:
* `Library Alert Displayed` with `alert_type`, `severity`, `message_length`, `timestamp`
* `Library Alert Dismissed` with `alert_type`, `dismiss_method`, `timestamp`
* `Library Alert Fetch Error` on HTTP failure

## Adding mixpanel-browser SDK to the repo

1. **Install the package**
```bash
npm install mixpanel-browser
```

2. **Enable ES module interop in TypeScript**
`tsconfig.json` → `compilerOptions`:
```json
"esModuleInterop": true
```
`mixpanel-browser` exports a default, so the import must be `import mixpanel from 'mixpanel-browser';`.

3. **Create a service**
`src/app/services/mixpanel.service.ts` with providedIn: 'root'. Initialize once with the project token from your vendor:
```ts
import mixpanel from 'mixpanel-browser';
...
mixpanel.init('YOUR_MIXPANEL_TOKEN', { debug: false, autocapture: false });
```
If Mixpanel is already loaded globally via GTM / vendor script, skip init and use `window.mixpanel` fallback.

4. **Use the service in components**
Inject `MixpanelService` and call `this.mixpanel.track(eventName, properties)`. The service can enrich events with page, vid, user type etc.

5. **Build & test**
```bash
npm run build
```
Verify no TS errors about `mixpanel-browser` module resolution. Enable `debug: true` during development to see events in console.

## Summary

* Use `mixpanel-browser` for product/UX events needing app state.
* Use GTM for marketing tags and non-developer controlled tracking.
* Keep events consistent, add context via Super Properties and a central helper.
* Never send PII, keep cardinality low, and test in debug mode.
