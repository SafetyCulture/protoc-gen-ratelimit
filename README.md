# protoc-gen-ratelimit

`protoc-gen-ratelimit` is a plugin for the Google Protocol Buffers compiler (`protoc`). Given protobuf files annotated with rate limits, it generates:

- `ratelimit_bucketer.lua`: a Lua module exposing `get_ratelimit_bucket(method, path)` that maps incoming requests to rate limit buckets.
- `config.yaml`: a descriptor configuration for [envoyproxy/ratelimit](https://github.com/envoyproxy/ratelimit).

## Installation

Requires Go 1.23 or later (see `go.mod`) and `protoc`.

```bash
go install github.com/SafetyCulture/protoc-gen-ratelimit/cmd/protoc-gen-ratelimit@latest
```

This installs the `protoc-gen-ratelimit` binary into `$(go env GOPATH)/bin` (or `$(go env GOBIN)` if set). Make sure that directory is on your `PATH` so `protoc` can find the plugin.

## Usage

The plugin is invoked by passing the `--ratelimit_out` and `--ratelimit_opt` options to `protoc`:

```bash
mkdir -p out
protoc \
  --proto_path=. \
  --ratelimit_out=out \
  --ratelimit_opt=ratelimit-config.yaml \
  path/to/service.proto
```

- `--ratelimit_out` is the output directory. The plugin writes `ratelimit_bucketer.lua` and `config.yaml` into this directory.
- `--ratelimit_opt` is the path to the plugin's YAML configuration file (see [Configuration](#configuration)). The file is read relative to the working directory. If `--ratelimit_opt` is omitted, the plugin reads `config.yaml` from the working directory.
- Because the generated configuration is always named `config.yaml`, use an output directory separate from the input configuration file (or give the input a different name) so the generated file does not overwrite the input.

The annotations are defined in [`s12/protobuf/ratelimit/annotations.proto`](s12/protobuf/ratelimit/annotations.proto). Add this repository (or a copy of the annotations file) to your `--proto_path` and import it:

```proto
import "s12/protobuf/ratelimit/annotations.proto";
```

### Annotations

Rate limits can be applied at the service or method level:

- `s12.protobuf.ratelimit.api_limit` on a service applies limits to all methods in that service unless overridden by a method-level limit.
- `s12.protobuf.ratelimit.limit` on a method sets limits for that method.
- `limits` can be set on either option. `bucket` applies only to method-level options; a service-level `bucket` is accepted by the proto definition but currently has no effect. Do not set both `limits` and `bucket` on the same option.

For a service or method with `limits`, the rate limit bucket used by the generated Lua module is:

- For service-level `limits`: the fully qualified service name (for example `api.tasks.v1.TasksService`).
- For method-level `limits`: the default gRPC path `/<package>.<Service>/<Method>` (for example `/api.tasks.v1.TasksService/CreateTask`).

Setting `bucket` on a method groups multiple methods under a shared custom bucket; the generated Lua module returns `custom_bucket:<bucket>` for those methods.

Here is an example:

```proto
syntax = "proto3";

package api.tasks.v1;

import "s12/protobuf/ratelimit/annotations.proto";

service TasksService {
  option (s12.protobuf.ratelimit.api_limit) = {
    limits: {
      key: "public_api",
      value: {
        unit: "minute"
        requests_per_unit: 100
      }
    }
    limits: {
      key: "private_api",
      value: {
        unit: "minute"
        requests_per_unit: 400
      }
    }
  };

  // CreateTask is used to create a new task.
  rpc CreateTask(CreateTaskRequest) returns (CreateTaskResponse) {
    option (s12.protobuf.ratelimit.limit) = {
      limits: {
        key: "public_api",
        value: {
          unit: "minute"
          requests_per_unit: 10
        }
      }
      limits: {
        key: "private_api",
        value: {
          unit: "minute"
          requests_per_unit: 20
        }
      }
    };
  }

  // GetTask returns a task by id.
  rpc GetTask(GetTaskRequest) returns (GetTaskResponse) {}

  rpc AddComment(AddCommentRequest) returns (AddCommentResponse) {
    option (s12.protobuf.ratelimit.limit) = {
      bucket: "TaskComments" // Custom bucket, so AddComment and UpdateComment can share a ratelimit
    };
  }
  rpc UpdateComment(UpdateCommentRequest) returns (UpdateCommentResponse) {
    option (s12.protobuf.ratelimit.limit) = {
      bucket: "TaskComments" // Custom bucket, so AddComment and UpdateComment can share a ratelimit
    };
  }
}
```

The Lua module also uses `google.api.http` annotations on methods, when present, to map HTTP methods and paths to the corresponding bucket. Path parameters such as `{id}` are matched by pattern, and methods without a `google.api.http` rule are mapped using their default gRPC path with the `POST` method. Unmatched requests return the bucket `"other"`.

## Configuration

Additional or default limits are configured in the YAML file given to `--ratelimit_opt`:

```yaml
domain: my_domain
descriptors:
  - api_class
  - user_id
  - bucket # Must be the final descriptor
default_limits:
  # Rate limit applied to the `TaskComments` custom bucket
  - key: "public_api||custom_bucket:TaskComments"
    value:
      unit: minute
      requests_per_unit: 20
```

- `domain` (optional): written to the generated configuration's `domain` field.
- `descriptors` (required): ordered list of descriptor names. The final descriptor is conventionally `bucket`.
- `default_limits` (optional): list of default limits applied on top of those declared in proto annotations. Each entry has a `key` and a `value` containing `unit` and `requests_per_unit`, or `unlimited: true`.
- `delimiter` (optional): separator used in limit keys. Defaults to `|`.

The format for `key` in both the configuration file and proto annotations is a delimiter-separated string of values corresponding to the `descriptors` list, in order. Each segment maps to the descriptor at the same position; empty segments are emitted without a `value`, which in envoyproxy/ratelimit matches any value for that descriptor. For annotations, the bucket name is appended automatically, so annotation keys must leave the final (bucket) field empty or omit it. If the final field is populated, the bucket name is appended to that value and the limit will not match the bucket returned by Lua.

For example, with descriptors `api_class`, `user_id`, and `bucket`, the key `public_api||custom_bucket:TaskComments` maps to `api_class=public_api`, `user_id` with no value (matching any user ID), and `bucket=custom_bucket:TaskComments`.

### Example configuration

```yaml
domain: my_domain
descriptors:
  - api_class
  - user_id
  - bucket # Must be the final descriptor
default_limits:
  # All APIs have a limit of 800 RPM
  - key: ""
    value:
      unit: minute
      requests_per_unit: 800

  # Private APIs have no limits by default
  - key: "private_api"
    value:
      unlimited: true

  # This customer is running a migration, temporarily increase their limit
  - key: "|user_abc122"
    value:
      unlimited: true

  # Rate limit applied to the `TaskComments` custom bucket
  - key: "public_api||custom_bucket:TaskComments"
    value:
      unit: minute
      requests_per_unit: 20
```

A complete example can be found in [`fixtures/tasks.proto`](fixtures/tasks.proto), with the generated reference output in [`fixtures/_generated/`](fixtures/_generated/).

## Development

Run the tests with:

```bash
go test ./...
```

Linting is configured with [pre-commit](https://pre-commit.com/) (see `.pre-commit-config.yaml`). Install it once and run all hooks with:

```bash
pre-commit install
pre-commit run -a
```

This repo uses [buf](https://buf.build) to build Protocol Buffers.

- To regenerate the descriptor set used by the tests, run `buf build -o fixtures/image.bin` (also wired up via `go generate ./...`).
- To regenerate the Go code from the protobuf definitions, run `buf generate`. This uses the `go` plugin configured in `buf.gen.yaml`, so `protoc-gen-go` must be available on your `PATH`.
- The expected generated outputs in `fixtures/_generated/` are committed and compared against generator output by the unit tests.

Note: `buf.lock` uses the legacy v1 lock format and pins an older `googleapis` commit. If `buf build` fails to resolve `google/api/annotations.proto` with a newer `buf` release, refresh the dependency using a `buf` version that supports the legacy v1 lock format.
