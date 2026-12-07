# Designwala Call Sync

Rebranded and patched call-log sync app for Tech Cluster / DesignWala (Indore).

Derived from [MarkoBL/AndroidCallLogSync](https://github.com/MarkoBL/AndroidCallLogSync)
(GPL-3.0). This fork keeps the original LICENSE and marks all changes below.

## Changes from upstream

1. **Branding** — app name `Designwala Call Sync`, Designwala navy/gold/blue
   colours (`assets/brand/brand.json`), Designwala logo as launcher icon and
   toolbar logo. Application id `com.designwala.callsync`.
2. **SIM slot in payload** — each call log entry now includes `SIM`, the physical
   SIM slot index (0 or 1), resolved from `subscription_id` through
   `SubscriptionManager`. This lets the server keep logs from only one SIM.
   Use `?sim=<slot>` on the endpoint URL to filter.
3. **UI freeze fix** — the endpoint test no longer joins the network thread on
   the UI thread, so a phone with a long call history does not freeze/close.
   Background worker joins as before.
4. Build fixes — removed dead `jcenter()`, Gradle/AGP unchanged.

## Endpoint

```
https://script.google.com/macros/s/<DEPLOYMENT_ID>/exec?sim=1
```

`sim` is optional; omit it to receive both SIMs.

## Privacy

The app only posts call logs to the endpoint configured in Settings. No other
data is collected. The server stores aggregate-only data for the dashboard.

## Build

GitHub Actions workflow `.github/workflows/build-apk.yml` builds a debug APK on
push / manual dispatch. Download the artifact `designwala-call-sync-apk`.
