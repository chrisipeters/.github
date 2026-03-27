# .github

Shared GitHub Actions workflows for the [Menoko](https://github.com/chrisipeters/Menoko) ecosystem.

## Reusable Workflows

### `dotnet-build-test.yml`

Restores, builds, and tests a .NET solution.

**Inputs:**

| Input | Required | Description |
|-------|----------|-------------|
| `dotnet-version` | Yes | .NET SDK version(s). Supports multiline for multiple versions. |
| `solution-name` | Yes | Solution file name (e.g., `Menoko.sln`) |

**Usage:**

```yaml
jobs:
  build-and-test:
    uses: chrisipeters/.github/.github/workflows/dotnet-build-test.yml@main
    with:
      dotnet-version: '10.0.x'
      solution-name: 'MyProduct.sln'
```

**Multiple .NET versions:**

```yaml
    with:
      dotnet-version: |
        8.0.x
        10.0.x
      solution-name: 'MyProduct.sln'
```
