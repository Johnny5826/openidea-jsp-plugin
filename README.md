# OpenIDEA JSP Language Server Plugin

An [OpenIDEA](https://github.com/l0ng-ai/openidea) plugin that adds JSP language support through the external [`openidea-jsp-lsp`](https://github.com/Johnny5826/openidea-jsp-lsp) language server.

The plugin contributes the server to the built-in `jsp` language with `[[contributes.languageServers]]` (plugin API `^1.24`), so users install it from **Settings › Plugins** instead of adding `node …/server.js --stdio` manually. It does not define a separate language or change `.jsp` file detection.

## Features

Backed by `openidea-jsp-lsp` 0.4.0 or newer:

- Hover and Go to Definition for Java code in JSP scriptlets and expressions, EL `${...}` / `#{...}`, JSTL tags and `fn:` functions, includes and `jsp:useBean`.
- Model attributes from Spring `model.addAttribute` / `request.setAttribute` / `@ModelAttribute`, Lombok getters/setters, `c:forEach` element types, and external Maven/JDK sources.
- JavaScript navigation in inline `<script>`, referenced `<script src="...">` files, `on*` event attributes (`onclick`, `onLoad`, …) and `href="javascript:..."` links.
- CSS class navigation: hover and Go to Definition on HTML `class="..."` values, resolving `.class` selectors in inline `<style>`, linked/imported local stylesheets, and the project-wide CSS index.
- Classpath bytecode resolution for classes without sources from `WEB-INF/lib`, `WEB-INF/classes`, Maven/Eclipse/IntelliJ/Ant metadata, workspace jars and JDK `jmods`/`rt.jar`; `<%! ... %>` declaration blocks are analyzed as Java.
- Completion, signature help, diagnostics, document symbols, document links and folding.
- Root markers: `pom.xml`, `build.gradle`, `build.gradle.kts`, `settings.gradle`, `settings.gradle.kts`.

## Requirements

- OpenIDEA with plugin API `^1.24` (OpenIDEA 0.1.61 or newer).
- Node.js 20 or newer.
- `openidea-jsp-lsp` available as the `openidea-jsp-lsp` executable on `PATH`.

### Install the language server

Download a release from [openidea-jsp-lsp releases](https://github.com/Johnny5826/openidea-jsp-lsp/releases) and install the tarball globally:

```sh
npm install -g ./openidea-jsp-lsp-0.4.0.tgz
openidea-jsp-lsp --version
```

On Windows, npm creates `openidea-jsp-lsp.cmd` in the global npm bin directory, which is on `PATH` by default.

Install the server **before** approving the plugin's process permission. If the permission was already allowed while the executable was missing, clear it in **Settings › Plugins** and allow it again after installing the server so the IDE can pin the resolved executable.

Optional server arguments such as `--maven-repo <dir>`, `--jdk-home <dir>`, `--classpath <jars-or-classes>` and `--jdk-src <jdk>/src.zip` can be appended to the server's **Arguments** in **Settings › Languages & Frameworks › Language Servers**. Without them the server follows the project's OpenIDEA Maven settings and auto-detects the local repository, JDK and project classpath.

## Install the plugin

1. Open **Settings › Plugins**.
2. Install the `johnny5826.openidea-jsp-*.oiplugin` package (from the GitHub release or **Install Plugin from Package File…**).
3. Review and allow the `process:openidea-jsp-lsp` capability when prompted — the plugin starts the JSP language server with it.
4. Open any `.jsp` file. The server index starts on first open (a few seconds for a large project).

## Capabilities

| Capability | Why |
| --- | --- |
| `process:openidea-jsp-lsp` | Runs the external JSP language server. It is optional and can be refused; the language still works. |

The plugin itself has no code component, does not access the network, and only reads local project files through the language server.

## How JSP files are detected

The plugin does not contribute a language definition or file-name patterns, so `.jsp`, `.jspx`, `.jspf`, `.jsph`, `.tag`, `.tagf` and `.tagx` files stay with the built-in `jsp` language and its highlighting, comments and indentation. The contributed server is appended to the built-in JSP language's server list; a server of the same name in the built-in definition takes precedence.

OpenIDEA 0.1.60 and newer already declares `openidea-jsp-lsp` in the built-in JSP language definition. On OpenIDEA 0.1.61 or newer (plugin API `^1.24`), the built-in entry wins on the same server name, so the plugin is optional and changes nothing beyond listing the server. OpenIDEA 0.1.60 is API 1.23 and cannot load plugin 0.2.x, so it keeps using plugin 0.1.0 from the earlier release even though its built-in JSP definition already provides the server.

## Build and package

Use the `openidea-plugin` tool from OpenIDEA:

```sh
openidea-plugin check .
# Unsigned local package:
openidea-plugin pack . --out dist/johnny5826.openidea-jsp-0.2.1.oiplugin
# Publisher-signed package for the marketplace:
openidea-plugin pack . --key publisher.key --publisher johnny5826
```

`pack` writes `johnny5826.openidea-jsp-0.2.1.oiplugin`. Keep the signing key private and do not commit it.

## License

MIT — see [LICENSE](LICENSE).
