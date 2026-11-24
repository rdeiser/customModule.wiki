# Custom Mixpanel Tracking for Primo NDE

Welcome to the wiki for **Finding the Missing Piece: Custom Mixpanel Tracking for Primo NDE** – an ELSGU presentation on closing analytics blind spots in Primo VE NDE.

## Overview

Ex Libris provides out-of-the-box Mixpanel events for the NDE UI covering search, facets, full display, and account actions, but many local customizations and third-party integrations remain invisible in Mixpanel. This project demonstrates how piecing together native integration, SDKs, and Google Tag Manager closes those gaps with two complementary tracking layers:

* **mixpanel-browser SDK embedded directly in the Angular custom module** for product/UX events that need app state
* **Mixpanel JavaScript SDK loaded through GTM** for tracking that does not require Angular app state

## Presentation Outline

**Finding the Missing Piece: Custom Mixpanel Tracking for Primo NDE**

1. **The Problem: Analytics Blind Spots**
   - What Ex Libris tracks natively
   - What stays invisible: local customizations, third-party widgets, custom panels

2. **Two-Layer Tracking Architecture**
   - Mixpanel via Google Tag Manager
   - mixpanel-browser in Angular custom module

3. **Decision Framework**
   - When to use GTM vs mixpanel-browser
   - Control, app state access, development velocity, governance

4. **GTM Configuration for Primo NDE**
   - Enabling GTM to send events to Mixpanel
   - Triggers and Tags setup

5. **Practical Patterns**
   - Event naming and property conventions
   - Super property strategies
   - Testing in debug mode, consent handling, avoiding duplicate tracking with native Ex Libris events

6. **Centralized MixpanelService**
   - Service initialization and single init pattern
   - Super properties
   - Automatic enrichment: timestamps, time on page, widget state

7. **Kansas State University Libraries Examples**
   - Library Alerts Panel: display, dismiss, fetch error events
   - LibraryH3LP chat open and toggle tracking with `widget_id` and `action` properties

8. **Takeaways**
   - Code samples for service initialization and component usage
   - Pattern for extending Mixpanel in Primo VE NDE

## Wiki Pages

- [Installation Guide](Installation.md)
- [Google Tag Manager Setup](Google-Tag-Manager.md)
- [GTM Triggers & Tags Examples](GTM-Triggers-Tags.md)
- [Tracking Guide](Tracking-Guide.md)
- [Mixpanel Service Reference](Mixpanel-Service.md)
- [Examples](Examples.md)
- [Alma CSP Configuration](Alma-CSP.md)
- [Mixpanel Template](Mixpanel-Template.md)

## Resources

- [Mixpanel GTM Integration Docs](https://docs.mixpanel.com/docs/tracking-methods/integrations/google-tag-manager)
- [Mixpanel SDKs: Javascript](https://docs.mixpanel.com/docs/tracking-methods/sdks/javascript#npm%2Fyarn)
- [Mixpanel Tracking Guide](https://github.com/rdeiser/customModule/wiki/Tracking-Guide)
- [CSP (Content Security Policy) Header Configuration](https://knowledge.ag-software.clarivate.com/alma/en-us/Product_Documentation/Administration/Security.html#CSP_Content_Security_Policy_Header_Configuration)

---
*Presentation prepared for ELSGU. Content reflects Kansas State University Libraries implementation.*
