# Deployment & Publication Strategy

**Project:** 2026: Building Verifiable Governance for AI  
**Repository:** `raulrodriguezmesia-blip/2026-building-verifiable-governance`  
**Pages URL:** https://raulrodriguezmesia-blip.github.io/2026-building-verifiable-governance/  
**Submission:** Handshake Learn 2026 Year in Review Challenge  
**Deadline:** December 18, 2026 at 11:59 p.m. PT

This plan covers deployment, publishing, validation, and submission only.  
The manifesto HTML (`index.html`) is frozen and is not modified here.

---

## 1. Deployment strategy

| Item | Choice |
|------|--------|
| Host | GitHub Pages (public, free) |
| Source branch | `main` (root `/`) |
| Build step | None (static HTML) |
| Framework | None (Tailwind CDN + Google Fonts) |
| Public URL | https://raulrodriguezmesia-blip.github.io/2026-building-verifiable-governance/ |
| Domain | GitHub Pages subdomain (no custom domain needed) |
| Fallback | Also works as local `index.html` if Pages fails |

GitHub Pages serves `index.html` at the repository root automatically. No CI/CD workflow is required.

---

## 2. Repository structure

```
2026-building-verifiable-governance/
├── index.html          # Frozen editorial manifesto (only page)
├── README.md           # Project description + format + controls
├── DEPLOYMENT.md       # This file (deployment & submission plan)
└── .git/
```

No `assets/`, no build output, no framework folders. Single-page deployment.

---

## 3. Exact Git commands

Run from inside `C:\Users\Administrador\Documents\GitHub\2026-building-verifiable-governance\`:

```powershell
# Initialize local repository (already done once)
git init
git add index.html README.md DEPLOYMENT.md
git commit -m "chore: add deployment docs for manifesto site"
git branch -M main

# Create public GitHub repository and push
gh repo create raulrodriguezmesia-blip/2026-building-verifiable-governance --public --source=. --push
```

Verify remote:

```powershell
git remote -v
git status
```

---

## 4. GitHub Pages configuration steps

1. Go to: https://github.com/raulrodriguezmesia-blip/2026-building-verifiable-governance/settings/pages
2. **Build and deployment** → **Source**: select *Deploy from a branch*
3. **Branch**: `main` / **Folder**: `/ (root)`
4. Click **Save**.
5. Wait for the build (usually under 1 minute). Pages will show a green checkmark and the live URL:
   `https://raulrodriguezmesia-blip.github.io/2026-building-verifiable-governance/`

To confirm the Pages build succeeded:

```powershell
gh api repos/raulrodriguezmesia-blip/2026-building-verifiable-governance/pages --jq '.html_url, .status'
```

---

## 5. Validation checklist before submission

Open the live URL in an incognito/private window and check:

- [ ] Loads without console errors (open DevTools → Console).
- [ ] All 7 sections reachable via pill navigation and arrow keys.
- [ ] Essay mode scrolls continuously; Slides mode focuses one section at a time.
- [ ] Print / PDF button renders clean print layout.
- [ ] No horizontal overflow on mobile width (375px).
- [ ] Text readable at arm's length; nothing cut off at slide edges.
- [ ] Act V · Validation paragraph present and unchanged.
- [ ] Closing line present: *"I started the year building AI systems. I ended the year building trust."*
- [ ] Meta tags (Open Graph / Twitter) present for link previews on LinkedIn.

---

## 6. Handshake submission checklist

Submit at the Handshake Learn mission page before **December 18, 2026, 11:59 p.m. PT**:

- [ ] Public URL: `https://raulrodriguezmesia-blip.github.io/2026-building-verifiable-governance/`
- [ ] Format selected: Landing page (single-page editorial manifesto)
- [ ] One-line description: *"An editorial manifesto on how four 2026 AI governance explorations converged around verifiable trust."*
- [ ] Link opens in incognito window for a stranger.
- [ ] Link shared to LinkedIn with the public URL.

---

## 7. Suggested LinkedIn sharing text (short version)

My 2026, in one question:

"How do we make AI systems trustworthy?"

I spent the year answering it from four angles — decisions, actions, memory, and evaluation — and distilled it into a thesis:

"Intelligence determines what an agent can do. Governance determines whether people will trust it."

Published as an editorial manifesto for the Handshake Learn 2026 Year in Review Challenge.

Read it here:
https://raulrodriguezmesia-blip.github.io/2026-building-verifiable-governance/

---

## 8. Suggested portfolio description (2–3 sentences)

A single-page editorial manifesto tracing how four AI governance projects — GhostProof, Runtime Sentinel, Mnemosyne, and EROS AI — converged around one thesis: intelligence determines what an agent can do; governance determines whether people will trust it. Built as a frozen HTML editorial piece for the Handshake Learn 2026 Year in Review Challenge, with essay and slide reading modes and print export.
