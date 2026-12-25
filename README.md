# Faham Blender AI

A mobile-first project to connect ChatGPT to Blender using an existing community MCP integration.

## Upstream
- Source fork: https://github.com/Shahzaib4020/mcp-for-blender
- Upstream: https://github.com/ahujasid/mcp-for-blender
- Upstream declares GPLv3; preserve license and attribution when reusing code.

## Architecture
ChatGPT client -> compatible remote MCP endpoint -> Blender MCP server -> Blender addon -> Blender runtime.

The existing addon and server are in the upstream fork. This repository tracks our integration, deployment and documentation. A GitHub fork alone does not run Blender or connect it to ChatGPT.

## Checklist
- [x] Locate upstream fork
- [ ] Confirm supported ChatGPT custom connector availability and account permissions
- [ ] Choose a Blender-capable host accessible from mobile
- [ ] Review upstream license and installation requirements
- [ ] Set up and test Blender addon and MCP server
- [ ] Configure a compatible authenticated remote connector
- [ ] Test a simple scene and render
- [ ] Document mobile workflow and costs

## Constraints
Mobile-only workflow; prefer free options. No paid services or purchases without approval. Blender requires a suitable runtime. Do not expose the addon's raw socket publicly. Do not commit credentials. ChatGPT connection and hosting are not yet configured or tested.
