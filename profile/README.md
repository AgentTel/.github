<p align="center">
  <a href="https://agenttel.dev"><img src="https://raw.githubusercontent.com/AgentTel/.github/main/profile/banner.png" alt="AgentTel: Agents do the SRE work. You ship. Agentic observability on OpenTelemetry." width="720"></a>
</p>

**AgentTel** takes the OpenTelemetry you already send and runs agents on it. Two ship today: the SLO agent proposes
and tracks SLOs from your traffic, and the Error Budget agent watches each budget and asks a person before it records
a deploy freeze. They work without an LLM key, and everything runs on your own machines.

- [**agenttel**](https://github.com/AgentTel/agenttel): the platform, with a `docker compose up` quickstart
- [**agenttel.dev/docs**](https://agenttel.dev/docs/): docs and guides
- [**agenttel-sdk**](https://github.com/AgentTel/agenttel-sdk): the telemetry SDK for Java, Go, Python, Node.js and the browser

Questions and ideas go in [Discussions](https://github.com/AgentTel/agenttel/discussions), bugs in
[issues](https://github.com/AgentTel/agenttel/issues). To report a security problem, see
[SECURITY.md](https://github.com/AgentTel/agenttel/blob/main/SECURITY.md).
