# K3d SRE Lab: Prometheus and Grafana on GitHub Codespaces

In this lab we create a small Kubernetes cluster (**k3d**) inside a **GitHub Codespace**, then install **Prometheus** and **Grafana** on it using **Helm**.

> **Copy commands:** every command is in its own grey box (`bash`). On GitHub, hover over the box and click the **copy icon** at the top-right, then paste it in the terminal.

> In every screenshot, the **red boxes with numbers** show what to click or look at, in order (1, 2, 3...).

**Files in this repo**

| File | What it is |
|---|---|
| `prometheus-values.yaml` | Settings for the Prometheus Helm chart (`kube-state-metrics` enabled) |
| `grafana-values.yaml` | Settings for the Grafana Helm chart (Prometheus datasource) |
| `sre.md` | SRE theory notes |

---

## Part 1: Create the Codespace

### Step 1: Open the Codespaces menu
Open your repo on GitHub, click the green **Code** button, and choose the **Codespaces** tab. Then click **Create codespace on main**.

1. **Code** button
2. **Codespaces** tab
3. **Create codespace on main**

![preview](docs/screenshots/01-code-codespaces.png)

### Step 2: Choose the machine size (optional but recommended)
By default you get a 2-core machine. A Kubernetes cluster runs better on **4 cores**, so we change it. Click the **...** menu, then **Manage codespaces**.

1. **...** (three dots) menu
2. **Manage codespaces**

![preview](docs/screenshots/02-manage-codespaces.png)

### Step 3: Configure and create
On the "Your codespaces" page, click the small arrow next to the green button and choose **Configure and create codespace**.

1. Dropdown arrow
2. **Configure and create codespace**

![preview](docs/screenshots/03-configure-codespace.png)

### Step 4: Pick 4-core and create
Keep the branch as `main`, select **4-core** as the machine type, and click **Create codespace**.

1. **Machine type: 4-core**
2. **Create codespace**

![preview](docs/screenshots/04-machine-type.png)

### Step 5: Codespace is ready
VS Code opens in the browser. The **Terminal** tab at the bottom is where we run all commands.

1. **Terminal** tab
2. The prompt where we type commands

![preview](docs/screenshots/05-codespace-terminal.png)

---

## Part 2: Create the k3d cluster

### Step 6: Install k3d and create a 3-node cluster
This installs k3d, then creates a cluster named `sre-lab` with **1 server (control plane)** and **2 agents (workers)**.

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
k3d cluster create sre-lab --servers 1 --agents 2 --wait
kubectl get nodes
docker ps
```

What to check:
1. The install command ran
2. `kubectl get nodes` shows **3 nodes, all `Ready`**
3. `docker ps` shows the nodes running as Docker containers (k3d runs Kubernetes inside Docker)

![preview](docs/screenshots/06-k3d-cluster-created.png)

---

## Part 3: Install Prometheus with Helm

### Step 7: Add the Helm repositories
Helm needs to know where the charts live. If you skip this you get `Error: repo prometheus-community not found`.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

Expected output:

```text
"prometheus-community" has been added to your repositories
"grafana" has been added to your repositories
...Successfully got an update from the "grafana" chart repository
...Successfully got an update from the "prometheus-community" chart repository
Update Complete. Happy Helming!
```

### Step 8: Create the namespace
We keep all monitoring pods in a namespace called `monitoring`.

```bash
kubectl create ns monitoring
```

```text
namespace/monitoring created
```

### Step 9: Install Prometheus (kube-state-metrics = true)
Run this from the folder that contains the values file (our repo root). `prometheus-values.yaml` contains:

```yaml
kube-state-metrics:
  enabled: true
```

```bash
helm upgrade --install prometheus prometheus-community/prometheus \
  --namespace monitoring \
  -f prometheus-values.yaml
