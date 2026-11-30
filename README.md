# retry

> [!IMPORTANT]
> **This repository has moved and is archived.** Development continues at
> [https://github.com/rdkcentral/retry](https://github.com/rdkcentral/retry).
> Please open issues and pull requests there.

retry provides simple task retry logic.

[![Apache V2 License](http://img.shields.io/badge/license-Apache%20V2-blue.svg)](https://github.com/xmidt-org/retry/blob/main/LICENSE)
[![GitHub release](https://img.shields.io/github/release/xmidt-org/retry.svg)](CHANGELOG.md)
[![PkgGoDev](https://pkg.go.dev/badge/github.com/xmidt-org/retry)](https://pkg.go.dev/github.com/xmidt-org/retry)


## Summary

retry provides simple ways of executing tasks with configurable retry semantics.  A focus is place on external configuration driving the retry behavior.  Tasks may be executed without retries, with a constant interval between retries, or using an exponential backoff.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Install](#install)
- [Contributing](#contributing)

## Code of Conduct

This project and everyone participating in it are governed by the [XMiDT Code Of Conduct](https://xmidt.io/docs/community/code_of_conduct/). 
By participating, you agree to this Code.

## Install

go get -u github.com/xmidt-org/retry

## Contributing

Refer to [CONTRIBUTING.md](CONTRIBUTING.md).
