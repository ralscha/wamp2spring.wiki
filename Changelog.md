# Changelog

## Current development line

The repository currently builds as `4.0.0-SNAPSHOT` and has grown well beyond the original `2.x` wiki documentation.

Notable capabilities present in the current source tree include:

- Spring Framework 7 and Spring Boot 4 alignment
- Java 17 baseline
- dedicated servlet and reactive modules
- Spring Security integration modules for both stacks
- Spring Session integration for servlet deployments
- realm-aware routing and realm validation during session establishment
- WAMP authentication negotiation with built-in provider implementations
- support for JSON, MessagePack, CBOR, and Smile serializers
- servlet long-poll transport alongside WebSocket transport
- broader advanced-profile coverage for dealer and broker features

For the most accurate picture of the current line, use the [[Modules]], [[Features]], [[Security]], [[Authentication]], and [[Transports]] pages together with the source tree.

## Historical releases

### 2.0.4 - June 13, 2021

- Added fallback handling for binary messages when the payload byte buffer does not expose an array. See [Pull Request 10](https://github.com/ralscha/wamp2spring/pull/10).

### 2.0.3 - January 10, 2021

- Passed the options map from the `SUBSCRIBE` message to `SubscriptionDetail`. See [Issue 9](https://github.com/ralscha/wamp2spring/issues/9).

### 2.0.2 - September 3, 2018

- Adjusted procedure return handling so `List` values stay positional, `Map` values become keyword arguments, and other values are wrapped as a single positional result.

### 2.0.1 - August 27, 2018

- Added support for returning procedure errors with user data. See [Pull Request 3](https://github.com/ralscha/wamp2spring/pull/3).

### 2.0.0 - March 1, 2018

- Split the library into different modules.

### 1.0.0 - September 28, 2017

- Initial release.