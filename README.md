<div align="center">
  <img src="./assets/generated/galaxy-header.svg" width="850" alt="Skillset"/>
</div>
<br/>
<div align="center">
  <a href="https://mel000000.github.io/skill-radar">
    <img src="./assets/generated/tech-stack.svg" width="850" alt="Tech Stack"/>
  </a>
</div>
<br/>
<br/>

Full-stack developer with a focus on **system observability, performance engineering, and CI/CD automation**.
I build things, instrument them, break them deliberately, and watch what happens.

---

### 🔨 What I've built

**[Authentication-User-Dashboard-App](https://github.com/Mel000000/Authentication-User-Dashboard-App)** a production-style auth system, [live on Render](https://authentication-user-dashboard-app.onrender.com): JWT in httpOnly cookies, bcrypt, reCAPTCHA v2, email verification, Cloudinary CDN, double-submit CSRF protection, Redis-backed rate limiting, and Zod input validation. Covered by Playwright E2E tests running in GitHub Actions CI.

**[observability-platform](https://github.com/Mel000000/observability-platform)** a Docker Compose observability backend for the [Authentication User Dashboard App](https://github.com/Mel000000/Authentication-User-Dashboard-App): OpenTelemetry Collector routes metrics to Prometheus and traces to Tempo, visualized in Grafana with a live dashboard tracking RED metrics (throughput, p50/p95/p99 latency) and auth security events, logins, invalid credentials, CSRF blocks, rate-limit hits. Logs pipeline to Loki is wired up but not yet fed by the app. Next: get logs flowing end-to-end, then a deliberate fault-injection phase, introduce a slow endpoint, watch the alert fire, observe the recovery.

**[weweb-cloudflare-ci](https://github.com/Mel000000/weweb-cloudflare-ci)** a production CI/CD pipeline built for a family startup. 54-second end-to-end deploys with dependency caching, rollback visibility, and full commit traceability. Later open-sourced as the first public template for WeWeb + Cloudflare Pages.

---

### 🎯 Currently

- **Building:** Wiring application logs into the observability stack, then a deliberate fault-injection phase to test alerting end-to-end
- **Learning:** OpenTelemetry · Prometheus · Grafana · TypeScript · C++ 
- **Writing:** Dev.to posts on debugging, monitoring, and what the metrics actually mean

---

### 🔍 Open to Opportunities

Looking for an **internship or Werkstudent role starting summer 2027**, ideally in Austria.
Particularly interested in:
- Observability, APM, and platform engineering
- Backend performance and system health
- Full-Stack development
- Teams where I can learn from experienced engineers while contributing something real

<br/>
<br/>

<div align="center">
  <a href="mailto:melina.reisinger07@gmail.com">
    <img src="https://img.shields.io/badge/-Email-080c14?style=for-the-badge&logo=gmail&logoColor=00d4ff" alt="Email"/>
  </a>
  <a href="https://www.linkedin.com/in/melina-reisinger-093964314/">
    <img src="https://img.shields.io/badge/-LinkedIn-080c14?style=for-the-badge&logo=linkedin&logoColor=a78bfa" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/mel000000">
    <img src="https://img.shields.io/badge/-GitHub-080c14?style=for-the-badge&logo=github&logoColor=ffb020" alt="GitHub"/>
  </a>
</div>
<br/>
