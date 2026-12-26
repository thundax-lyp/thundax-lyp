# thundax

<p align="center">
    <strong>AI Systems Engineer building agent infrastructure, developer tools, and human-directed AI systems.</strong>
</p>

<p align="center">
    <strong>Open to opportunities</strong> in AI infrastructure, agent systems, and developer tooling.
</p>

<p align="center">
    <a href="mailto:thundax@qq.com"><img src="resources/badges/email.svg" alt="Email thundax@qq.com"/></a>
    <a href="https://huggingface.co/thundax"><img src="resources/badges/hugging-face.svg" alt="Hugging Face thundax"/></a>
    <img src="https://komarev.com/ghpvc/?username=thundax-lyp&style=pixel" alt="Profile views"/>
</p>

## Featured projects

<table>
    <tr>
        <td width="50%" valign="top">
            <h3><a href="https://github.com/thundax-lyp/bento">Bento</a></h3>
            <p><strong>Self-hosted agent workspaces for teams</strong></p>
            <p>Team members sign in with their work accounts and work in isolated sandboxes through a browser. Files persist when the platform releases compute resources.</p>
            <code>Go</code> <code>Kubernetes</code> <code>PostgreSQL</code> <code>OIDC</code>
        </td>
        <td width="50%" valign="top">
            <h3><a href="https://github.com/thundax-lyp/macaron">Macaron</a></h3>
            <p><strong>Session backup for Codex</strong></p>
            <p>A Rust CLI that saves project sessions locally so developers can revisit conversations and inspect tool calls offline. I’m also working on encrypted backups and cross-device recovery.</p>
            <code>Rust</code> <code>CLI</code> <code>Developer preview</code>
        </td>
    </tr>
    <tr>
        <td width="50%" valign="top">
            <h3><a href="https://github.com/thundax-lyp/convivium">Convivium</a></h3>
            <p><strong>Human-directed agent collaboration</strong></p>
            <p>People set the goals. Agents gather evidence in separate sessions, and reviewers check each submission. A local audit trail connects decisions to the evidence behind them.</p>
            <code>TypeScript</code> <code>DeepSeek Harness</code> <a href="https://github.com/thundax-lyp/convivium/blob/main/docs/40-readiness/CURRENT-IMPLEMENTATION-COVERAGE.md">Alpha coverage</a>
        </td>
        <td width="50%" valign="top">
            <h3><a href="https://github.com/thundax-lyp/dsh-plugin-insight">DSH Plugin Insight</a></h3>
            <p><strong>Plugin research for DeepSeek Harness</strong></p>
            <p>Developers can browse plugins by task, check what the source code supports, and review installation requirements and limitations before choosing a tool.</p>
            <a href="https://github.com/thundax-lyp/dsh-plugin-insight/blob/main/data/views/categories/INDEX.md">Browse by use case</a> · <a href="https://github.com/thundax-lyp/dsh-plugin-meta">Data collection</a>
        </td>
    </tr>
</table>

## Developer tools and applied ML

