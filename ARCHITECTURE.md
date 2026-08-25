# Architecture

## Purpose

Public Go prototype of a Terraform provider for Qovery, last materially developed in 2021.

## Main areas

- main.go starts the provider binary.
- qovery/ contains provider and resource implementation.
- docs/resources documents exposed resources.
- examples contains example Terraform configurations.

## Change flow

Repository manifests and checked-in configuration define how source becomes a build, package, report, example, or documentation artifact. Keep changes inside the owning area and follow explicit dependencies rather than copying behavior between components.

## Boundaries

External services, credentials, and deployment environments are not represented by source code alone. Local validation should use documented fixtures or configuration and must not embed secrets.

## Failure and verification

Start with the narrowest affected command, inspect its direct inputs, and expand to repository-level validation. If a required external system is unavailable, record that verification gap instead of claiming success.

