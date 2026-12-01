# ⚡ ZeroSub Repurposer (1-to-4 Content Engine)

Turn **1 rough note** into **4 platform-ready drafts** (X, Threads, Substack, YouTube Shorts) — **100% local, zero monthly subscriptions**.

## Quick Deploy (GitHub Pages — $0)
1. Create a new public repository on GitHub (e.g. `zerosub-repurposer`).
2. Upload `index.html` and `README.md` (keep `pro-kit/` private locally—that's the paid product!).
3. Go to **Settings → Pages → Source: `Deploy from a branch` → `main` / `/ (root)` → Save**.
4. Your live tool URL will be `https://<your-username>.github.io/zerosub-repurposer/`.

## Connect Waitlist Emails (Free, No Backend Needed)
1. Sign up at [Formspree](https://formspree.io) or [Tally](https://tally.so) with your dedicated Gmail.
2. Create a form and copy your form endpoint URL (e.g. `https://formspree.io/f/xxxxxxx`).
3. Update the `#waitlistForm` submit handler in `index.html` to `fetch()` that URL so early-bird leads land directly in your Gmail.
