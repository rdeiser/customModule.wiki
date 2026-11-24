# Mixpanel Tracking Guide for CustomModule

This guide helps decide when to use the Mixpanel Browser SDK directly in Angular vs. sending events via Google Tag Manager, and how to structure events in `mixpanel-browser`.

## When to use Mixpanel SDK vs Mixpanel JS SDK via GTM

Reference: Mixpanel JavaScript SDK documentation https://docs.mixpanel.com/docs/tracking-methods/sdks/javascript.md

| Criteria | mixpanel-browser SDK in Angular | Mixpanel JS SDK via GTM |
|---|---|---|
| **Control & timing** | Full programmatic control. You can track SPA route changes, component lifecycle, and custom interactions exactly when they happen. | Limited to DOM events, clicks, page views, and custom HTML tags. |
| **App state access** | Can read NGRX store, router, `vid`, user type, etc. | Cannot access Angular services / store directly. Requires dataLayer pushes from Angular. |
| **Development velocity** | Requires code change in `src/app`, build and redeploy custom module. | No code deploy needed; tags can be created/edited in GTM UI. |
| **Governance** | Code reviewed, versioned with custom module. | GTM changes are outside code repo; risk of untracked changes. |
| **Performance** | One npm dependency, tree-shaken. No extra tag overhead. | Additional GTM container + Mixpanel tag load. |
| **When to choose** | Custom Angular Components where you need app-specific properties, SPA navigation, or widget state. | Basic pageview/click tracking, DOM related events, or when you need non-developer control. |

**Rule of thumb:** Use `mixpanel-browser` for product / UX events inside custom Angular components. Use GTM for basic web analytics that do not need app state.

 ## Best practices

* **Event naming:** Past tense, clear and consistent. `LibraryH3LP Chat Opened`, not `openChat`.
* **Property naming:** snake_case, no spaces, consistent across events.
* **Cardinality:** Avoid high-cardinality values like full URLs or free text in properties. Use `$current_url` for that.
* **PII:** Never send personally identifiable information. Hash IDs if you must.
* **Timestamps:** Mixpanel sets `$time` automatically. Send `timestamp` only if you need your own source time.
* **Do not duplicate:** Use Super Properties for values that repeat on every event.
* **Test in debug:** Enable `debug: true` during development, disable in production.
* **One init:** Initialize Mixpanel once, preferably in a service. Never init in every component.
