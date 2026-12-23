# Puzzle Pig

Kids' chores and savings PWA by CleartrackApps. Kids do chores, earn money and split it between Save, Spend and Give jars, with a goal photo that reveals as they save. Parents approve from a PIN-protected dashboard, and family phones sync.

- **Live app:** https://cleartrackapps.com/puzzle-pig/
- **Demo repo:** https://github.com/rapunzlnflt-afk/puzzle-pig-demo

## Files

| Path | Purpose |
|------|---------|
| `app.html` | The app |
| `index.html` | Entry page |
| `sw.js` | Service worker (network-first for the app page) |
| `supabase/migrations/` | Database changes for family sync |
| `scripts/supabase_keep_alive.sh` | Daily ping that keeps the Supabase project from pausing |

## Release

1. Bump `PP_SW_VERSION` in `sw.js`.
2. Push to `main`. GitHub Pages deploys it.
3. Apply any Supabase migrations separately.

All CleartrackApps apps and demos share the cleartrackapps.com origin, so they share one browser storage area. Keep storage and cache names unique to this app.
