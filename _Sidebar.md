## Recollectium

[Home](Home)

<details>
<summary><a href="Quick-Start">Quick Start</a></summary>

- [1. Install](Quick-Start#1-install)
- [2. Verify](Quick-Start#2-verify)
- [3. Add a user memory](Quick-Start#3-add-a-user-memory)
- [4. Search user memory](Quick-Start#4-search-user-memory)
- [5. Add a workspace memory](Quick-Start#5-add-a-workspace-memory)
- [6. Search workspace memory](Quick-Start#6-search-workspace-memory)
- [7. Start the local API service](Quick-Start#7-start-the-local-api-service)
- [8. Stop the service](Quick-Start#8-stop-the-service)
- [Where to go next](Quick-Start#where-to-go-next)

</details>

<details>
<summary><a href="Installation">Installation</a></summary>

- [Recommended bootstrap install](Installation#recommended-bootstrap-install)
- [Package manager installs](Installation#package-manager-installs)
- [Upgrade](Installation#upgrade)
- [Uninstall](Installation#uninstall)
- [Additional setup](Installation#additional-setup)
- [Shell completion](Installation#shell-completion)
- [Development install](Installation#development-install)

</details>

<details>
<summary><a href="Concepts">Concepts</a></summary>

- [Core](Concepts#core)
- [User memory](Concepts#user-memory)
- [Workspace memory](Concepts#workspace-memory)
- [Recording vs recall](Concepts#recording-vs-recall)
- [Workspace UIDs](Concepts#workspace-uids)
- [Aliases and renames](Concepts#aliases-and-renames)
- [Embeddings](Concepts#embeddings)

</details>

<details>
<summary><a href="Configuration">Configuration</a></summary>

- [Config location](Configuration#config-location)
- [Defaults](Configuration#defaults)
- [Settings](Configuration#settings)
- [XDG paths](Configuration#xdg-paths)
- [Config commands](Configuration#config-commands)
- [CLI overrides](Configuration#cli-overrides)

</details>

<details>
<summary><a href="Features-and-Commands">Features and Commands</a></summary>

- [Memory operations](Features-and-Commands#memory-operations)
- [Workspace operations](Features-and-Commands#workspace-operations)
- [Service and system operations](Features-and-Commands#service-and-system-operations)
- [Output contracts](Features-and-Commands#output-contracts)

</details>

<details>
<summary><a href="CLI-Reference">CLI Reference</a></summary>

- [Global options](CLI-Reference#global-options)
- [init](CLI-Reference#init)
- [add](CLI-Reference#add)
- [search-user](CLI-Reference#search-user)
- [search-workspace](CLI-Reference#search-workspace)
- [list](CLI-Reference#list)
- [get](CLI-Reference#get)
- [update](CLI-Reference#update)
- [archive](CLI-Reference#archive)
- [db-status](CLI-Reference#db-status)
- [workspace](CLI-Reference#workspace)
- [config](CLI-Reference#config)
- [service](CLI-Reference#service)
- [dev serve](CLI-Reference#dev-serve)
- [mcp-stdio](CLI-Reference#mcp-stdio)
- [embedding commands](CLI-Reference#embedding-commands)
- [lifecycle commands](CLI-Reference#lifecycle-commands)

</details>

<details>
<summary><a href="Service-Management">Service Management</a></summary>

- [Service types](Service-Management#service-types)
- [Start](Service-Management#start)
- [Status](Service-Management#status)
- [Discovery](Service-Management#discovery)
- [Stop](Service-Management#stop)
- [Restart](Service-Management#restart)
- [Foreground dev serve mode](Service-Management#foreground-dev-serve-mode)
- [Foreground WebUI serve mode](Service-Management#foreground-webui-serve-mode)
- [Runtime files](Service-Management#runtime-files)
- [Security reminder](Service-Management#security-reminder)

</details>

<details>
<summary><a href="WebUI">WebUI</a></summary>

- [Start, stop, restart, status](WebUI#start-stop-restart-status)
- [Default host and port](WebUI#default-host-and-port)
- [Local-first security warning](WebUI#local-first-security-warning)
- [What the WebUI can do](WebUI#what-the-webui-can-do)

</details>

<details>
<summary><a href="Logs">Logs</a></summary>

- [Default location](Logs#default-location)
- [Log config](Logs#log-config)
- [Service logs](Logs#service-logs)
- [What logs are for](Logs#what-logs-are-for)
- [What logs should not contain](Logs#what-logs-should-not-contain)

</details>

<details>
<summary><a href="MCP-Server">MCP Server</a></summary>

- [What MCP is for](MCP-Server#what-mcp-is-for)
- [Run the MCP server](MCP-Server#run-the-mcp-server)
- [Discovery and compatibility](MCP-Server#discovery-and-compatibility)
- [Response format](MCP-Server#response-format)
- [Memory rules](MCP-Server#memory-rules)
- [Operations](MCP-Server#operations)
- [Errors](MCP-Server#errors)
- [Security reminder](MCP-Server#security-reminder)

</details>

<details>
<summary><a href="API-Reference">API Reference</a></summary>

- [What API is for](API-Reference#what-api-is-for)
- [Run the API server](API-Reference#run-the-api-server)
- [Discovery and compatibility](API-Reference#discovery-and-compatibility)
- [Response format](API-Reference#response-format)
- [Memory rules](API-Reference#memory-rules)
- [Operations](API-Reference#operations)
- [Errors](API-Reference#errors)
- [Security reminder](API-Reference#security-reminder)
- [WebUI](WebUI)

</details>

<details>
<summary><a href="Adapter-and-Plugin-Integration">Adapter and Plugin Integration</a></summary>

- [Adapter responsibilities](Adapter-and-Plugin-Integration#adapter-responsibilities)
- [Local autodiscovery](Adapter-and-Plugin-Integration#local-autodiscovery)
- [Remote or split-machine Core](Adapter-and-Plugin-Integration#remote-or-split-machine-core)
- [Compatibility validation](Adapter-and-Plugin-Integration#compatibility-validation)
- [Workspace UID selection](Adapter-and-Plugin-Integration#workspace-uid-selection)
- [Memory operations](Adapter-and-Plugin-Integration#memory-operations)
- [Security warning](Adapter-and-Plugin-Integration#security-warning)

</details>

<details>
<summary><a href="Verified-Supported-Plugins">Verified Supported Plugins</a></summary>

- [Current status](Verified-Supported-Plugins#current-status)
- [Verified today](Verified-Supported-Plugins#verified-today)
- [Compatibility rule](Verified-Supported-Plugins#compatibility-rule)
- [Want to add a plugin?](Verified-Supported-Plugins#want-to-add-a-plugin)

</details>

<details>
<summary><a href="Troubleshooting">Troubleshooting</a></summary>

- [`recollectium` command not found](Troubleshooting#recollectium-command-not-found)
- [First init is slow](Troubleshooting#first-init-is-slow)
- [Config validation fails](Troubleshooting#config-validation-fails)
- [Service will not start](Troubleshooting#service-will-not-start)
- [Port already in use](Troubleshooting#port-already-in-use)
- [Search returns unexpected results](Troubleshooting#search-returns-unexpected-results)
- [MCP client cannot connect](Troubleshooting#mcp-client-cannot-connect)
- [API client cannot connect](Troubleshooting#api-client-cannot-connect)
- [Unsafe host binding warning](Troubleshooting#unsafe-host-binding-warning)

</details>

<details>
<summary><a href="FAQ">FAQ</a></summary>

- [Is Recollectium cloud-hosted?](FAQ#is-recollectium-cloud-hosted)
- [Does Recollectium encrypt the database?](FAQ#does-recollectium-encrypt-the-database)
- [Does the API have authentication?](FAQ#does-the-api-have-authentication)
- [Does the WebUI have authentication?](FAQ#does-the-webui-have-authentication)
- [Which embedding model does it use?](FAQ#which-embedding-model-does-it-use)
- [Should agents search by type first?](FAQ#should-agents-search-by-type-first)
- [What is the difference between `dev serve` and `service start api`?](FAQ#what-is-the-difference-between-dev-serve-and-service-start-api)
- [Can I run Core on one machine and an agent on another?](FAQ#can-i-run-core-on-one-machine-and-an-agent-on-another)
- [Is the OpenCode plugin available?](FAQ#is-the-opencode-plugin-available)

</details>

[About the Author](About-the-Author)
