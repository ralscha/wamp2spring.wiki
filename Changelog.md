# Changelog

## 4.0.2-SNAPSHOT - current source

Source revision: `58fe0dd` (October 26, 2026), reviewed for this wiki on October 30, 2026. 

- Dependency upgrades; see [[Maven]] for the versions pinned in the current POM.
- Isolate test-client state across reconnects so an old connection cannot complete a later connection's handshake or cleanup.

## 4.0.1 - September 6, 2026

- Fix long-poll message loss around receive timeouts and concurrent delivery.
- Centralize transport cleanup, add scheduled idle expiry, and release routing state on close or overflow.
- Accept a `protocols` list in the long-poll opening handshake and reject malformed payloads.
- Recover ordered inbound session work on the calling thread when the executor rejects a task.
- Dependency upgrades and regression coverage for transport/session lifecycle behavior.


### 4.0.0 - April 29, 2026

- Spring Framework 7 and Spring Boot 4 alignment, Java 17 baseline
- WAMP authentication negotiation with built-in provider implementations
- servlet long-poll transport alongside WebSocket transport
- broader advanced-profile coverage for dealer and broker features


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
