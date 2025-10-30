
BrainCalc - Complete static site (modern blue theme)
Files:
- index.html
- /assets/css/style.css
- /assets/js/main.js
- /calculators/*.html (15 calculator pages)
- sitemap.xml
- robots.txt

How to deploy (Cloudflare Pages):
1. Create a public GitHub repository named e.g. 'braincalc-site'.
2. Upload all files and folders to the repository root (use GitHub web upload or git).
3. Go to https://pages.cloudflare.com/ and 'Create a project' -> Connect to GitHub -> select your repo.
4. Set Framework preset: None. Build command: (leave blank). Build output directory: /
5. Deploy. After initial deploy, add custom domain braincalc.dpdns.org in Pages -> Custom domains -> follow CNAME verification.
6. Add CNAME: Name: braincalc  Content: <your-project>.pages.dev  TTL: Auto
7. Wait for DNS propagation. Site will be accessible at https://braincalc.dpdns.org

Notes:
- Each calculator page includes a 'How to use' guide and example text.
- No tracking, no social links.
- For best SEO, add 300-700 words of unique content to high-value pages (mortgage, loan, emi, tax).
