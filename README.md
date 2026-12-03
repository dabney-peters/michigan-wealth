# MWAG Website: Read This First

Hey, if you're reading this, you're the new person in charge of the site. Congrats, and don't stress. It's a simple site and this file covers everything I know.

**Live site:** https://michiganwealth.org
**Repo:** `github.com/dabney-peters/michigan-wealth` (branch `main`)
**Hosting:** free, on GitHub Pages. Push to `main` and it's live in about a minute.

Per the constitution, the VP of Marketing maintains the site and renews the domain. The VP of Operations keeps the access record (logins, registrar, etc.).

---

## 1. How I built it (my process)

I'm not a developer. I built the whole site by asking Claude to do it. If you're comfortable coding, edit by hand. If not, do what I did:

1. **Ask Claude for the change.** Be specific: "On the Meetings page, change Oct 9 to a break and put Ryan on risk and insurance Oct 16." Attach what Claude needs (new headshot, updated constitution, the page you want changed). If Claude has the project files, tell it which page.
2. **Tell Claude to send only the files that changed.** Say it every new chat, because Claude doesn't remember between chats. I say: *"Give me only the files you changed, zipped with the folder paths kept (like `associates/index.html`). Don't send the whole site. Also tell me if anything needs deleting."*
3. **Unzip and drop the files into your local copy of the repo**, same folder paths, replacing the old ones. Never replace the whole folder. That's how you lose `CNAME` and `.nojekyll`.
4. **Push it:**
   ```
   git pull
   git add -A
   git commit -m "what you changed"
   git push
   ```
5. **Check michiganwealth.org after a minute** (hard refresh: Ctrl/Cmd+Shift+R). Click through the page you changed. Claude can't open the live site, so you're the final check.

Tips that saved me time:
- Tell Claude to keep screenshots and rebuilds to a minimum. It makes things faster and cheaper.
- When something looks off, send Claude a screenshot and say exactly what's wrong ("the card should be the same size when flipped").
- Claude edits the HTML directly. There's no generator, so edits to one page won't change the others unless you ask.
- Always push small changes, one thing at a time. Easier to undo.

**First-time setup:** install Git, then `git clone https://github.com/dabney-peters/michigan-wealth.git`. Ask me or the current owner for collaborator access.

If you push and it's rejected, run `git pull origin main --no-edit` and push again. If you get an `index.lock` error, delete `.git/index.lock` and retry. CRLF warnings on Windows are harmless. Made a mistake? `git revert HEAD`, then `git push`.

## 2. How the site is organized

Plain HTML and CSS. No framework, no database, no build step.

```
index.html            Home
about/index.html      About
offerings/            What we offer (flip cards)
curriculum/           Curriculum timeline
leadership/           President + VPs (headshots)
associates/           Executive Board Associates + how to apply
meetings/             Weekly meeting info + schedule
contact/              Contact form (opens the visitor's email app, addressed to Hansika)
styles.css            ALL the styling, shared by every page
assets/               Images, logos, background video
sitemap.xml           Pages listed for Google
robots.txt            Tells Google it can index everything
.nojekyll, CNAME      Don't delete these. They live in the repo
```

Things that will break the site if you ignore them:
- **One folder per page** (`about/index.html` gives you `/about/`). Don't rename it to `about.html`.
- **Links and images start with `/`**, like `/assets/lead-jon.jpg`. Keep the slash.
- **The nav and footer are copy-pasted into every page.** If you change one, change all 8 pages (find-and-replace across the folder, or ask Claude to do it).

## 3. Brand

Don't freestyle it. Full guide is in the Claude Project (`mwag_brand_guidelines.pdf`).

| | Hex |
|---|---|
| Navy | `#041C3B` |
| Gold | `#CDAE7C` (light `#E7D5AF`, deep `#B0895A`) |
| Parchment | `#F2EEE2` |

Fonts: Newsreader (headings), Inter (body), IBM Plex Mono (labels). Colors live at the top of `styles.css`, so change them there. Ross and University branding rules apply to the logo and site.

## 4. Stuff you'll change often

