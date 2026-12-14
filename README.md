# 🚀 HyperTech Solutions (`hypertech-solutions`)

**Custom Software Development, Full-Stack Web Applications & Workflow Automation**

[![Live Site](https://img.shields.io/badge/Live_Site-business.yeshwanth.net-4f46e5?style=flat-square&logo=vercel&logoColor=white)](https://business.yeshwanth.net/)
[![HTML5](https://img.shields.io/badge/HTML5-e34f26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38bdf8?style=flat-square&logo=tailwindcss&logoColor=black)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/Yeshwanth-kr/hypertech-solutions/actions)
[![Lighthouse](https://img.shields.io/badge/Lighthouse-4x100-10b981?style=flat-square&logo=lighthouse&logoColor=white)](https://pagespeed.web.dev/)

Official web presence for **HyperTech Solutions**, an independent software engineering practice founded by V Yeshwanth Krishna specializing in custom full-stack web applications, enterprise internal portals, and automated workflow pipelines.

🔗 **Live Website:** [business.yeshwanth.net](https://business.yeshwanth.net/)

---

## ✨ Key Highlights

* **Zero-Build Static Architecture:** Lightweight semantic HTML5 styled with Tailwind CSS and Inter typography for instant First Contentful Paint and near-zero runtime overhead.
* **Complete Legal & Policy Pages:** Includes dedicated [Privacy Policy](https://business.yeshwanth.net/privacyPolicy) and [Terms & Conditions](https://business.yeshwanth.net/termsandconditions) pages with clean URL routing.
* **SEO & Agentic Discovery Ready:** Configured with `ProfessionalService` JSON-LD structured data, Open Graph/Twitter cards, `sitemap.xml`, `robots.txt`, `llms.txt`, and an ARD v0.91 `.well-known/ard.json` manifest.
* **Containerized & Automated:** Ships with a hardened `nginx:stable-alpine` Docker setup and GitHub Actions CI/CD deploying directly to Vercel with Trivy security scanning and Lighthouse CI audits.

---

## 📂 Project Structure

```text
hypertech-solutions/
├── .github/
│   ├── workflows/                      # Schema validation, Trivy scan, Vercel deploy & Lighthouse CI
│   └── dependabot.yml                  # Automated weekly GitHub Actions & Docker image updates
├── .well-known/
│   └── ard.json                        # Agentic Resource Discovery (ARD v0.91) manifest
├── apple-touch-icon.png                # iOS home screen icon (180x180)
├── docker-compose.yml                  # Local container orchestration with healthcheck
├── Dockerfile                          # Hardened Nginx static production container build
├── favicon-96x96.png                   # High-DPI PNG favicon
├── favicon.ico                         # Multi-size legacy ICO favicon
├── index.html                          # Main landing page, SEO metadata & JSON-LD schema
├── llms.txt                            # LLM & AI agent documentation
├── privacyPolicy.html                  # Privacy Policy page
├── robots.txt                          # Crawler directives
├── site.webmanifest                    # Web App Manifest
├── sitemap.xml                         # XML sitemap
├── termsandconditions.html             # Terms & Conditions page
├── vercel.json                         # Clean URLs, manual Git deploy & security/CORS headers
├── web-app-manifest-192x192.png        # PWA maskable icon (192x192)
└── web-app-manifest-512x512.png        # PWA maskable icon (512x512)
```

---

## 🚀 Local Preview & Docker Deployment

### Local Static Server

```bash
git clone https://github.com/Yeshwanth-kr/hypertech-solutions.git
cd hypertech-solutions
npx serve .
```

### Docker Deployment

```bash
# Using Docker Compose
docker compose up -d --build

# Or using Docker CLI directly
docker build -t hypertech-solutions:latest .
docker run -d -p 8080:80 --name hypertech-solutions hypertech-solutions:latest
```

The site will be available at `http://localhost:8080`.

---

## ⚙️ CI/CD & Quality Automation

* **Pull Request & Push Checks:** Every commit validates JSON-LD structured data, `site.webmanifest`, and `.well-known/ard.json`, and runs a Trivy filesystem vulnerability scan.
* **Production Pipeline:** Merges to `main` deploy to Vercel via CLI and run automated **Lighthouse CI** audits against `https://business.yeshwanth.net/`.
* **Branch Protection:** `main` is protected by a strict ruleset requiring up-to-date branches and passing status checks before merging.

---

## 📞 Contact & Author

**V Yeshwanth Krishna** — Founder, HyperTech Solutions  
* Business Email: [business@yeshwanth.net](mailto:business@yeshwanth.net)  
* Portfolio: [yeshwanth.net](https://yeshwanth.net)  
* GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)  
* LinkedIn: [linkedin.com/in/yeshwanth-kr](https://linkedin.com/in/yeshwanth-kr)