# LUMIA | لوميا

Flutter starter for the LUMIA social app.

## Included
- Supabase email sign-in and account creation
- Dark purple/cyan LUMIA interface
- Basic public room directory using `public.lumia_rooms`
- Read-only wallet balance using `public.lumia_wallets`

## Not finished
Live voice audio, gifts and coin transactions, clans, owner administration, messaging, and production security policies are not implemented or verified. This is not yet a production-ready app or a tested APK.

## Configure and run
```bash
flutter pub get
flutter run --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co --dart-define=SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
```

Never put a Supabase service-role key in the mobile app. Configure and test Row Level Security and server-side authorization before using wallets or administrative actions.

## Build Android APK
```bash
flutter build apk --release --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co --dart-define=SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
```
