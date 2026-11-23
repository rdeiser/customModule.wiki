# Alma CSP Header Configuration

This page documents required Content Security Policy updates for Mixpanel and Google Tag Manager in Primo NDE.

## Required Domains

Add the following to Alma CSP allow list:

### Google Tag Manager
- `https://www.googletagmanager.com`
- `https://www.google.com`

### Mixpanel
- `https://api.mixpanel.com`
- `https://cdn.mxpnl.com`
- `https://mixpanel.com`

## Script Sources

Allow script execution from:
- `https://www.googletagmanager.com/gtm.js`
- `https://cdn.mxpnl.com/libs/mixpanel-2-latest.min.js`

## Connect Sources

Allow connections to:
- `https://api.mixpanel.com`
- `wss://api.mixpanel.com`

## Steps

*Section to be completed with specific Alma admin console steps.*

1. Log into Alma Admin
2. Navigate to Configuration → Content Security Policy
3. Add domains above
4. Save and test

## Testing

After updating CSP:
1. Load Primo NDE with custom module
2. Verify GTM loads without CSP errors in browser console
3. Verify Mixpanel events fire
4. Check network tab for blocked requests

## References

- [Installation Guide](Installation.md#4-update-alma-csp-header-config)
