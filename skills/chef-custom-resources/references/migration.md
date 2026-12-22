# New cookbooks and full migrations

## Assess before migrating

Inventory the documented API, recipes, attributes, definitions, providers,
helpers and resources. Compare ChefSpec coverage, test recipes, InSpec
profiles and the platform matrix. Use `bin/cookbook-helpers` from the
skill directory to check platforms, Kitchen alignment and stale references.

Recommend migration when the product and resource API are still useful.
Recommend deprecation when built-in Chef resources replace the cookbook
or the product is retired. Flag unclear ownership or compatibility choices
for the maintainer. Assessment ends here unless changes were requested.

## Build the replacement

1. Use the [research guide](research-phase.md) to check vendor packages,
   architectures, source builds and platform support. Record durable
   findings and owner decisions in the cookbook's `AGENTS.md`.
2. Follow the [cookbook layout](cookbook-structure.md). Use Policyfile
   dependencies and run `chef install Policyfile.rb`. Keep deliberate legacy
   dependencies until their replacement is verified.
3. Use [custom resources](custom-resource-patterns.md) with
   `unified_mode true`, explicit `provides`, shared property partials and
   helper modules. Replace legacy providers and move recipe logic into
   actions. Preserve repository names, URLs, signing keys and enablement
   defaults. Remove owned artefacts on delete while protecting shared data.
4. Map supported platforms in metadata to Kitchen and CI. Check driver
   overrides, named run lists and verifier paths. Prefer Dokken where it
   exercises the behaviour. Use the [exec guide](exec-driver-patterns.md)
   or a VM for host-specific tests. Keep Windows coverage on Windows.
   Verify the existing shared workflow contract at its pinned revision.
5. Add ChefSpec coverage for each resource and helper. Exercise the main
   workflow in the default Kitchen suite. Put test recipes in the test
   cookbook and controls under `test/integration/<suite>/controls/`.
   Check for profile filters that silently skip controls in containers.
6. Document each resource. For a full migration, check that legacy public
   recipes, attributes and providers are gone. Link `migration.md` from
   the README and show how to replace old calls. Use a breaking `feat!`
   title for removal of the old API.

Return to the [verification and publication steps](../SKILL.md#implement-and-verify).
Run the default suite as well as suites covering changed code paths.
