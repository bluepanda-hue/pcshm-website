PCSHM website files (for GitHub Pages)

1. GitHub > New repository > name: pcshm-website > Public > Create.
2. In the repo: Add file > Upload files > drag in EVERYTHING from this folder
   (index.html, CNAME, .nojekyll, robots.txt, sitemap.xml, favicon.svg and the img folder) > Commit changes.
3. Settings > Pages > Source: Deploy from a branch > Branch: main, folder /(root) > Save.
4. Same page > Custom domain: pcshm.com > Save.
5. At Domains.co.za > DNS for pcshm.com:
   - delete old parking-page A records
   - add 4 A records for @ : 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - add CNAME  www  ->  bluepanda-hue.github.io
   - do NOT touch MX or other email records
6. Wait (up to 24 hours), then Settings > Pages > tick "Enforce HTTPS".