- **[DSH Plugin OpenShell](https://github.com/thundax-lyp/dsh-plugin-openshell)** runs commands and file operations in a shared OpenShell sandbox, with file permissions scoped to each call.

### OpenSPG language tools

- **[IntelliJ IDEA plugin](https://github.com/thundax-lyp/openspg-schema-highlighter-idea-plugin)** — Java plugin for OpenSPG SchemaML and Concept Rule: grammar-driven parsing, diagnostics, completion, formatting, [Quick Fixes](https://github.com/thundax-lyp/openspg-schema-highlighter-idea-plugin/tree/main/src/main/java/org/openspg/idea/schema/action), and editor preview.
- **[VS Code extension](https://github.com/thundax-lyp/vscode-extension-openspg-schema)** — TypeScript and ANTLR language tooling with diagnostics, formatting, semantic tokens, navigation, and tests. The [Schema](https://www.npmjs.com/package/openspg-schema-language-server) and [Concept Rule](https://www.npmjs.com/package/openspg-concept-rule-language-server) language servers are published on npm.

### Model training and adaptation

- **[Qwen2.5-Sign](https://huggingface.co/collections/thundax/qwen25-sign)** — Prepared text-to-sign task data and fine-tuned Qwen2.5 models for Chinese sign labels. Built [inference code](https://github.com/thundax-lyp/Qwen2.5-Sign) that maps generated labels to actions and a [Gradio demo](https://huggingface.co/spaces/thundax/Qwen2.5-Sign-WebUI).
- **[Bert-VITS2-Shanghainese](https://huggingface.co/spaces/thundax/Bert-VITS2-Shanghainese)** — Prepared Shanghainese speech data, adapted and trained [Bert-VITS2](https://github.com/fishaudio/Bert-VITS2) for dialect TTS, and deployed a Gradio demo.

## Software engineering

- **[Sandwich](https://github.com/thundax-lyp/sandwich)** — Modernized a legacy JeeSite system under Java 8 and Spring Boot 2.0.5 constraints. Context routing, module boundaries, [architecture tests](https://github.com/thundax-lyp/sandwich/blob/main/sandwish-biz/src/test/java/com/github/thundax/architecture/ServiceDaoBoundaryArchitectureTest.java), and delivery checks support sustained AI-assisted development.
- **[scone-ui](https://github.com/thundax-lyp/scone-ui)** — A React and Tailwind admin component library with tests, examples, documentation, and an [npm package](https://www.npmjs.com/package/scone-ui).
- **[wechat-tiptap](https://github.com/alin995/wechat-tiptap) (contributor)** — Editor menus, image interactions, [outline and status bar](https://github.com/alin995/wechat-tiptap/commit/71a6f484814018790a84bfb0ffabfaf72c1a3bb6), and [streaming AI completion](https://github.com/alin995/wechat-tiptap/commit/83761885670f1ddbd6ad98061195299706882443).
- **[kcadm-node](https://github.com/thundax-lyp/kcadm-node)** — A TypeScript CLI for administering Keycloak with familiar kcadm commands.

<details>
    <summary><strong>Engineering practice</strong></summary>

I use domain boundaries and executable architecture tests to guide changes to Java and Spring systems. For asynchronous work, I design for retries with idempotent operations, transactional outboxes, and dead-letter handling.

For AI workflows, I keep model outputs available for human review and connect requirements to tests, operational runbooks, and recovery checks.

</details>

## Technology stack

<p>
    <img src="resources/badges/go.svg" alt="Go"/>
    <img src="resources/badges/rust.svg" alt="Rust"/>
    <img src="resources/badges/kubernetes.svg" alt="Kubernetes"/>
    <img src="resources/badges/postgresql.svg" alt="PostgreSQL"/>
</p>

<p>
    <img src="resources/badges/ai-agent-workflow.svg" alt="AI Agent Workflow"/>
    <img src="resources/badges/architecture-governance.svg" alt="Architecture Governance"/>
    <img src="resources/badges/ddd.svg" alt="DDD"/>
    <img src="resources/badges/antlr.svg" alt="ANTLR"/>
    <img src="resources/badges/lsp.svg" alt="LSP"/>
    <img src="resources/badges/archunit.svg" alt="ArchUnit"/>
</p>

<p>
    <img src="resources/badges/java.svg" alt="Java"/>
    <img src="resources/badges/spring-boot.svg" alt="Spring Boot"/>
    <img src="resources/badges/typescript.svg" alt="TypeScript"/>
    <img src="resources/badges/react.svg" alt="React"/>
    <img src="resources/badges/python.svg" alt="Python"/>
    <img src="resources/badges/pytorch.svg" alt="PyTorch"/>
</p>

## GitHub snapshot

<p align="center">
    <img width="98%" src="./profile-summary-card-output/github/0-profile-details.svg" alt="thundax's GitHub profile details"/>
</p>

<p align="center">
    <img width="32%" src="./profile-summary-card-output/github/3-stats.svg" alt="thundax's GitHub stats"/>
    <img width="32%" src="./profile-summary-card-output/github/2-most-commit-language.svg" alt="thundax's most committed languages"/>
    <img width="32%" src="./profile-summary-card-output/github/4-productive-time.svg" alt="thundax's productive time"/>
</p>
