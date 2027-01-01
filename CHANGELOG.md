# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/argument/v2 to v2.13.16, github.com/onsi/gomega to v1.45.0

## v1.2.31

- chore: update Go to 1.27.5 and github.com/bborbe/argument/v2 to v2.13.14

## v1.2.30

- chore: update github.com/bborbe/argument/v2 to v2.13.13

## v1.2.29

- chore: remove stale vulnerability ignore IDs that no longer apply

## v1.2.28

- chore: update Go to 1.27.4 and github.com/bborbe/argument/v2 to v2.13.10

## v1.2.27

- chore: update go module dependencies

## v1.2.26

- chore: update github.com/bborbe/argument/v2 to v2.13.9

## v1.2.25

- chore: update github.com/bborbe/argument/v2 to v2.13.8

## v1.2.24

- chore: update go module dependencies

## v1.2.23

- chore: update Go to 1.27.3

## v1.2.22

- chore: update go module dependencies

## v1.2.21

- chore: update Go to 1.27.2 and github.com/bborbe/argument/v2 to v2.13.6, github.com/onsi/gomega to v1.44.0

## v1.2.20

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v1.2.19

- chore: update github.com/bborbe/argument/v2 to v2.13.3

## v1.2.18

- chore: update Go to 1.27.1

## v1.2.17

- chore: update github.com/bborbe/argument/v2 to v2.13.2, github.com/onsi/gomega to v1.43.0

## v1.2.16

- chore: update github.com/bborbe/argument/v2 to v2.13.0

## v1.2.15

- chore: update github.com/bborbe/argument/v2 to v2.12.37

## v1.2.14

- chore: update Go to 1.27.0 and github.com/bborbe/argument/v2 to v2.12.36

## v1.2.13
- chore: bump golangci-lint to v2.13.1 and errcheck to v1.20.0 for Go 1.27 support

## v1.2.12

- update Go to 1.26.6 and update dependencies

## v1.2.11

- bump alpine base image to 3.24
- bump bborbe/argument, collection, errors, math, parse, run, time, validation deps
- bump getsentry/sentry-go, prometheus, golang.org/x deps

## v1.2.10

- security: bump golang.org/x/net to v0.55.0 (CVE-2026-25680)
- security: bump Go 1.26.3 to 1.26.4 (stdlib GO-2026-5039 net/textproto, GO-2026-5037 crypto/x509)

## v1.2.9

- Switch arg parsing from bborbe/flagenv to bborbe/argument/v2

## v1.2.8

- Migrate to tools.env + Makefile @version pattern
- Remove tools.go, drop vendor directory
- Update Go to 1.26.3, Dockerfile base images to latest
- Update dependencies (glog, gomega, go-cmp, net, sys, text)
- Add GitHub Actions CI workflow

## v1.2.7

- Migrate to tools.env + Makefile @version pattern; remove tools.go

## v1.2.6

- Go mod update

## v1.2.5

- Go mod update

## v1.2.4

- Go mod update

## v1.2.3

- Go mod update

## v1.2.2

- Go mod upgrade

## v1.2.1

- Cleanup

## v1.2.0

- Use go modules
- Allow multi tags

## v1.1.0

- Use deps instead glide
- Include docker build
- Include Jenkinsfile
