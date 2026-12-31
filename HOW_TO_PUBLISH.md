# Putting the website online with GitHub Pages

1. **Put in your email.** In PowerShell, from the project folder, with your own address in the first line:

       $mail = "you@example.com"
       foreach ($f in "website\index.html", "website\privacy.html") { $p = (Resolve-Path $f).Path; [IO.File]::WriteAllText($p, [IO.File]::ReadAllText($p).Replace("YOUR_EMAIL", $mail)) }

2. On github.com make a new **public** repository called `pocket-yoyo`.
3. **Add file > Upload files**: drag in everything **inside** the `website` folder (not the folder itself).
   `index.html` must be at the top level. Then **Commit changes**.
4. **Settings > Pages**: Source "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
5. After a minute or two:
   - Website: `https://YOUR_GITHUB_NAME.github.io/pocket-yoyo/`
   - Privacy policy, for Play Console: `https://YOUR_GITHUB_NAME.github.io/pocket-yoyo/privacy.html`

Open both in a private window to check that anyone can see them.
Leave this file out if you like; the site doesn't need it.