```

```text
NAME: prometheus
NAMESPACE: monitoring
STATUS: deployed
REVISION: 1
```

> Tip: if you see `open ...prometheus-values.yaml: no such file or directory`, you are using the wrong path. Run `pwd` and `ls` to check where the file is.

### Step 10: Check the Prometheus pods

```bash
kubectl get po -n monitoring
```

```text
NAME                                            READY   STATUS    RESTARTS   AGE
prometheus-kube-state-metrics-67dff9b54-t9cst   1/1     Running   0          33s
prometheus-prometheus-node-exporter-ln65g       1/1     Running   0          33s
prometheus-prometheus-node-exporter-xkmfp       1/1     Running   0          33s
prometheus-prometheus-node-exporter-zxh68       1/1     Running   0          33s
prometheus-server-6755984478-pbfvj              1/2     Running   0          33s
```

- `prometheus-kube-state-metrics` is running, so the `enabled: true` setting worked.
- There are **3 node-exporter pods** (one per node).
- `prometheus-server` shows `1/2` at first. Wait a few seconds and it becomes `2/2`.

---

## Part 4: Install Grafana with Helm

### Step 11: Confirm the Prometheus service address
Grafana needs this address to connect to Prometheus.

```bash
kubectl get svc prometheus-server -n monitoring \
  -o jsonpath='http://{.metadata.name}.{.metadata.namespace}.svc.cluster.local{"\n"}'
```

```text
http://prometheus-server.monitoring.svc.cluster.local
```

This is the URL used inside `grafana-values.yaml`.

### Step 12: Install Grafana

```bash
helm upgrade --install grafana grafana/grafana \
  --namespace monitoring \
  -f grafana-values.yaml
```

```text
NAME: grafana
NAMESPACE: monitoring
STATUS: deployed
REVISION: 1
```

### Step 13: Wait for all pods to be Running

```bash
kubectl get po -n monitoring
```

```text
NAME                                            READY   STATUS    RESTARTS   AGE
grafana-5f6697c7d-hl2cr                         1/1     Running   0          74s
prometheus-kube-state-metrics-67dff9b54-t9cst   1/1     Running   0          2m43s
prometheus-prometheus-node-exporter-ln65g       1/1     Running   0          2m43s
prometheus-prometheus-node-exporter-xkmfp       1/1     Running   0          2m43s
prometheus-prometheus-node-exporter-zxh68       1/1     Running   0          2m43s
prometheus-server-6755984478-pbfvj              2/2     Running   0          2m43s
```

`grafana` shows `0/1` while starting and becomes `1/1` after about a minute.

### Step 14: List the services

```bash
kubectl get svc -n monitoring
```

```text
NAME                                  TYPE        CLUSTER-IP     PORT(S)    AGE
grafana                               ClusterIP   10.43.62.237   80/TCP     3m23s
prometheus-kube-state-metrics         ClusterIP   10.43.90.193   8080/TCP   4m52s
prometheus-prometheus-node-exporter   ClusterIP   10.43.52.178   9100/TCP   4m52s
prometheus-server                     ClusterIP   10.43.141.55   80/TCP     4m52s
```

All services are `ClusterIP`, which means they are only reachable inside the cluster. To open them in the browser we use **port-forward** (next steps).

---

## Part 5: Scale up the pods

### Step 15: Scale to 2 replicas

```bash
kubectl scale deployment --all --replicas=2 -n monitoring
kubectl get po -n monitoring
```

> Screenshot to be added after running this step.

Note: with 2 replicas of `prometheus-server` and `kube-state-metrics`, some numbers can look doubled because each replica collects data on its own. `node-exporter` is a DaemonSet (one pod per node), so it does not change.

---

## Part 6: Open Grafana in the browser

### Step 16: Port-forward Grafana
This connects port 3000 in the Codespace to the Grafana service. Keep this terminal open.

```bash
kubectl port-forward -n monitoring svc/grafana 3000:80
```

```text
Forwarding from 127.0.0.1:3000 -> 3000
Handling connection for 3000
```

Codespaces shows a pop-up (or the **Ports** tab) with a link for port 3000. Open it in the browser.

### Step 17: Log in to Grafana
Enter the username `admin` and the password from `grafana-values.yaml`, then click **Log in**.

1. The Codespaces URL ends in `-3000.app.github.dev`
2. Username: `admin`
3. Password field
4. **Log in**

If you did not set `adminPassword` in the values file, get the generated password with:

```bash
kubectl get secret --namespace monitoring grafana \
  -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

