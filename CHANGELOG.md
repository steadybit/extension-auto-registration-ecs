# Changelog

## v1.1.5

### Dependency updates

- github.com/aws/aws-sdk-go-v2/* (15 modules)
- github.com/aws/smithy-go v1.29.0 → v1.31.2

## v1.1.4

### Dependency updates

- github.com/aws/aws-sdk-go-v2/* (15 modules)
- github.com/aws/smithy-go v1.28.11 → v1.29.0
- github.com/cenkalti/backoff/v7 v7.0.3 (added)
- github.com/ebitengine/purego v0.11.2 (added)
- github.com/elastic/go-sysinfo v1.15.5 → v1.16.0
- github.com/grpc-ecosystem/grpc-gateway/v2 v2.31.0 → v2.34.0
- github.com/steadybit/extension-kit v1.13.2 → v1.13.4
- go.opentelemetry.io/auto/sdk v1.2.1 → v1.2.2
- go.opentelemetry.io/otel/* v1.47.0 → v1.48.0 (7 modules)
- go.yaml.in/yaml/v3 v3.0.5 → v3.0.6
- golang.org/x/net v0.62.0 → v0.64.0
- golang.org/x/text v0.43.0 → v0.44.0
- google.golang.org/genproto/* v0.0.0-20260928230214-8a89bd6388cc → v0.0.0-20261202194610-22e8acf14972 (2 modules)
- google.golang.org/grpc v1.84.0 → v1.85.0

## v1.1.3

- build(deps): bump alpine from 3.24 to 3.25
- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- build(deps): bump github.com/steadybit/extension-kit

## v1.1.2

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- chore(deps): bump extension-kit to v1.13.1

## v1.1.1

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- build(deps): bump github.com/steadybit/extension-kit

## v1.1.0

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- build(deps): bump github.com/steadybit/extension-kit
- ci: CLA check with a GitHub App token (#263)
- ci: stop passing unused secrets to the shared workflow (#269)
- feat: configurable credentials for the agent API (#270)

## v1.0.29

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs

## v1.0.28

- chore(deps): bump golang.org/x/net to v0.62.0

## v1.0.27

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs

## v1.0.26

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- build(deps): bump github.com/steadybit/extension-kit

## v1.0.25

- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2

## v1.0.24

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- chore(deps): bump golang.org/x/net to v0.61.0
- fix: treat a null registrations body as empty instead of panicking

## v1.0.23

- Add OpenTelemetry tracing support
- Update dependencies

## v1.0.22

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs

## v1.0.21

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs

## v1.0.20

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- build(deps): bump github.com/stretchr/testify from 1.12.0 to 1.12.1
- build(deps): bump golang from 1.26-alpine to 1.27-alpine

## v1.0.19

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- build(deps): bump github.com/stretchr/testify from 1.11.1 to 1.12.0
- chore(deps): bump steadybit kits and drop Go patch pin (#222)

## v1.0.18

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs

## v1.0.17

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- build(deps): bump github.com/jarcoal/httpmock from 1.4.1 to 1.4.2
- build(deps): bump github.com/steadybit/extension-kit

## v1.0.16

- chore(deps): update dependencies

## v1.0.15

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- ci: skip build on .trivyignore.yml-only changes [skip ci]

## v1.0.14

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- build(deps): bump github.com/steadybit/extension-kit
- chore: update Go to 1.26.5
- refactor: apply go fix modernizations

## v1.0.13

- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2

## v1.0.12

- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- build(deps): bump github.com/steadybit/extension-kit

## v1.0.11

- build(deps): bump alpine from 3.23 to 3.24
- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs

## v1.0.10

- build(deps): bump github.com/aws/aws-sdk-go-v2/config
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ec2
- build(deps): bump github.com/aws/aws-sdk-go-v2/service/ecs
- chore: update dependencies
- feat: add weekly auto patch-release workflow

## v1.0.9

- Bump Go to 1.26.3
- Update dependencies

## v1.0.8

- Bump Go to 1.25.9
- Update dependencies

## v1.0.7

- Update dependencies

## v1.0.6

- Update dependencies

## v1.0.5

- Update dependencies

## v1.0.4

- Update dependencies

## v1.0.3

- Update dependencies

## v1.0.2

- Update dependencies

## v1.0.1

- Initial release
