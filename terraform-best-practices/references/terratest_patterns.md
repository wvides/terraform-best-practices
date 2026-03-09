# Infrastructure Testing with Terratest

## Core Principles
1.  **Isolated Environments**: Run tests in dedicated sandboxes.
2.  **Short-Lived Resources**: Always use `defer terraform.Destroy` to prevent cloud waste.
3.  **Idempotency**: Verify that running `apply` twice results in no changes.

## Testing Life Cycle Examples

### 1. Init and Plan Only
Use this to verify that your code is syntactically correct and the plan is "clean" without actually creating real resources. This is faster and safer for basic PR checks.
```go
func TestModulePlan(t *testing.T) {
	terraformOptions := &terraform.Options{
		TerraformDir: "../",
	}

	// Just run init and plan
	plan := terraform.InitAndPlan(t, terraformOptions)

	// Verify the plan output contains expected resources
	assert.Contains(t, plan, "aws_instance.web")
	assert.Contains(t, plan, "Plan: 1 to add, 0 to change, 0 to destroy")
}
```

### 2. Full Apply and Destroy (The Standard)
The most common pattern for verifying behavioral correctness.
```go
func TestModuleApply(t *testing.T) {
	terraformOptions := &terraform.Options{
		TerraformDir: "../",
	}

	defer terraform.Destroy(t, terraformOptions)
	terraform.InitAndApply(t, terraformOptions)

	output := terraform.Output(t, terraformOptions, "instance_id")
	assert.NotEmpty(t, output)
}
```

## Example: Multiple Tests in One Suite
You can define multiple test functions in the same `_test.go` file to cover different configurations or "flavors" of your module.

```go
package test

import (
	"testing"
	"github.com/gruntwork-io/terratest/modules/terraform"
	"github.com/stretchr/testify/assert"
)

// Test 1: Verify the default configuration works
func TestBasicModule(t *testing.T) {
	opts := &terraform.Options{
		TerraformDir: "../",
		Vars: map[string]interface{}{
			"instance_count": 1,
		},
	}
	defer terraform.Destroy(t, opts)
	terraform.InitAndApply(t, opts)

	ids := terraform.OutputList(t, opts, "instance_ids")
	assert.Equal(t, 1, len(ids))
}

// Test 2: Verify a "High Availability" configuration
func TestHAModule(t *testing.T) {
	opts := &terraform.Options{
		TerraformDir: "../",
		Vars: map[string]interface{}{
			"instance_count": 3,
			"enable_ha":      true,
		},
	}
	defer terraform.Destroy(t, opts)
	terraform.InitAndApply(t, opts)

	ids := terraform.OutputList(t, opts, "instance_ids")
	assert.Equal(t, 3, len(ids))
}

// Test 3: Validation test (should fail if vars are wrong)
func TestInvalidModule(t *testing.T) {
	opts := &terraform.Options{
		TerraformDir: "../",
		Vars: map[string]interface{}{
			"instance_count": -1, // Invalid input
		},
	}
	// We expect this to fail during the plan/apply stage
	_, err := terraform.InitAndPlanE(t, opts)
	assert.Error(t, err)
}
```

## Running Tests
Run all tests in the directory:
```bash
go test -v .
```
Run a specific test:
```bash
go test -v -run TestBasicModule
```
