# OpenIDEA JSP Language Server Plugin

An [OpenIDEA](https://github.com/l0ng-ai/openidea) plugin that adds JSP language support through the external [`openidea-jsp-lsp`](https://github.com/Johnny5826/openidea-jsp-lsp) language server.

The plugin contributes a JSP language definition with the language server command and arguments already configured, so users install it from **Settings › Plugins** instead of adding `node …/server.js --stdio` manually.

## Features

Backed by `openidea-jsp-lsp` 0.3.0 or newer:

- Hover and Go to Definition for Java code in JSP scriptlets and expressions, EL `${...}` / `#{...}`, JSTL tags and `fn:` functions, includes and `jsp:useBean`.
- Model attributes from Spring `model.addAttribute` / `request.setAttribute` / `@ModelAttribute`, Lombok getters/setters, `c:forEach` element types, and external Maven/JDK sources.
- JavaScript navigation in inline `<script>`, referenced `<script src="...">` files, `on*` event attributes (`onclick`, `onLoad`, …) and `href="javascript:..."` links.
- Completion, signature help, diagnostics, document symbols, document links and folding.
- Root markers: `pom.xml`, `build.gradle`, `build.gradle.kts`, `settings.gradle`, `settings.gradle.kts`.

## Requirements

- OpenIDEA with plugin support (plugin API `^1.2`).
- Node.js 20 or newer.
- `openidea-jsp-lsp` available as the `openidea-jsp-lsp` executable on `PATH`.

### Install the language server

Download a release from [openidea-jsp-lsp releases](https://github.com/Johnny5826/openidea-jsp-lsp/releases) and install the tarball globally:

```sh
npm install -g ./openidea-jsp-lsp-0.3.0.tgz
openidea-jsp-lsp --version
```

On Windows, npm creates `openidea-jsp-lsp.cmd` in the global npm bin directory, which is on `PATH` by default.

Optional server arguments such as `--maven-repo <dir>` and `--jdk-src <jdk>/src.zip` can be appended to the server's **Arguments** in **Settings › Languages & Frameworks › Language Servers**. Without them the server auto-detects `~/.m2/repository` and `JAVA_HOME/src.zip`.

## Install the plugin

1. Open **Settings › Plugins**.
2. Install the `johnny5826.openidea-jsp-*.oiplugin` package (from the GitHub release or **Install Plugin from Package File…**).
3. Review and allow the `process:openidea-jsp-lsp` capability when prompted — the plugin starts the JSP language server with it.
4. Open any `.jsp` file. The server index starts on first open (a few seconds for a large project).

## Capabilities

| Capability | Why |
| --- | --- |
| `process:openidea-jsp-lsp` | Starts the external JSP language server. It is derived from the contributed language definition's `language-servers` entry and can be refused (the rest of the IDE keeps working). |

The plugin itself has no code component, does not access the network, and only reads local project files through the language server.

## How JSP files are detected

A plugin language cannot reuse the built-in `jsp` id or its extensions, so the contributed `jsp-lsp` language claims `.jsp`, `.jspx`, `.jspf`, `.jsph`, `.tag`, `.tagf` and `.tagx` files with filename patterns and keeps the built-in `JSP` editor mode for highlighting, comments and indentation. Uninstalling the plugin returns these files to the built-in JSP definition and highlighting.

## Build and package

Use the `openidea-plugin` tool from OpenIDEA:

```sh
openidea-plugin check .
openidea-plugin pack . --key publisher.key --publisher johnny5826
```

`pack` writes `johnny5826.openidea-jsp-0.1.0.oiplugin`. Keep the signing key private and do not commit it.

## License

MIT — see [LICENSE](LICENSE).
