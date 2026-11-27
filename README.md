<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" width="100%" alt="Eswar Surya Danaboina, Dublin. From the rack to the pipeline: data centre operations, network operations, DevOps, site reliability, cloud and automation.">
</picture>

<p align="center">
  <a href="https://eswarsuryadanaboina.vercel.app/"><b>Portfolio</b></a> ·
  <a href="https://www.linkedin.com/in/eswarsurya76/"><b>LinkedIn</b></a> ·
  <a href="mailto:eswardanaboina@gmail.com"><b>eswardanaboina@gmail.com</b></a> ·
  <a href="https://github.com/eswarsurya/devops-portfolio"><b>All projects</b></a>
</p>

I've worked both ends of the stack. Today I'm on 24x7 shifts on site at an AWS data centre in Dublin (ICTS UK & Ireland), handling alarms, access, tickets and RMA parts with the operations teams. Before that I spent almost four years in DevOps, where I rebuilt release pipelines in Jenkins (releases went from over two hours to about 15 minutes) and shared on-call for 20 to 100 AWS servers.

## Four layers, one system

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg">
  <img src="./assets/stack-light.svg" width="100%" alt="Data centre floor: 24x7 on site at an AWS data centre, alarm monitoring, tickets and escalation, access, RMA. Network: TCP/IP, VLANs, DNS and TLS, VPNs, packet capture, BGP and OSPF in labs, studying JNCIA and CCNA. Platform: on-call for 20 to 100 AWS servers, Linux, Docker, Kubernetes, Prometheus and Grafana. Delivery: Jenkins pipelines, Terraform, Ansible, AI alert triage with human approval.">
</picture>

## Built, broken, fixed

<table>
<tr>
<td width="50%" valign="top">

**[Linux & Network Troubleshooting Lab](https://github.com/eswarsurya/devops-portfolio/tree/main/projects/linux-troubleshooting-lab)**<br>
13 faults broken on purpose and fixed in CI: OOM kills, fd exhaustion, DNS, DROP vs REJECT, packet loss in tshark, expired TLS, a dead upstream.<br>
<sub>strace · tcpdump · tshark · tc netem</sub>

</td>
<td width="50%" valign="top">

**[Hybrid On-Premise Data Centre Lab](https://github.com/eswarsurya/devops-portfolio/tree/main/projects/onprem-platform-lab)**<br>
A private data centre in Docker Compose (MySQL replication, ELK, LDAP, Nginx with TLS, WireGuard) joined to AWS over a Site-to-Site VPN. 40+ end-to-end checks in CI.<br>
<sub>MySQL · WireGuard · AWS VPN · ELK</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[AIOps Triage Agent](https://github.com/eswarsurya/devops-portfolio/tree/main/projects/aiops-triage-agent)**<br>
A Prometheus alert starts an agent that investigates Kubernetes with read-only tools. Any fix it suggests waits for a person to approve it.<br>
<sub>Claude API · Kubernetes · RBAC</sub>

</td>
<td width="50%" valign="top">

**[Jenkins Pipeline with Automatic Rollback](https://github.com/eswarsurya/devops-portfolio/tree/main/projects/jenkins-pipeline)**<br>
Jenkins as code. Every deploy health-checks itself and rolls back; CI ships a broken release on purpose and proves it never reaches production.<br>
<sub>Jenkins JCasC · Docker</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Go Replicated Key-Value Store](https://github.com/eswarsurya/devops-portfolio/tree/main/projects/go-replicated-kv)**<br>
Three nodes, quorum reads and writes, a write-ahead log, SLO burn-rate alerts, a k6 load test and a game day with a written postmortem.<br>
<sub>Go · SLOs · k6</sub>

</td>
<td width="50%" valign="top">

**[Rail Pulse: Irish Rail Monitor](https://github.com/eswarsurya/devops-portfolio/tree/main/projects/rail-pulse)**<br>
Live Irish Rail punctuality run like a production service: an 85% SLO, alerts tested with promtool, and a Grafana dashboard.<br>
<sub>Prometheus · Grafana · SLO</sub>

</td>
</tr>
</table>

The [devops-portfolio](https://github.com/eswarsurya/devops-portfolio) repo has all 16 DevOps projects, each with its own GitHub Actions workflow. Cloud Terraform is tested against mocked providers; I don't claim live deployments I haven't published.

## Right now

- On shift at an AWS data centre in Dublin.
- Studying for Juniper JNCIA-Junos, then Cisco CCNA. Not passed yet; this line changes the day they are.
- Next in the home lab: OpenStack.

## Off shift

I like building projects around things I follow: [Formula 1 race data](https://github.com/eswarsurya/formula1-analytics), Irish Rail punctuality, and EirGrid's carbon intensity ([Grid Signal](https://github.com/eswarsurya/devops-portfolio/tree/main/projects/gcp-grid-signal)). When I'm not doing that, I'm usually playing GTA, PUBG or Call of Duty.

<details>
<summary><b>Education and analytics work</b></summary>

- **MSc Data Analytics (2:1)**, Dublin Business School, 2025–2026. Thesis: [anomaly detection in human-vitals data](https://github.com/eswarsurya/human-vitals-anomaly-detection-thesis) (200,020 records), since turned into a [tested API](https://github.com/eswarsurya/human-vitals-anomaly-api).
- **BTech Computer Science & Engineering**, Vel Tech, Chennai, 2018–2022.
- Other analytics repos: customer-support ticket analytics, Walmart sales (Python and SQL), LSTM time-series anomaly detection, and a Tableau bike-sales dashboard.

</details>

---

<p align="center"><sub>Looking for full-time roles in Ireland in data centre and NOC operations, DevOps, site reliability and cloud · Dublin · eligible to work in Ireland</sub></p>
