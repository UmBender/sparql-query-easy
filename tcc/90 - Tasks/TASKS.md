# Task Index

Ordered by dependencies, then priority among selection candidates. See [worker rules](WORKER_PROMPT.md). BACKLOG is not execution authorization.

| ID | Status | Priority | Type | Title |
|---|---|---|---|---|
| DOC-001 | DONE | P0 | documentation | [Bootstrap evidence-based thesis knowledge base](<items/DOC-001-knowledge-base-bootstrap.md>) |
| DEC-001 | DONE | P0 | decision | [Resolve vault ownership login page and OpenAPI scope](<items/DEC-001-project-scope-decisions.md>) |
| AUTH-000 | DONE | P0 | decision | [Decide the authentication and authorization contract](<items/AUTH-000-authentication-contract-decision.md>) |
| DEC-003 | DONE | P0 | decision | [Host production with Docker Compose on the university server](<items/DEC-003-production-hosting-target.md>) |
| BE-005 | DONE | P1 | backend | [Add PostgreSQL persistence with Exposed, HikariCP and Flyway migrations at startup](<items/BE-005-postgresql-persistence-foundation.md>) |
| AUTH-001 | DONE | P0 | security | [Implement the approved Ktor authentication backend](<items/AUTH-001-ktor-session-authentication.md>) |
| AUTH-002 | CANCELLED | P0 | frontend | [Integrate the login and logout frontend flow](<items/AUTH-002-login-frontend-integration.md>) |
| BUG-001 | DONE | P0 | bug | [Repair C# local-search capture instrumentation and recapture baselines](<items/BUG-001-csharp-local-search-harness.md>) |
| DEC-011 | DONE | P0 | decision | [Build a SvelteKit frontend in frontend/ beside index2.html, then cut over](<items/DEC-011-frontend-stack-decision.md>) |
| DEV-001 | DONE | P0 | development | [Tornar o desenvolvimento econômico, autônomo e verificável](<items/TASK-DEV-001.md>) |
| DEV-002 | CANCELLED | P0 | development | [Approve the revised feature delivery workflow](<items/DEV-002-approve-feature-delivery-workflow.md>) |
| MIG-001 | DONE | P0 | migration | [Complete valid capture-driven C# to Kotlin compatibility coverage](<items/MIG-001-valid-capture-compatibility.md>) |
| OAPI-000 | DONE | P0 | decision | [Decide the Swagger and OpenAPI publication contract](<items/OAPI-000-swagger-contract-decision.md>) |
| OAPI-001 | DONE | P0 | documentation | [Implement and verify Kotlin Swagger/OpenAPI documentation](<items/OAPI-001-ktor-swagger-openapi.md>) |
| REPO-001 | DONE | P0 | repository | [Stop tracking thesis reference PDFs](<items/REPO-001-untrack-reference-pdfs.md>) |
| API-001 | DONE | P1 | documentation | [Publish versioned API contract from source evidence](<items/API-001-versioned-api-documentation.md>) |
| DEC-008 | DONE | P1 | decision | [Decide the ordered multi-variable query exploration contract](<items/DEC-008-two-variable-exploration-contract.md>) |
| INV-002 | DONE | P1 | investigation | [Characterize typed staged-query data and safe binding options](<items/INV-002-staged-query-data-feasibility.md>) |
| API-002 | DONE | P1 | documentation | [Specify additive typed and bounded staged-candidate API](<items/API-002-staged-candidate-contract.md>) |
| FE-040 | DONE | P1 | frontend | [Scaffold the SvelteKit app in frontend/ beside the legacy page](<items/FE-040-sveltekit-foundation.md>) |
| FE-041 | DONE | P1 | frontend | [Define design tokens, Tailwind and shadcn-svelte theme and the Cytoscape stylesheet from one source](<items/FE-041-design-tokens-and-style-skill.md>) |
| FE-050 | DONE | P1 | frontend | [Build the token-styled base components and a /styleguide route in both themes](<items/FE-050-base-components-and-styleguide.md>) |
| FE-001 | DONE | P1 | frontend | [Add browser-level tests for authoritative frontend flows](<items/FE-001-browser-frontend-flow-tests.md>) |
| FE-031 | DONE | P1 | analysis | [Propose how to make frontend changes less error prone](<items/FE-031-frontend-reliability-proposal.md>) |
| QUAL-005 | DONE | P1 | quality | [Reproduce value-node bugs and cover every node kind against every action](<items/QUAL-005-node-kind-action-regressions.md>) |
| QUAL-006 | DONE | P1 | quality | [Map every legacy frontend behavior to a parity check for the new app](<items/QUAL-006-legacy-parity-checklist.md>) |
| BE-001 | DONE | P1 | backend | [Implement a safe typed bounded stage-query service](<items/BE-001-typed-bounded-stage-query.md>) |
| BE-002 | DONE | P1 | backend | [Expose the typed stage-query service over Ktor](<items/BE-002-staged-candidate-http-route.md>) |
| FE-002 | DONE | P1 | frontend | [Replace the node radial menu with a persistent left-click action list](<items/FE-002-left-click-node-action-menu.md>) |
| FE-004 | DONE | P1 | frontend | [Add the two-variable query exploration panel foundation](<items/FE-004-two-variable-panel-foundation.md>) |
| FE-008 | DONE | P1 | frontend | [Build a stable registry of query variables and stages](<items/FE-008-query-variable-registry.md>) |
| FE-009 | DONE | P1 | frontend | [Add numbered Scratch-like reorderable query blocks](<items/FE-009-reorderable-query-block-menu.md>) |
| FE-005 | DONE | P1 | frontend | [Fetch bounded candidates for the first query variable](<items/FE-005-first-variable-candidate-exploration.md>) |
| FE-006 | DONE | P1 | frontend | [Explore the second variable under an assumed first binding](<items/FE-006-second-variable-assumption-and-preview.md>) |
| FE-010 | DONE | P1 | frontend | [Complete ordered exploration across three or more variables](<items/FE-010-multistage-query-completion.md>) |
| QUAL-002 | DONE | P1 | quality | [Verify ordered query exploration end to end offline](<items/QUAL-002-ordered-query-end-to-end-regressions.md>) |
| DATA-001 | DONE | P2 | decision | [Decide canonical Brazilian football dataset behavior](<items/DATA-001-brazilian-dataset-decision.md>) |
| DATA-002 | DONE | P1 | data | [Add a built-in first-generation Pokémon dataset for trying the tool](<items/DATA-002-pokemon-gen1-dataset.md>) |
| QUAL-008 | DONE | P1 | quality | [Capture legacy request, response and SPARQL fixtures on PokemonGen1 with one command](<items/QUAL-008-legacy-fixture-capture-harness.md>) |
| QUAL-009 | DONE | P1 | quality | [Capture at least 15 PokemonGen1 queries covering every node kind, filter and Run Query flow](<items/QUAL-009-legacy-characterization-corpus.md>) |
| COM-001 | DONE | P1 | frontend-backend | [Characterize frontend-to-backend request flows](<items/COM-001-frontend-backend-contract.md>) |
| QUAL-010 | DONE | P1 | documentation | [Document the legacy drawn-graph request and saved-query formats field by field](<items/QUAL-010-legacy-wire-format-docs.md>) |
| FE-042 | DONE | P1 | frontend | [Model the drawn query as a typed QueryGraph with a versioned saved format](<items/FE-042-querygraph-domain-model.md>) |
| FE-043 | DONE | P1 | frontend | [Own the QueryGraph in one rune store and call the API through a typed client](<items/FE-043-store-and-typed-api-client.md>) |
| AUTH-003 | DONE | P1 | frontend | [Register, log in and log out in the new frontend](<items/AUTH-003-new-frontend-auth.md>) |
| AUTH-004 | DONE | P1 | frontend | [Clear cached server data on logout and send anonymous users from protected pages to login](<items/AUTH-004-logout-cache-and-route-guard.md>) |
| DEC-013 | DONE | P1 | decision | [Decide whether the T7 brief changes the approved authentication contract](<items/DEC-013-t7-auth-brief-differences.md>) |
| DEC-014 | DONE | P1 | decision | [Decide how the T8 brief changes the proposed-query contract of STUDY-001](<items/DEC-014-t8-study-brief-differences.md>) |
| AUTH-005 | DONE | P1 | security | [Give accounts a participant or admin role and guard the admin routes](<items/AUTH-005-admin-role-and-guard.md>) |
| BE-003 | DONE | P1 | fullstack | [Profile numeric relation values and add a between filter with readable labels](<items/BE-003-numeric-profile-and-between-filter.md>) |
| FE-026 | DONE | P1 | frontend | [Visualize a numeric filter as a range slider over a histogram](<items/FE-026-filter-range-histogram.md>) |
| FE-035 | DONE | P1 | frontend | [Cycle over the entities a numeric filter keeps, in large type and as a mini result graph](<items/FE-035-filter-cycle-preview.md>) |
| BE-004 | DONE | P1 | fullstack | [Make MAX and MIN keep every entity with the extreme value, capped by a configurable limit](<items/BE-004-max-min-all-ties.md>) |
| BUG-002 | DONE | P1 | bug | [Map relationship executor failures to the approved JSON 502 contract](<items/BUG-002-relationship-upstream-error-mapping.md>) |
| FE-003 | DONE | P1 | frontend | [Let users convert a graph relation into a projected predicate variable](<items/FE-003-predicate-variable-edge.md>) |
| FE-013 | DONE | P1 | frontend | [Render variable relations consistently and allow removing a relation](<items/FE-013-consistent-relation-visuals-and-removal.md>) |
| BUG-003 | DONE | P1 | bug | [Keep result-table selection working when the value is already in a cyclic graph](<items/BUG-003-result-selection-in-cyclic-graphs.md>) |
| BUG-004 | DONE | P1 | bug | [Run Query uses the graph group that contains the variables](<items/BUG-004-run-query-component-with-variables.md>) |
| BUG-005 | DONE | P1 | bug | [A single remaining variable is staged so literal values are not lost](<items/BUG-005-single-variable-literal-results.md>) |
| BUG-006 | DONE | P1 | bug | [Choosing a result keeps a fixed IRI neighbour as an IRI node](<items/BUG-006-result-selection-iri-neighbour.md>) |
| BUG-007 | DONE | P1 | bug | [A click that moves a little still ends a pending connection](<items/BUG-007-connection-click-with-small-move.md>) |
| BUG-008 | DONE | P1 | bug | [Edges can be added when the app is opened over plain HTTP on a LAN address](<items/BUG-008-edges-over-plain-http-lan.md>) |
| BUG-009 | DONE | P1 | bug | [Nodes added by search or Explore relationships land on top of the first node](<items/BUG-009-new-nodes-stack-on-first-node.md>) |
| BUG-012 | DONE | P1 | bug | [View SPARQL shows a MAX, MIN or other value filter as an exact value](<items/BUG-012-view-sparql-ignores-filters.md>) |
| FE-044 | DONE | P1 | frontend | [Draw and edit the query graph on a Cytoscape canvas driven by the store](<items/FE-044-graph-canvas.md>) |
| BUG-014 | DONE | P1 | bug | [Keep the node action list inside the canvas and scrollable when predicate choices overflow](<items/BUG-014-node-action-menu-scroll.md>) |
| BUG-015 | DONE | P1 | bug | [Prevent accidental self-loops when connecting nodes and render loop edges outside 120px nodes](<items/BUG-015-invisible-self-loop-and-source-click.md>) |
| DEC-015 | DONE | P1 | decision | [Decide how the T9 brief changes the questionnaire and consent contract of STUDY-002](<items/DEC-015-t9-questionnaire-brief-differences.md>) |
| STUDY-008 | DONE | P1 | fullstack | [Ask logged-in users for research consent and store it before any response](<items/STUDY-008-research-consent.md>) |
| STUDY-009 | DONE | P1 | fullstack | [Store the two questionnaire definitions and render them with the same validation on both sides](<items/STUDY-009-form-definitions.md>) |
| FE-048 | DONE | P1 | frontend | [Upload triples, load and export queries, auto layout and the guided tour](<items/FE-048-editor-utilities.md>) |
| FE-053 | DONE | P1 | refactor | [Let the query editor start from a given query and endpoint and host an extra panel](<items/FE-053-reusable-query-editor.md>) |
| DEC-012 | DONE | P2 | decision | [Decide whether persistence tests keep embedded PostgreSQL or move to Testcontainers](<items/DEC-012-test-database-engine.md>) |
| QUAL-011 | DONE | P2 | quality | [Run the persistence and real-stack tests on Testcontainers PostgreSQL](<items/QUAL-011-testcontainers-postgres.md>) |
| STUDY-006 | DONE | P1 | fullstack | [Let an admin create, edit and retire proposed tasks by drawing the reference query](<items/STUDY-006-admin-task-management.md>) |
| STUDY-007 | DONE | P1 | fullstack | [Let an admin put participants in groups and give each group its own tasks](<items/STUDY-007-participant-groups.md>) |
| STUDY-003 | DONE | P1 | fullstack | [List the proposed tasks assigned to the user and open one in the editor](<items/STUDY-003-open-proposed-task.md>) |
| STUDY-004 | DONE | P1 | fullstack | [Submit a drawn query as an answer, check it on the server and show the attempt history](<items/STUDY-004-submit-and-check-answer.md>) |
| STUDY-005 | DONE | P1 | fullstack | [End the proposed queries with a final submission that closes them for that user](<items/STUDY-005-final-submission-lock.md>) |
| STUDY-010 | DONE | P1 | fullstack | [Submit a questionnaire once, validated on the server, with progress kept per page](<items/STUDY-010-submit-form-response.md>) |
| STUDY-011 | DONE | P1 | fullstack | [Let admins export questionnaire responses as CSV and cover the whole T9 flow end to end](<items/STUDY-011-questionnaire-export-and-e2e.md>) |
| STUDY-015 | DONE | P1 | fullstack | [Replace the placeholder questionnaires with the dissertation's evaluation questionnaire](<items/STUDY-015-dissertation-questionnaire.md>) |
| STUDY-020 | REVIEW | P1 | fullstack | [Replace the dissertation questionnaire with the complete SUS plus the five notation items](<items/STUDY-020-evaluation-questionnaire-v3.md>) |
| STUDY-021 | DONE | P1 | backend | [Compute the SUS score (0-100) and the notation score (0-20) in the questionnaire CSV](<items/STUDY-021-sus-and-notation-scores.md>) |
| BUG-016 | DONE | P1 | bug | [Questionnaire CSV export only has columns of versions that were answered](<items/BUG-016-export-columns-only-for-answered-versions.md>) |
| DATA-003 | DONE | P1 | data | [Extend PokemonGen1 with per-Pokémon strengths and Pokédex lore links](<items/DATA-003-pokemon-matchups-and-lore.md>) |
| OPS-001 | DONE | P2 | operations | [Define container and JVM runtime packaging](<items/OPS-001-container-runtime.md>) |
| DEC-009 | DONE | P1 | decision | [Decide captured C# versus Kotlin health response contract](<items/DEC-009-health-response-contract.md>) |
| FE-027 | CANCELLED | P1 | frontend | [Visualize a numeric filter as a dot strip with a live count badge on the graph](<items/FE-027-filter-dot-strip-badge.md>) |
| FE-028 | DONE | P1 | frontend | [Visualize how each filter narrows the result as a funnel](<items/FE-028-filter-funnel.md>) |
| FE-029 | CANCELLED | P1 | frontend | [Show the filtered result as a live graph that changes with the range](<items/FE-029-filter-live-result-graph.md>) |
| DEC-010 | DONE | P1 | decision | [Choose which numeric-filter visualization is merged into main](<items/DEC-010-choose-filter-visualization.md>) |
| QUAL-007 | DONE | P1 | quality | [Add the new frontend test layers and a GitHub Actions CI for all gates](<items/QUAL-007-new-frontend-tests-and-ci.md>) |
| DEC-016 | DONE | P1 | decision | [Decide how the T10 brief changes the test and CI contract of QUAL-007](<items/DEC-016-t10-test-ci-brief-differences.md>) |
| OPS-006 | DONE | P1 | operations | [Run db, backend and web together with Docker Compose](<items/OPS-006-docker-compose-stack.md>) |
| DEC-017 | DONE | P1 | decision | [Decide how the T11 brief changes the deployment contract of OPS-001 and OPS-006](<items/DEC-017-t11-deploy-brief-differences.md>) |
| FE-045 | DONE | P1 | frontend | [Edit value and value-variable filters with histogram and text suggestions](<items/FE-045-filter-editor.md>) |
| FE-046 | DONE | P1 | frontend | [Run the query as ordered stages, choose values and apply them to the graph](<items/FE-046-run-query-exploration.md>) |
| FE-047 | DONE | P1 | frontend | [Show the filter funnel with switchable steps and kept/total badges](<items/FE-047-filter-funnel-and-badges.md>) |
| FE-049 | DONE | P1 | frontend | [Make the SvelteKit app the authoritative frontend and retire index2.html](<items/FE-049-legacy-cutover.md>) |
| DEC-018 | DONE | P1 | decision | [Decide how the T12 brief changes the cutover done by FE-049](<items/DEC-018-t12-cutover-brief-differences.md>) |
| DEC-019 | DONE | P1 | decision | [Decide what multiset comparison means when drawn answers run as SELECT DISTINCT](<items/DEC-019-multiset-and-distinct-answers.md>) |
| DEC-020 | DONE | P1 | decision | [Decide how saved answers are evaluated by hand and exported with a plain-text diagram](<items/DEC-020-manual-evaluation-and-submission-export.md>) |
| DOC-003 | DONE | P1 | documentation | [Document every deployment step and a hands-on learning path to do it by hand](<items/DOC-003-deployment-roadmap-and-learning-path.md>) |
| QUAL-012 | DONE | P1 | quality | [Share test helpers and serve legacy fixtures by name through MSW, checked against the API types](<items/QUAL-012-shared-test-helpers-and-fixtures.md>) |
| QUAL-013 | DONE | P2 | quality | [Drive the editor, task page and questionnaires through Playwright page objects](<items/QUAL-013-playwright-page-objects.md>) |
| QUAL-014 | DONE | P1 | quality | [Compare screenshots of /styleguide and the main screens in light and dark themes](<items/QUAL-014-screen-visual-regression.md>) |
| QUAL-015 | DONE | P1 | quality | [Run axe on every main route in both themes](<items/QUAL-015-axe-every-main-route.md>) |
| QUAL-016 | DONE | P1 | quality | [Run CI per the DEC-016 tiers and keep every Playwright report as an artifact](<items/QUAL-016-ci-tiers-and-reports.md>) |
| QUAL-017 | REVIEW | P1 | quality | [Smoke-test the Docker Compose stack through Caddy on main and nightly](<items/QUAL-017-compose-stack-smoke.md>) |
| DOC-004 | DONE | P1 | documentation | [Write a testing guide that a clean clone can follow layer by layer](<items/DOC-004-testing-guide.md>) |
| DOC-005 | DONE | P1 | documentation | [Write the checklist of questions for the university IT before go-live](<items/DOC-005-university-it-checklist.md>) |
| FE-007 | DONE | P1 | frontend | [Connect existing nodes with variable or defined predicates](<items/FE-007-node-predicate-connector.md>) |
| QUAL-003 | DONE | P1 | quality | [Make browser tests fail on unexpected external traffic](<items/QUAL-003-browser-egress-isolation.md>) |
| FE-011 | DONE | P1 | refactor | [Extract pure query calculations for ordered exploration](<items/FE-011-extract-query-calculations.md>) |
| FE-012 | DONE | P1 | quality | [Pilot checked JavaScript for extracted query calculations](<items/FE-012-javascript-typing-pilot.md>) |
| FE-015 | DONE | P1 | frontend | [Preview the concrete graph on the canvas while exploring stages](<items/FE-015-concrete-graph-hover-preview.md>) |
| FE-017 | DONE | P1 | frontend | [Show the possible graph in its own window while exploring stages](<items/FE-017-possible-graph-window.md>) |
| FE-018 | DONE | P1 | analysis | [Analyze index2.html size and plan agent-sized frontend files](<items/FE-018-index2-size-audit.md>) |
| FE-020 | DONE | P1 | refactor | [Split the index2 top-level script into ordered classic files](<items/FE-020-split-index2-top-level-script.md>) |
| FE-022 | DONE | P2 | refactor | [Move graph action menus into a controller file](<items/FE-022-graph-menu-controller.md>) |
| FE-023 | DONE | P1 | frontend | [Emphasize a variable in the graph and the stage order together on hover](<items/FE-023-variable-order-hover-emphasis.md>) |
| FE-024 | DONE | P1 | frontend | [Enlarge the possible-graph window and move long labels under their element](<items/FE-024-possible-graph-readable-labels.md>) |
| FE-025 | DONE | P1 | frontend | [Let a stage value be applied to the graph immediately with an Assume button](<items/FE-025-assume-stage-value-now.md>) |
| FE-030 | DONE | P1 | frontend | [Add a value filter to a variable node from its action list](<items/FE-030-add-value-filter-node-action.md>) |
| FE-032 | DONE | P1 | refactor | [Decide graph element kinds in one checked module](<items/FE-032-graph-element-kind-model.md>) |
| FE-033 | DONE | P1 | refactor | [Bind a variable to a value through one tested graph function](<items/FE-033-single-variable-binding-path.md>) |
| FE-034 | DONE | P1 | fullstack | [Add a variable value node that holds a filter and becomes a value when chosen](<items/FE-034-variable-value-node.md>) |
| FE-036 | DONE | P1 | frontend | [Show a kept/total badge on filter nodes and, once the variable is assumed, its actual value next to the filter](<items/FE-036-filter-count-badge.md>) |
| FE-037 | DONE | P1 | frontend | [Add a value variable from the toolbar, like Add Variable](<items/FE-037-add-value-variable-button.md>) |
| FE-038 | DONE | P1 | frontend | [Suggest matching text values while typing a filter, like Search nodes](<items/FE-038-filter-text-suggestions.md>) |
| FE-039 | DONE | P1 | frontend | [Count value-variable filters as funnel steps and show each step on its badge](<items/FE-039-filter-stack-value-variables.md>) |
| FE-051 | DONE | P1 | documentation | [Add a style skill that makes every UI change follow the tokens and the styleguide](<items/FE-051-style-skill.md>) |
| FE-056 | DONE | P1 | frontend | [Show variables with readable names and make the exploration order clearer](<items/FE-056-readable-variable-names-and-order.md>) |
| FE-057 | DONE | P1 | frontend | [Show node and predicate kinds with one colour rule and a three-column legend](<items/FE-057-node-and-predicate-notation-legend.md>) |
| FE-059 | DONE | P1 | frontend | [Name value nodes "Literal value" and "Literal value variable" and say "Multiple results"](<items/FE-059-literal-value-terminology.md>) |
| FE-060 | DONE | P1 | frontend | [Zoom the graph at a comfortable speed with the mouse wheel and trackpad](<items/FE-060-wheel-zoom-speed.md>) |
| FE-061 | DONE | P1 | frontend | [Link the editor to the study and give the task page an obvious way back to the task list](<items/FE-061-study-navigation.md>) |
| INV-001 | DONE | P1 | investigation | [Investigate Ktor HTTP-client and runtime resource lifecycle](<items/INV-001-runtime-resource-lifecycle.md>) |
| LEARN-001 | REVIEW | P1 | learning | [Learn the Linux shell and networking needed to debug a web app](<items/LEARN-001-linux-shell-networking.md>) |
| LEARN-002 | REVIEW | P1 | learning | [Learn containers by running and inspecting the app image](<items/LEARN-002-containers-docker.md>) |
| LEARN-003 | READY | P1 | learning | [Learn to reach the university server safely with SSH keys, least privilege and updates](<items/LEARN-003-server-access-hardening.md>) |
| LEARN-004 | READY | P1 | learning | [Learn the university server's network: open ports, firewall, proxies and reachability](<items/LEARN-004-server-network-firewall.md>) |
| LEARN-005 | READY | P1 | learning | [Learn to install and run the Docker Compose stack on the university server by hand](<items/LEARN-005-compose-stack-on-server.md>) |
| LEARN-006 | READY | P1 | learning | [Learn to release a version by git tag, build its images on the server and roll back](<items/LEARN-006-releases-tags-images.md>) |
| LEARN-007 | READY | P1 | learning | [Learn PostgreSQL by hand in the stack's db container: psql, roles, migrations and restores](<items/LEARN-007-postgresql-in-compose.md>) |
| LEARN-008 | READY | P1 | learning | [Learn secure password storage, sessions and login protection](<items/LEARN-008-passwords-sessions-auth.md>) |
| LEARN-009 | READY | P1 | learning | [Learn configuration and secret management for the app on the university server](<items/LEARN-009-configuration-secrets.md>) |
| LEARN-010 | READY | P1 | learning | [Learn domains and DNS by getting the app its university name and checking it with dig](<items/LEARN-010-university-dns-name.md>) |
| LEARN-011 | READY | P1 | learning | [Learn HTTPS and reverse proxying with Caddy, either with its own certificates or behind the university proxy](<items/LEARN-011-https-reverse-proxy.md>) |
| LEARN-012 | READY | P1 | learning | [Learn CI/CD with GitHub Actions and a safe deploy path to the university server](<items/LEARN-012-github-actions-cicd.md>) |
| LEARN-013 | READY | P1 | learning | [Learn monitoring, logs, backups and incident runbooks for the app on the university server](<items/LEARN-013-observability-backups-runbooks.md>) |
| LEARN-014 | READY | P1 | learning | [Learn the go-live checklist for a safe and legal user test on the university server](<items/LEARN-014-go-live-user-testing.md>) |
| QUAL-001 | DONE | P1 | quality | [Replay recorded Wikidata success and controlled error route fixtures](<items/QUAL-001-recorded-wikidata-routes.md>) |
| MIG-002 | DONE | P1 | migration | [Retire the C# project after compatibility and operations gates](<items/MIG-002-retire-csharp-project.md>) |
| OPS-008 | DONE | P1 | operations | [Choose HTTPS by Caddy certificates or behind the university proxy with one setting](<items/OPS-008-https-mode-switch.md>) |
| OPS-009 | DONE | P1 | operations | [Back up PostgreSQL on a schedule with retention and restore it into a fresh stack](<items/OPS-009-database-backups-and-restore.md>) |
| OPS-010 | DONE | P2 | operations | [Write readable backend logs, rotate container logs and cap service resources](<items/OPS-010-logs-and-resource-limits.md>) |
| OPS-011 | REVIEW | P1 | operations | [Install, update, roll back, restore and rotate secrets on the server by following one runbook](<items/OPS-011-deploy-runbook.md>) |
| QUAL-004 | DONE | P1 | quality | [Make browser tests wait for the startup layout before setting the viewport](<items/QUAL-004-startup-layout-viewport-race.md>) |
| QUAL-019 | DONE | P1 | quality | [Prove no route or trick reaches admin or another participant's data](<items/QUAL-019-access-control-matrix.md>) |
| QUAL-020 | DONE | P1 | quality | [Prove client input cannot inject SPARQL into generated queries](<items/QUAL-020-sparql-injection-suite.md>) |
| QUAL-021 | DONE | P1 | quality | [Stop remote endpoints from reaching internal hosts and bound uploads](<items/QUAL-021-ssrf-and-uploads.md>) |
| QUAL-022 | DONE | P1 | quality | [Prove errors, logs and exports leak nothing and rendered data cannot run script](<items/QUAL-022-leaks-xss-headers.md>) |
| SEC-001 | CANCELLED | P1 | security | [Decide and implement production endpoint, upload, and cache boundaries](<items/SEC-001-production-boundaries.md>) |
| STUDY-001 | DONE | P1 | fullstack | [Let a logged-in user solve proposed queries and submit answers once](<items/STUDY-001-proposed-queries-and-submission.md>) |
| STUDY-002 | DONE | P1 | fullstack | [Show two questionnaires to logged-in users and store their answers](<items/STUDY-002-questionnaires.md>) |
| STUDY-012 | DONE | P1 | fullstack | [Build two feature-rich proposed queries in the editor end to end and show what the database stored and returned](<items/STUDY-012-query-creation-test.md>) |
| STUDY-013 | DONE | P1 | fullstack | [Offer the Brasileirão 2023 example questions as proposed tasks the user can solve like a tester](<items/STUDY-013-brasileirao-practice-tasks.md>) |
| STUDY-014 | DONE | P1 | fullstack | [Mark on the task list whether each task was already attempted or solved](<items/STUDY-014-task-done-markers.md>) |
| STUDY-016 | DONE | P1 | fullstack | [Save a drawn answer, with or without variables, and show the participant no correctness](<items/STUDY-016-save-answer-without-feedback.md>) |
| STUDY-017 | DONE | P1 | fullstack | [Let an admin review each participant's last saved answer beside the task's reference query](<items/STUDY-017-admin-submission-review.md>) |
| STUDY-018 | DONE | P1 | fullstack | [Export the last saved answers as a ZIP with plain-text diagrams for manual or AI-assisted grading](<items/STUDY-018-submission-export-plain-text.md>) |
| STUDY-019 | REVIEW | P1 | fullstack | [Show the approved research terms on the consent screen and require the adult declaration](<items/STUDY-019-research-consent-text.md>) |
| STUDY-022 | REVIEW | P1 | fullstack | [Load the five PokemonGen1 research tasks R1-R5 as proposed tasks for the test group](<items/STUDY-022-research-pokemon-tasks.md>) |
| BE-006 | DONE | P2 | backend | [List the selectable endpoints over GET /api/endpoints](<items/BE-006-built-in-endpoints-route.md>) |
| BE-007 | DONE | P2 | backend | [Report database connectivity on GET /health without failing the query API](<items/BE-007-health-database-status.md>) |
| BUG-010 | DONE | P2 | bug | [A MAX or MIN value applied with an empty value field reopens with text filters only](<items/BUG-010-max-min-reopens-as-text.md>) |
| BUG-011 | DONE | P2 | bug | [Searching a team name on a built-in dataset lists goals and matches but not the team](<items/BUG-011-local-search-misses-exact-team-names.md>) |
| BUG-013 | DONE | P2 | bug | [The tour says a literal value variable offers MAX and MIN](<items/BUG-013-tour-value-variable-max-min.md>) |
| DOC-002 | DONE | P2 | documentation | [Reconcile migration and compatibility documentation](<items/DOC-002-reconcile-migration-docs.md>) |
| FE-054 | DONE | P2 | frontend | [Rewrite the guided tour for the current editor's features](<items/FE-054-tour-for-current-editor.md>) |
| DOC-006 | DONE | P2 | frontend | [Add an in-app /help page with screenshots one command can regenerate](<items/DOC-006-user-guide-with-screenshots.md>) |
| DOC-007 | DONE | P2 | documentation | [Bring the README's current status in line with the cutover and the deploy work](<items/DOC-007-readme-current-status.md>) |
| DOC-008 | DONE | P2 | documentation | [Rewrite the README around the application and its features](<items/DOC-008-readme-application-focus.md>) |
| FE-014 | DONE | P2 | frontend | [Make mouse-wheel zoom on the graph less sensitive](<items/FE-014-gentler-wheel-zoom.md>) |
| FE-016 | DONE | P2 | frontend | [Show the Remove relation action in red](<items/FE-016-red-remove-relation-action.md>) |
| FE-019 | DONE | P2 | refactor | [Move index2 inline CSS to its own stylesheet](<items/FE-019-extract-index2-css.md>) |
| FE-021 | DONE | P2 | refactor | [Move pure possible-graph and menu decisions into checked modules](<items/FE-021-pure-possible-graph-and-menu-logic.md>) |
| FE-052 | DONE | P2 | frontend | [Undo and redo query graph edits from the store](<items/FE-052-undo-redo.md>) |
| FE-055 | DONE | P2 | frontend | [Open the editor on the PokemonGen1 dataset by default](<items/FE-055-default-endpoint-pokemon.md>) |
| FE-062 | DONE | P2 | frontend | [Hide the Class node kind from the graph legend and the help page](<items/FE-062-hide-class-from-legend-and-help.md>) |
| INV-003 | DONE | P2 | analysis | [Propose other query types the tool could support](<items/INV-003-query-types-proposal.md>) |
| OPS-002 | BLOCKED | P2 | operations | [Define DNS TLS reverse-proxy and production CORS policy](<items/OPS-002-dns-tls-cors.md>) |
| OPS-003 | CANCELLED | P2 | operations | [Produce AWS deployment plan](<items/OPS-003-aws-deployment-plan.md>) |
| OPS-004 | BLOCKED | P2 | operations | [Define monitoring backup and recovery plan](<items/OPS-004-monitoring-backup.md>) |
| OPS-005 | BLOCKED | P2 | operations | [Design a new Kotlin deployment workflow after hosting is chosen](<items/OPS-005-design-kotlin-deployment-workflow.md>) |
| OPS-007 | DONE | P2 | operations | [Start only PostgreSQL for local development and reach it from ./gradlew run](<items/OPS-007-local-dev-database.md>) |
| OPS-012 | REVIEW | P2 | operations | [Serve HTTPS with a DNS-01 certificate when the university offers no name or ports 80/443](<items/OPS-012-dns-https-mode.md>) |
| OPS-013 | DONE | P2 | operations | [Serve a trusted HTTPS certificate on a free DuckDNS name (mode duckdns)](<items/OPS-013-duckdns-https-mode.md>) |
| QUAL-018 | DONE | P2 | quality | [Fail CI if jQuery or legacy page files come back, and confirm every test layer is green](<items/QUAL-018-legacy-free-guard.md>) |
| QUAL-023 | DONE | P2 | quality | [Prove oversized or slow requests cannot exhaust the server](<items/QUAL-023-resource-limits.md>) |
