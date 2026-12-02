# SRE: Site Reliability Engineering
 
SRE means making sure an application or website runs smoothly, stays available, and doesn't go down frequently.
 
**(or)**
 
SRE (Site Reliability Engineering) is a practice of applying software engineering and automation to IT operations to ensure applications and systems are reliable, available, stable, and perform efficiently.
 
Imagine you have an online shopping application:
 
- Users should be able to access the website 24/7.
- The website should load quickly.
- If a server crashes, the application should recover quickly.
- If traffic increases, the infrastructure should handle it.
- If something goes wrong, the issue should be detected and fixed quickly.
SRE engineers are responsible for making these things happen.
 
**Reliability:** Reliability means how consistently an application or system works without failures.
 
---
 
## SRE vs DevOps
 
| DevOps Engineer | SRE Engineer |
|---|---|
| Focuses on development and operations collaboration | Focuses on system reliability and availability |
| Builds CI/CD pipelines | Ensures deployments don't affect reliability |
| Automates infrastructure | Automates operations and incident recovery |
| Deploys applications | Keeps applications healthy after deployment |
| Manages infrastructure | Monitors performance, availability and stability |
 
---
 
## Observability
 
Observability means understanding what is happening inside an application or system by looking at the data it generates.
 
**Tools:** Prometheus, Grafana, ELK Stack, Loki, Jaeger, OpenTelemetry
 
---
 
## Monitoring: Finding Problems
 
Monitoring means continuously checking the health and performance of your application.
 
For example:
 
- Is CPU usage high?
- Is memory usage increasing?
- Are pods restarting?
- Is the application down?
- Are API requests failing?
**Goal:** Identify problems as early as possible.
 
**Tools:** Prometheus, Grafana, AWS CloudWatch, Datadog, Zabbix, Nagios
 
---
 
## Reliability: Keeping the Application Stable
 
Reliability means ensuring that your application works consistently without frequent failures.
 
For example:
 
- Application should not go down frequently.
- If a pod crashes, it should recover.
- Application should handle increased traffic.
- Database connections should work properly.
- Downtime should be minimized.
**Goal:** Keep the application running smoothly.
 
**Tools:** Kubernetes, Terraform, Ansible, Jenkins, Argo CD
 
---
 
## How Monitoring, Observability and Reliability Fit Together
 
Monitoring and observability help us improve application reliability. Monitoring detects issues, observability helps identify their root causes, and we use those insights to fix problems, prevent recurring failures, and maintain application availability.
 
- **Monitoring:** Detects problems in the application.
- **Observability:** Helps us understand why those problems are happening.
- **Reliability:** We use that information to fix issues, prevent repeated failures, and keep the application stable.
---
 
## SLI, SLO, SLA
 
### SLI: Service Level Indicator
 
An SLI is a measurement that tells us how well our application or service is performing.
 
*(Example: how fast our application is running.)*
 
### SLO: Service Level Objective
 
An SLO is a target that we set for our application's performance or reliability.
 
In simple words: SLO tells us how well we want our application to perform.
 
### SLA: Service Level Agreement
 
An SLA is a formal agreement between a service provider and a customer that defines the expected service level and what happens if the commitment is not met.
 
In simple words: SLA tells customers what level of service they can expect and what compensation or remedy they may receive if the agreement is violated.
 
---
 
## Error Budget
 
Error Budget is the amount of downtime or failure that an application can afford within a given period while still meeting its SLO.
 
---
 
## Prometheus
 
Prometheus is a free and open-source monitoring and alerting tool used to monitor applications, servers, containers and Kubernetes clusters.
 
For example, if your application is running on AWS EKS, Prometheus can help you monitor:
 
- CPU usage of Kubernetes nodes.
- Memory usage of pods.
- Number of running and failed pods.
Prometheus follows a **pull-based** monitoring model.
 
### Prometheus Architecture / Components
 
1. **Node Exporter:** Collects Linux system metrics like CPU, RAM, disk and network usage, and exposes them through the `/metrics` HTTP endpoint.
2. **Prometheus Server:** Periodically contacts Node Exporter based on the configured scrape interval. It stores the collected metrics in its TSDB (Time Series Database), along with timestamps.
3. **Alertmanager:** Receives alerts from Prometheus and sends notifications through configured channels like Email, Slack or PagerDuty.
4. **PromQL:** A query language used to communicate with Prometheus and collect data stored in the database.
5. **Push Gateway:** Receives metrics from short-lived batch jobs and makes them available for Prometheus to scrape.
6. **Service Discovery:** Automatically identifies monitoring targets such as Kubernetes pods, services and EC2 instances.
7. **Grafana:** Visualizes metrics collected by Prometheus through dashboards, graphs and charts.
8. **Blackbox Exporter:** Monitors the availability and response time of endpoints using HTTP, HTTPS, DNS and TCP probes.
9. **MySQL Exporter:** Collects and exposes MySQL database performance and status metrics.
10. **Kube-state-metrics:** Exposes Kubernetes object-state metrics such as pod status, deployment replicas and node conditions.
11. **cAdvisor:** Collects container resource usage metrics such as CPU and memory.
 
