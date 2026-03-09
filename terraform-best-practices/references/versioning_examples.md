# Terraform Semantic Versioning Examples

Guidelines for when to bump which part of the `MAJOR.MINOR.PATCH` version number.

## MAJOR (Breaking Changes)
*Increment when you break the module's public interface or cause resource recreation.*

- **Removing a variable**: Deleting an existing `variable "name" {}`.
- **Changing a variable type**: Converting `type = string` to `type = list(string)`.
- **Renaming an output**: Changing `output "id" {}` to `output "vpc_id" {}`.
- **Removing an output**: Deleting an existing `output "name" {}`.
- **Breaking Resource Changes**: Changing an attribute that forces a resource to be deleted and recreated (e.g., `name` on a DB instance in some providers).

## MINOR (New Features)
*Increment when you add backwards-compatible functionality.*

- **Adding an optional variable**: Adding `variable "new_feature" { default = null }`.
- **Adding an output**: Adding a new `output "public_ip" {}`.
- **New Resource**: Adding an optional sub-resource (e.g., a secondary security group rule).

## PATCH (Bug Fixes & Refactors)
*Increment when you fix a bug or refactor internal code without changing the interface.*

- **Internal logic changes**: Changing the way a local value is calculated.
- **Documentation updates**: Fixing typos in the `README.md`.
- **Internal Refactoring**: Moving a resource into a `module` block internally, as long as it doesn't change the final infrastructure state (using `moved` blocks).
- **Fixing Defaults**: Correcting a typo in a variable's `default` value that was previously incorrect.

---

## The "Bump Check" Process
1.  **Analyze**: Did you change `variables.tf` or `outputs.tf`?
2.  **Verify**: If yes, is the change backwards-compatible?
3.  **Test**: Run `go test ./tests/...` to ensure no regressions.
4.  **Tag**: Apply the new git tag (e.g., `v1.2.0`).
