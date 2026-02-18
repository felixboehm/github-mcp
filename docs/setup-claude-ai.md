# GitHub MCP Server in claude.ai einrichten

## Voraussetzungen

- claude.ai Account (Pro, Max, Team oder Enterprise Plan)
- GitHub Account

## Einrichtung via OAuth (empfohlen)

1. Öffne [claude.ai](https://claude.ai)
2. Gehe zu **Settings** > **Connectors**
3. Klicke auf **Add Connector** (oder **Add MCP Server**)
4. Gib folgende URL ein:
   ```
   https://api.githubcopilot.com/mcp/
   ```
5. Wähle **OAuth** als Authentifizierungsmethode
6. Folge dem GitHub-Login-Flow um die Verbindung zu autorisieren

## Alternative: Einrichtung via Personal Access Token (PAT)

1. Erstelle einen [GitHub PAT](https://github.com/settings/tokens) mit den gewünschten Berechtigungen:
   - `repo` - Vollzugriff auf Repositories
   - `read:org` - Organisationszugriff
   - `read:user` - Benutzerinformationen
2. In claude.ai unter **Settings** > **Connectors**:
   - URL: `https://api.githubcopilot.com/mcp/`
   - Auth: Bearer Token mit dem erstellten PAT

## Konfigurationsoptionen

Der Endpoint unterstützt folgende HTTP-Header zur Konfiguration:

| Header | Beschreibung | Beispiel |
|--------|-------------|---------|
| `X-MCP-Toolsets` | Aktivierte Toolsets (kommasepariert) | `repos,issues,pull_requests` |
| `X-MCP-Readonly` | Nur-Lese-Modus | `true` |
| `X-MCP-Tools` | Spezifische Tools aktivieren | `list_repos,create_issue` |

## Verfügbare Toolsets

- `repos` - Repository-Verwaltung
- `issues` - Issue-Management
- `pull_requests` - Pull Request Workflow
- `code_security` - Security Advisories und Alerts
- `experiments` - Experimentelle Features

## Testen

Nach der Einrichtung kannst du in einem neuen claude.ai Chat testen:
- "Liste meine GitHub Repositories auf"
- "Zeige offene Issues in Repository X"
- "Erstelle ein neues Issue in Repository Y"