![preview](docs/screenshots/07-grafana-login.png)

### Step 18: Grafana home page
We are in. The home page shows the **Welcome to Grafana** banner. From the left menu, **Connections** is where data sources live, and **Dashboards** is where we build graphs.

1. Welcome banner (login worked)
2. **Connections** menu (check the Prometheus data source here)

![preview](docs/screenshots/08-grafana-home.png)

---

## Part 7: Check the Prometheus data source in Grafana

### Step 19: Open Data sources
In the left menu, click **Connections** and then **Data sources**. You should already see **Prometheus** listed with the **default** badge. We did not add it by hand. Helm created it from `grafana-values.yaml`.

1. **Connections > Data sources**
2. The Prometheus URL: `http://prometheus-server.monitoring.svc.cluster.local`
3. **Explore** button (we use it in Part 8)

![preview](docs/screenshots/10-grafana-data-sources.png)

### Step 20: Look at the data source settings
Click **Prometheus** to see its details.

1. The blue banner says **Provisioned data source**. This means it came from our values file, so the UI will not let you edit it.
2. **Default** switch is ON
3. **Prometheus server URL** points to the `prometheus-server` service inside the cluster

![preview](docs/screenshots/11-prometheus-datasource.png)

---

## Part 8: Run queries in Grafana (Explore)

### Step 21: Query `up` (are all targets alive?)
Click **Explore** in the left menu, make sure **Prometheus** is selected, type the query below, and click **Run query**.

```promql
up
```

1. **Explore** menu
2. **Prometheus** data source
3. Query box: `up`
4. **Run query**
5. **Result series: 15** means Prometheus is scraping 15 targets. A value of `1` means the target is healthy.

In the legend you can see `kube-state-metrics` and `prometheus-node-exporter`, so both are being scraped.

![preview](docs/screenshots/12-explore-up-query.png)

### Step 22: Count running pods per namespace
This query uses metrics from **kube-state-metrics**. If it returns data, kube-state-metrics is working.

```promql
sum by (namespace) (kube_pod_status_phase{phase="Running"})
```

1. **Explore** menu
2. Query box
3. **Run query**
4. The table shows the number of running pods: `kube-system` = 7 and `monitoring` = 6

![preview](docs/screenshots/13-explore-namespace-query.png)

---

## Part 9: Open the Prometheus UI

### Step 23: Port-forward Prometheus
Open a **second terminal** (the `+` icon in the terminal panel), because the first one is busy with Grafana.

```bash
kubectl port-forward -n monitoring svc/prometheus-server 9090:80
```

```text
Forwarding from 127.0.0.1:9090 -> 9090
Handling connection for 9090
```

Open port **9090** from the **Ports** tab.

### Step 24: Run a query
The Prometheus UI opens on the **Query** page.

1. **Query** tab
2. Expression box: type a query, for example `kube_pod_info`
3. **Execute**

If `kube_pod_info` returns results, **kube-state-metrics is working**.

```promql
kube_pod_info
```

![preview](docs/screenshots/09-prometheus-ui.png)

> The red "Server time is out of sync" banner is harmless in Codespaces. It only means the browser clock and the server clock differ by a few seconds.

---

## Cleanup

```bash
k3d cluster delete sre-lab
```

Then stop or delete the Codespace from the GitHub **Codespaces** page so it does not use up your free hours.
