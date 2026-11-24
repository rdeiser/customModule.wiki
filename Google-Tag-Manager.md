# Google Tag Manager Setup for Primo NDE

This page describes how to enable Google Tag Manager (GTM) to send events to Mixpanel within Primo NDE and configure the container for custom tracking.

## Overview

In Primo NDE, GTM is loaded via `src/assets/js/custom.js` and can push events to Mixpanel using the official Mixpanel GTM template.

## Prerequisites

- GTM container created
- Mixpanel project token
- Access to Primo NDE Customization Module
- CSP headers updated to allow  `api.mixpanel.com`

## Steps

### 1. Create GTM Container

1. Go to tagmanager.google.com
2. Create a new container for your library domain
3. Install the GTM snippet [Installation guide](https://github.com/rdeiser/customModule/wiki/Installation#1-add-gtm-loader)

### 2. Add Mixpanel Tag via Template

1. In GTM, go to Templates → Tag Templates → Search Gallery → Mixpanel
2. Use the official Mixpanel Template

### 3. Enable GTM in Primo NDE

Ensure the GTM snippet is loaded before the custom module bootstraps. The snippet in `src/assets/js/custom.js` is loaded via the asset manifest.

### 4. Test in Debug Mode

- Enable GTM Preview mode
- Open Primo NDE in a test view
- Verify tags fire in GTM debug console
- Verify events appear in Mixpanel Live View

## Triggers and Tags

See detailed examples:

- [GTM Triggers & Tags Examples](https://github.com/rdeiser/customModule/wiki/GTM-Triggers-Tags)

## Consent Handling

Wrap GTM initialization behind consent if required. Only initialize Mixpanel after user consent is granted.

## Avoiding Duplicate Tracking

- Native Ex Libris Mixpanel events cover search, facets, full display, and account actions
- Do not create GTM tags for events already emitted natively

## Resources

- [Mixpanel GTM Integration Docs](https://docs.mixpanel.com/docs/tracking-methods/integrations/google-tag-manager)
