# terraform-provider-logtail
[![build](https://github.com/BetterStackHQ/terraform-provider-logtail/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/BetterStackHQ/terraform-provider-logtail/actions/workflows/build.yml)
[![tests](https://github.com/BetterStackHQ/terraform-provider-logtail/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/BetterStackHQ/terraform-provider-logtail/actions/workflows/test.yml)
[![documentation](https://img.shields.io/badge/-documentation-blue)](https://registry.terraform.io/providers/BetterStackHQ/logtail/latest/docs)

Terraform (0.13+) provider for [Better Stack Telemetry](https://betterstack.com/logs) (formerly *Logtail.com*).

> **The [Better Stack provider](https://registry.terraform.io/providers/BetterStackHQ/betterstack/latest) replaces this provider.** It manages every Better Stack product, from uptime monitoring and on-call to logs, metrics and errors, with one provider and one API token, and new features go only into it. This provider keeps getting bug fixes. To move your existing resources without recreating them, run `betterstack terraform migrate` from the Better Stack CLI and follow the [migration guide](https://registry.terraform.io/providers/BetterStackHQ/betterstack/latest/docs/guides/migration).

## Installation

```terraform
terraform {
  required_version = ">= 0.13"
  required_providers {
    logtail = {
      source = "BetterStackHQ/logtail"
      version = ">= 10.9.3"
    }
  }
}
```

## Example usage

See [`/examples` directory](./examples) for multiple ready-to-use examples.
Here's a simple one to get you started:

```terraform
provider "logtail" {
  # `api_token` can be omitted if LOGTAIL_API_TOKEN env var is set.
  api_token = "XXXXXXXXXXXXXXXXXXXXXXXX"
}

resource "logtail_source" "this" {
  name     = "Production Server"
  platform = "ubuntu"
}

output "logtail_source_token" {
  value = logtail_source.this.token
}
```

## Documentation

See [Better Stack Telemetry API docs](https://betterstack.com/docs/logs/api/getting-started/) to obtain API token and get the complete list of parameter options.
Or explore the [Terraform Registry provider documentation](https://registry.terraform.io/providers/BetterStackHQ/logtail/latest/docs).

## Development

> PREREQUISITE: [go1.26+](https://golang.org/dl/).

```shell script
git clone https://github.com/betterstackhq/terraform-provider-logtail && \
  cd terraform-provider-logtail

make help
```

## Releasing New Versions

Simply push a new tag `vX.Y.Z` to GitHub and a new version will be built and released automatically through a GitHub action.
