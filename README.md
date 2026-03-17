## NinjaOneSetupResources

Examples of environment configuration resources for NinjaOne, including conditions, automations, and custom fields you can adapt for your own environment.

**Important note:** This is not intended or recommended as a series of best practices - you should intentionally choose which scripts and workflows are beneficial for you, and you should test thoroughly before deploying to production. Think of this repo as like a menu where you can order what you like - but it's a bad idea to eat everything. So please be judicious in what you implement.

### Repository contents

- **Conditions**  
  Example monitoring conditions for different endpoint types, organized by platform in files such as `Conditions-Windows-Servers.md`, `Conditions-Windows-Workstations.md`, `Conditions-macOS.md`, and `Conditions-Linux-Server.md`.

- **Automations**  
  Example automation policies, scripts, or tasks for common scenarios, grouped by platform in files like `Automations-Windows-Server.md`, `Automations-Windows-Workstations.md`, and `Automations-macOS.md`.

- **Custom fields**  
  Example custom fields in `Custom-Fields.md` that can be used alongside the above conditions and automations to capture additional device or environment metadata.

### Usage notes

- **Examples only**: These resources are provided as examples and may not be officially supported or suitable for every environment as-is.
- **Review and test**: Always review logic, thresholds, and potential impact, then test changes in a safe scope before applying broadly.
- **Customize for your environment**: Adjust naming, tags, groups, paths, and other assumptions so they align with your organization’s policies and standards.