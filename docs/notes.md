# Deployment Notes & Challenges

## Environment Used
- **Platform:** GitHub Codespaces (used as a free, reliable alternative after `run.claw.cloud` had DNS issues and Play with Docker was deprecated).
- **OS:** Linux (Containerized dev environment).
- **Tools:** Git `2.56.0`, Docker `29.9.2-2`.

## Issues Encountered & Solutions
1. **Claw Cloud inaccessible (`DNS_PROBE_STARTED`):**
   - *Solution:* Switched to GitHub Codespaces, which provides a built-in Linux terminal with Git and Docker pre-installed.
2. **Play with Docker unavailable:**
   - *Solution:* Used GitHub Codespaces directly from the repository.
3. **Port 8080 not automatically forwarded:**
   - *Solution:* Manually forwarded port `8080` from the **Ports** tab in Codespaces and opened the forwarded URL in the browser.

## Verification
- Container `web-container` built from `my-web-app` ran successfully (`0.0.0.0:8080->80/tcp`).
- Web page rendered correctly displaying student name (`Hady Abu Murad`) and ID (`120242268`).