- **New officers** (`leadership/index.html`): copy a card, swap name, role, year, major. Add a headshot to `assets/` (square-ish `.jpg`, about 800px wide, under 300 KB) as `lead-firstname.jpg` and point the card at it. Delete departed officers' cards and photos.
- **Weekly schedule** (`meetings/index.html`): edit the dates, topics, speakers. Update the "Where" when the room's confirmed. Don't post a speaker until they've confirmed.
- **Dues and membership text** (`meetings/index.html`): keep it matching the constitution. $35 per semester for all members, confidential waivers, open club, no application to be a member.
- **Associates page** (`associates/index.html`): Associates are **voting Executive Board members** (Art. V). Don't describe them as separate from the board. Ross's BBA Council checks that 2/3 of the Executive Board are Ross students, and a page that says otherwise got us denied once. Update the application link when a new cycle opens.
- **Google Form links** (change everywhere if you replace a form):
  - Interest form `https://forms.gle/tePZriJdqpdEjFZr7`: nav "Join the club," footer, home page.
  - Associate application `https://docs.google.com/forms/d/e/1FAIpQLSfxcXH_PkLWqvRQhAgINyKNLng0cuhYvqEBm5zSMyqAIRRu_Q/viewform`: two buttons on `associates/index.html`.
  - QR codes for the forms are in the Claude Project. Remake them if a link changes.
- **Emails:** the contact form sends to `hansika@umich.edu` (look in the `<script>` of `contact/index.html`). The footer "Email" link is `mwag@umich.edu`. Update both when officers change.
- **Instagram and LinkedIn** in the footer are placeholders (`href="#"`). Swap in real links once the accounts exist.
- **New page:** copy an existing page into a new folder, change the title, description, canonical URL and `og:` tags, add it to the nav and footer everywhere, and add it to `sitemap.xml`.
- **Images:** compress first (squoosh.app). Big files slow the site.

## 5. Google / SEO

Every new or edited page needs:
- a unique `<title>` and meta description (~150 characters) and one `<h1>`
- a `canonical` URL that matches the page
- updated `og:title` and `og:description` (copied pages keep the old ones, and I had a page that said "Meetings" in the share title by mistake)
- an entry in `sitemap.xml`, and alt text on images

We're verified in Google Search Console with a DNS TXT record. **Don't delete that record** at the registrar. After big changes, request indexing and check the sitemap status there. Phrases we want to rank for: University of Michigan wealth management club, financial planning club, CFP pathway.

## 6. Domain and hosting (renew this or the site dies)

- Domain: `michiganwealth.org`
- Registrar: **[FILL IN]**
- Renewal date: **[FILL IN]**
- Account owner: **[FILL IN]**
- DNS points at GitHub Pages, plus the Google TXT record.
- In the repo, Settings → Pages: source `main` / root, custom domain `michiganwealth.org`, Enforce HTTPS on.
- If you move the repo to a club-owned GitHub account, re-add the custom domain in Pages and check DNS.

## 7. Rules to follow

- We're a **Voluntary Student Organization, Ross-affiliated through the BBA Council**. We don't speak for the University or Ross. Keep the footer disclaimer.
- No forms or copy asking for GPA, transcripts, or test scores, and no discriminatory questions (Art. IV §1).
- Don't publish student info beyond officers who agreed to be on the site.
- The repo is public. Never put passwords, keys, or rosters in it.

## 8. Handoff checklist (every term)

1. Add the new VP of Marketing as a **collaborator** on the repo (or transfer it to a club account). Remove old officers.
2. Move the **domain registrar account** to the new owner and update its contact email.
3. Add the new owner in **Google Search Console** (Settings → Users and permissions).
4. Hand over both Google Forms and their response sheets.
5. Update leadership cards, headshots, meeting info, and emails.
6. Do one test commit together so they've pushed at least once.
7. Put credentials in the club's shared transition record, not in this repo.

## 9. When it breaks

| Problem | Fix |
|---|---|
| Page 404s | The folder needs an `index.html`, links end in `/`, and wait 1–2 minutes after pushing. |
| Styles or images missing | Paths must start with `/`. File names are case-sensitive. |
| Old version still showing | Hard refresh, then check the repo's Actions tab for a failed build. |
| Custom domain error | Re-enter the domain in Pages settings, check `CNAME` and DNS. |
| Sitemap "Invalid address" in Search Console | Make sure `.nojekyll` exists and submit `sitemap.xml` exactly. |
| Push rejected | `git pull origin main --no-edit`, then push. |

"The soul of the sluggard craves and gets nothing, while the soul of the diligent is richly supplied." - Proverbs 13:4

*Dabney Peters, founding President*
