# Custom domain — www.PhysicsFuture.com

Your GitHub site default URL:

**https://pvyassurendra-sketch.github.io/physics-future/**

Custom domain lets visitors use:

**https://www.physicsfuture.com**

---

## Step 1 — GitHub (you are here)

1. Repo **physics-future** → **Settings** → **Pages**
2. Under **Custom domain**, type:

   ```
   www.physicsfuture.com
   ```

3. Click **Save**
4. Wait for **DNS check** (can take up to 24–48 hours; often 1–2 hours)
5. When ready, turn on **Enforce HTTPS**

The file `CNAME` in this project already contains `www.physicsfuture.com` — keep it in the repo when you upload.

---

## Step 2 — Domain registrar (GoDaddy, Namecheap, etc.)

Log in where you bought **physicsfuture.com** → **DNS** / **Manage DNS**.

### Fix: InvalidARecordError (www must be CNAME, not A)

GitHub error: *"www.physicsfuture.com is set up as an A record"*.

**Do this:**

1. Find any **A record** where **Host/Name** is `www` → **Delete it**.
2. Find any **AAAA record** for `www` → **Delete it** (if present).
3. Add **one CNAME record**:

| Type  | Name / Host | Value / Points to (TTL: default or 1 hour) |
|-------|-------------|---------------------------------------------|
| CNAME | `www`       | `pvyassurendra-sketch.github.io`            |

**Do not** put `https://` or `/` in the value.  
**Do not** use an IP address for `www` — only the CNAME above.

4. Save DNS. Wait 15 minutes–2 hours.
5. GitHub → **Settings** → **Pages** → **Check again** (or remove custom domain, Save, re-enter `www.physicsfuture.com`, Save).

### For www (required) — correct setup

| Type  | Name / Host | Value / Points to              |
|-------|-------------|--------------------------------|
| CNAME | `www`       | `pvyassurendra-sketch.github.io` |

### For root domain only (physicsfuture.com without www)

Use **A records** only on **`@`** (not on `www`):

| Type | Name | Value           |
|------|------|-----------------|
| A    | @    | 185.199.108.153 |
| A    | @    | 185.199.109.153 |
| A    | @    | 185.199.110.153 |
| A    | @    | 185.199.111.153 |

In GitHub Pages, you can also set **physicsfuture.com** as a second custom domain and enable redirect to www.

---

## Step 3 — Test

Open in browser:

- https://www.physicsfuture.com  
- https://pvyassurendra-sketch.github.io/physics-future/ (should still work)

Both should show your site. Use **www.physicsfuture.com** in Google Search Console and WhatsApp.

---

## Step 4 — Google Search Console

Add property: `https://www.physicsfuture.com` (not the github.io URL).

Submit sitemap:

```
https://www.physicsfuture.com/sitemap.xml
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| **InvalidARecordError** — www uses A record | Delete **A** (and **AAAA**) for `www`; add **CNAME** `www` → `pvyassurendra-sketch.github.io` |
| “Domain’s DNS record could not be verified” | Wait longer; confirm CNAME only for `www` |
| HTTPS not available | Wait until DNS is green in GitHub, then enable Enforce HTTPS |
| 404 on custom domain | Ensure `index.html` is at repo root; Pages source = main branch / root |
| Wrong site shows | Remove old CNAME/A records pointing elsewhere |

---

## Your links

| Purpose | URL |
|---------|-----|
| GitHub Pages (default) | https://pvyassurendra-sketch.github.io/physics-future/ |
| Custom domain (after DNS) | https://www.physicsfuture.com |
| Repo | https://github.com/pvyassurendra-sketch/physics-future |
