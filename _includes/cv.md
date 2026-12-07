{%- comment -%}
The CV text, shared by index.md (the web page) and llms.txt (the Markdown copy for LLMs).
Keep it plain Markdown: Kramdown markers such as {: .class} would show up in llms.txt.
{%- endcomment -%}
I build tools that let engineers and AI agents write, review, run and maintain software. At Shopify, that means AI test generation and code review, context engineering, and the data, cloud and reliability work that keeps them running in production. Before Shopify, I spent more than ten years at Petal as a Staff Developer, leading development teams. I also maintain [Grape](https://github.com/ruby-grape/grape), a Ruby framework for building REST-like APIs, and shipped its last two major versions.

## Experience

### Senior Developer · [Shopify](https://www.shopify.com)

May 2025 – present · Paris, France

#### AI developer tools

- **AI test generation:** Brought AI-generated tests into the pull-request workflow, with independent AI reviewers checking the generated tests.
- **Context engineering:** Built a multi-agent system that gives AI tools the context behind a codebase (history, dependencies, incidents, documentation), and made it self-serve.
- **Interactive AI code review:** Made review findings actionable, with overrides, rechecks and post-merge outcome checks, and redesigned the review CLI.
- **AI-driven updates:** Put in place workflows where AI opens the pull requests that keep dependencies, toolchains and OS images current; the team just reviews and approves.
- **AI evaluation:** Improved the pipelines that compare AI reviewers by clustering their findings, trading some recall for far fewer false matches.
- **AI cost visibility:** Made AI spend measurable and eliminated a redundant embedding workload.

#### Platform and reliability

- **AI execution platform:** Built sandboxed, capacity-controlled infrastructure for running AI workflows.
- **Production reliability:** Made services resilient to transient failures, races, duplicate deliveries and overload.
- **Observability as code:** Moved alerts and dashboards into reviewed, version-controlled code, and extended monitoring across the fleet and databases.

#### Security and quality

- **Secure AI execution:** Applied least-privilege access, credential isolation and software supply-chain safeguards to untrusted AI workloads.
- **Testing standards:** Parallelized CI, made tests verify real interfaces, and added automated checks against recurring failure classes.

### Staff Developer · [Petal](https://www.petal-health.com/)

Aug 2014 – May 2025 · Québec, Canada · Paris, France

*Healthcare software (formerly PetalMD): physician scheduling and patient appointment booking.*

- Led teams that built and delivered products on schedule.
- Automated engineering best practices into the development workflow.
- Monitored deployments and the health of the platform.

## Open source

### Maintainer · [Grape](https://github.com/ruby-grape/grape)

[540+ merged pull requests](https://github.com/ruby-grape/grape/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged) since 2017, 360+ of them in 2026 · second-largest contributor by commits

*An opinionated framework for building REST-like APIs in Ruby, with 10k+ GitHub stars.*

- **Releases:** Release manager since 2025, shipping major versions 3.0 (November 2025) and 4.0 (September 2026); wrote almost every change from 3.0 to 4.1, with upgrade notes for breaking changes.
- **Performance:** Cut per-request work and allocations in routing, validation, versioning and error responses, backed by YJIT and ZJIT benchmarks and memory profiling.
- **Modernization:** Moved Grape to Ruby 3.3+, added Rack 3.2 support, reworked its internals, fixed thread-safety bugs and removed years of deprecated code.
- **New features:** Added JSON Lines streaming, Markdown responses (handy for LLM clients), and a `lint!` mode that checks every response against the Rack specification.

### Other contributions

- **ruby-grape:** [grape-swagger](https://github.com/ruby-grape/grape-swagger/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [grape-entity](https://github.com/ruby-grape/grape-entity/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged)
- **AI tooling for Ruby:** [Roast](https://github.com/Shopify/roast/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged) (Shopify), [RubyLLM](https://github.com/crmne/ruby_llm/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [ruby_llm-mcp](https://github.com/patvice/ruby_llm-mcp/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [fast-mcp](https://github.com/yjacquin/fast-mcp/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [claude-code-sdk-ruby](https://github.com/parruda/claude-code-sdk-ruby/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged)
- **Ruby and Rails:** [Sidekiq](https://github.com/sidekiq/sidekiq/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [rspec-sidekiq](https://github.com/wspurgin/rspec-sidekiq/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [Chewy](https://github.com/toptal/chewy/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [Mustermann](https://github.com/sinatra/mustermann/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [caxlsx_rails](https://github.com/caxlsx/caxlsx_rails/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [composite_primary_keys](https://github.com/composite-primary-keys/composite_primary_keys/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [route_translator](https://github.com/enriclluelles/route_translator/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [recaptcha](https://github.com/ambethia/recaptcha/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [ar_transaction_changes](https://github.com/dylanahsmith/ar_transaction_changes/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [active_record_encrypted_string](https://github.com/kamillle/active_record_encrypted_string/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [pathspec-ruby](https://github.com/highb/pathspec-ruby/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged), [Elastic APM Ruby agent](https://github.com/elastic/apm-agent-ruby/pulls?q=is%3Apr+author%3Aericproulx+is%3Amerged)

## Skills

- **Ruby and Rails:** Ruby on Rails, Grape, Sidekiq, RSpec, Minitest, Sorbet, RuboCop
- **Applied AI:** OpenAI, Anthropic Claude, Google Gemini, MCP, multi-agent workflows, context engineering, embeddings, evaluation, directing AI coding agents
- **Other programming languages:** Python, Go, Rust, TypeScript, SQL
- **Data:** BigQuery, dbt, Apache Airflow, PostgreSQL, Kafka
- **Cloud and operations:** Google Cloud, Terraform, Docker, Kubernetes, OpenTelemetry, ELK, Sentry, Elastic APM, CI/CD
- **Security:** least privilege, workload isolation, supply-chain security, Auth0/OpenID Connect

## Education

- Bachelor's degree in Computer Science, [Université Laval](https://www.ulaval.ca/etudes/programmes/baccalaureat-en-informatique) (2005–2008)
- DCS in Computer Science, [Cégep de Lévis](https://www.cegeplevis.ca/programmes/type/techniques/informatique-developpeur/) (2001–2004)

## Languages

French (native) · English (fluent)

## Interests

Hyrox 🏋️ · Etymology 📜 · How things work ⚙️
