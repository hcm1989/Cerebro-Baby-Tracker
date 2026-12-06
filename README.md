# Cerebro — Baby & Mother Tracker

**Offline-first Flutter app** for tracking baby care and mother activities, with optional family sharing.

Cerebro helps parents record feeding, sleep, diapers, weight, growth, milestones, vaccines, appointments, and mother meals/water/walks/sleep. Data is stored locally first (Hive). When you sign in, it can optionally sync with a shared family using Supabase.

Unsigned-in mode keeps everything local on the device. No Firebase. Photos stay on the device. GPS walks are saved as records (not live-streamed).

## Main Features

- Baby profile (name, birth date, optional sex, due date, gestational weeks)
- Age display with corrected age for preterm babies
- Quick action buttons: Feeding, Sleep, Diaper, Weight, Water
- Notes, symptoms, medications, and health shortcuts
- Daily summary with next feeding and next sleep predictions
- Local reminders (feeding interval, weigh the baby, medication, vaccines/appointments)
- Growth tracking with approximate WHO-style percentiles
- Milestones with optional on-device photos
- Vaccines and appointments with optional local reminders
- Mother tracking: meals (with optional kcal), water, walks, and sleep
- History view for any day, with totals and caregiver attribution when synced
- Light, dark, and night mode
- Optional family sharing via invite code (Supabase Auth)

## Technology

- **Flutter** (Dart)
- **Hive** for local storage
- **Supabase** for optional authentication and family sync
- Offline-first architecture

## How to Run

Local only (no cloud):

```bash
flutter pub get
flutter run
```

With family sharing:

```bash
flutter run --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co --dart-define=SUPABASE_ANON_KEY=YOUR_ANON_KEY
```

Never hardcode secrets. Use environment variables or `--dart-define`.

## Project Structure

The original private development repository is available at:

**[cerebro](https://github.com/hcm1989/cerebro)**

## Project Photos

> Screenshots and photos of the app will be added here.

<!-- 
Example:
![Home Screen](images/home.png)
*Home screen with quick action buttons and daily summary.*
-->

## Notes

- This is an offline-first app. Local data stays on the device.
- Family sharing is optional and requires a Supabase project.
- Predictions and percentiles are approximate and not medical advice.
- Quiet hours (22:00–07:00) skip some alerts; medication alerts still fire.

---

*Developed by Hélder Mateus*
