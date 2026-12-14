# CAR group map

A password-protected, zoomable org chart of Cambridge Applied Research and its companies.

The chart in `index.html` is encrypted with AES-256 (the key is derived from the password with PBKDF2-SHA256, 600,000 rounds). The password is not stored anywhere in this repository. The browser unlocks the page only when someone enters the right password.

## Publish on GitHub Pages

1. On github.com, create a new repository, for example `car-group-map`.
2. Choose **Add file → Upload files**, drag in `index.html` and this `README.md`, then select **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then select **Save**.
4. After a minute or two the page is live at `https://<your-username>.github.io/car-group-map/`. The link also appears at the top of the Pages settings.

On a free GitHub account, Pages works only on public repositories. That is fine here because the file holds only the encrypted chart. Paid plans (Pro, Team, Enterprise) can also publish from a private repository.

## Good to know

- Anyone can download the encrypted file and try passwords offline, so a short password is easy to guess. Use a longer passphrase for anything sensitive, and rebuild the page with it.
- **Stay signed in on this device** keeps the unlock key in that browser only. Clear the site's data to sign out.
- Post-its added with **+ Add post-it** are saved in each person's own browser on this GitHub page, so other people will not see them. GitHub Pages has no server to share them. The claude.ai version of the map shares added post-its with everyone who can open it.
- Do not upload the unencrypted version of the chart to a public repository.
- To change the chart or the password, rebuild `index.html` and upload it again in place of the old one.
