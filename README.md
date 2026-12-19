### Hi there 👋

- 🚀 How to reach me: [LinkedIn](https://linkedin.com/in/goktugoguzgungor), [Gmail](mailto:goguzgungor59@gmail.com)
- ⚡ Currently running **Kubernetes & OpenShift** in prod — GitOps, observability, platform reliability
- 🪙 On the side, interested in **stablecoin + DeFi infrastructure**
- 📍 Istanbul, Turkey 🇹🇷

### Merged upstream

- [rbg](https://github.com/sgl-project/rbg/pulls?q=is%3Apr+author%3AGoguzgungor): the admission webhook rejects role workload types no controller supports, warns before a role's instance pattern switch deletes all its RoleInstances (keeping the warning within the API server's limit for any role name) and logs engine runtime profile references that only its fallback lookup finds, RoleBasedGroupSet children keep their discovery mode on upgrade, the controller manager drains webhooks before shutdown, the chart tests no longer break on helm 3's kubeconfig warning, a RoleBasedGroupSet repairs a child that lost an identity label in place instead of retrying its create forever or rebuilding a serving group, and rebuilds its current revision when that is deleted instead of failing every reconcile, the engine runtime profile controller backs off its label retries for an object that keeps failing, and the Prometheus integration documents the RBAC released controllers need to serve their metrics, with a Grafana dashboard row for the controller's Pod cache metrics
- [Xinference](https://github.com/xorbitsai/inference/pulls?q=is%3Apr+author%3AGoguzgungor): the OpenAI-compatible LLM endpoints answer 400 instead of 500 to a request body nested past the JSON parser's depth limit, the metrics guide lists the metrics the supervisor and workers export, under the counter names Prometheus can query, and a worker drops a stopped replica's request gauges, which could keep the request backlog alert firing
- [KAI Scheduler](https://github.com/kai-scheduler/api/pulls?q=is%3Apr+author%3AGoguzgungor): the components' default security context meets the Pod Security restricted profile
- [aibrix](https://github.com/vllm-project/aibrix/pulls?q=is%3Apr+author%3AGoguzgungor): the Helm chart's ServiceMonitor scrapes the controller manager's metrics, and only its own release's metrics Service
- [kubeai](https://github.com/kubeai-project/kubeai/pulls?q=is%3Apr+author%3AGoguzgungor): the Helm chart creates the model service account in every watched namespace
- [llm-d](https://github.com/llm-d/llm-d/pulls?q=is%3Apr+author%3AGoguzgungor): the multimodal serving guide scrapes Encode pods in E/PD and E/P/D
- [llm-d batch-gateway](https://github.com/llm-d/llm-d-batch-gateway/pulls?q=is%3Apr+author%3AGoguzgungor): the API server rejects requests without the auth proxy's tenant header, the Helm chart can limit who reaches the API server with a NetworkPolicy, and a failed batch says why in its errors list
- [lws](https://github.com/kubernetes-sigs/lws/pulls?q=is%3Apr+author%3AGoguzgungor), [kaito](https://github.com/kaito-project/kaito/pulls?q=is%3Apr+author%3AGoguzgungor): controller deployment hardening
- [TinyTroupe](https://github.com/microsoft/TinyTroupe/pulls?q=is%3Apr+author%3AGoguzgungor): multi-agent example

<!-- last updated: 2026-12-19 -->
