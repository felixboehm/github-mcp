# GitHub MCP Server

Konfiguration und Dokumentation für den GitHub MCP Server, der über den gehosteten GitHub-Endpoint in claude.ai genutzt wird.

## Überblick

Dieses Projekt nutzt den von GitHub bereitgestellten MCP-Endpoint (`https://api.githubcopilot.com/mcp/`), um GitHub-Funktionalität direkt in claude.ai verfügbar zu machen. Kein Self-Hosting nötig.

## Funktionen

Der GitHub MCP Server stellt folgende Toolsets bereit:

- **repos** - Repository-Verwaltung (erstellen, forken, suchen)
- **issues** - Issue-Management (erstellen, kommentieren, labeln)
- **pull_requests** - PR-Workflow (erstellen, reviewen, mergen)
- **code_security** - Security Advisories und Alerts
- **experiments** - Experimentelle Features

## Einrichtung

Siehe [docs/setup-claude-ai.md](docs/setup-claude-ai.md) für die Schritt-für-Schritt-Anleitung.

## Architektur

```
claude.ai  →  https://api.githubcopilot.com/mcp/  →  GitHub API
              (Streamable HTTP Transport)
```

Es wird kein eigener Server betrieben. Die Authentifizierung läuft über OAuth oder einen GitHub Personal Access Token (PAT).
