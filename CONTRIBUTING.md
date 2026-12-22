# Contributing

Bug fixes, clearer docs and new examples are welcome. For a new example, open an issue first.

Before opening a pull request, run these in the app you changed:

```bash
npm ci
npm run lint
npm run typecheck
npm test
npm run build
```

- Never commit `.env.local` or real keys. If a key leaks, revoke it straight away.
- The Zeno client and feed parser live in `examples/retro-podcasts/supabase/functions/_shared/`. Change them there first, then copy them to `examples/retro-radio/lib/`, keeping the comment at the top of each copy.
