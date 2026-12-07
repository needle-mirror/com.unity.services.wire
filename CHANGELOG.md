# Changelog
All notable changes to this package will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [1.7.1] - 2026-12-07

### Fixed

- Fixed obsolete API warnings when compiling the package against .NET 10.

## [1.7.0] - 2026-11-23

### Changed

- Wire no longer reconnects automatically when the server closes the connection with a code meaning it will keep refusing the client (bad request, connection or channel limit, forced disconnect, unsupported protocol). Calls waiting on the connection fail with a `ConnectionFailedException`, and subscribed channels move to the error state, instead.
- `CentrifugeCloseCode` values now match the close codes the server sends on protocol v2 (for example `InvalidToken` is 3500 and `ForceNoReconnect` is 3503), and `NoPong`, `InappropriateProtocol` and `TokenVerificationFailed` are added.
- When the server rejects the access token, Wire now reconnects as soon as Authentication issues a new token instead of retrying the rejected one.
- When the server ends a channel subscription with a code that asks the client to subscribe again (for example because its token expired), Wire subscribes again instead of dropping the channel.

### Fixed

- Fixed real-time updates (Lobby events, Cloud Code and Friends messages) stopping for a few seconds about every hour. Wire now refreshes the connection and channel tokens before they expire instead of being disconnected and reconnecting.
- Fixed Wire reporting every server close code as `WebsocketUndefined`. This also meant the 10-second wait before reconnecting after the server failed to verify a token never applied.
- Fixed Wire never reconnecting after the player signed out and back in while the connection was closed and waiting to reconnect.

## [1.6.2] - 2026-10-21

### Fixed

- Fix an issue with the TLS handshake when creating the WebSocket connection.

## [1.6.1] - 2026-10-16

### Fixed

- Fixed connections always failing with a `PlatformNotSupportedException` on the CoreCLR scripting backend.

## [1.6.0] - 2026-09-15

### Added

- `IWireFactory`, a service component that opens an `IWire` connection to a chosen address.

### Changed

- Registered `IWire` now always connects to the cloud environment and does not support debugger.

### Fixed

- Fixed connections failing with "An error has occurred during a TLS handshake." on the Mono scripting backend when Managed Stripping Level is Medium or High.
- Fixed a caller waiting on the Wire connection (through `SubscribeAsync`, for example) hanging forever when the connection kept failing for a retryable reason. The wait now gives up after 2 minutes and throws a `ConnectionFailedException`, while Wire carries on reconnecting in the background.
- Fixed non-ASCII text in real-time messages being corrupted on WebGL. Incoming text frames were encoded one byte per UTF-16 code unit instead of as UTF-8, so characters outside ASCII (Cyrillic names in a Friends relationship event, for example) arrived mangled.

## [1.5.1] - 2026-09-04

### Changed

- Ungated package for use in Cloud Code 3.0.0 GA release

## [1.5.0] - 2026-08-20

### Changed

- Bumped the minimum supported Unity Editor version from 2021.3 to 6000.0.

### Fixed

- Fixed `Client.SubscribeAsync` hanging indefinitely when wire receives a terminal close code or fails the websocket open handshake.
- Fixed native crashes on PS5 (IL2CPP) caused by unguarded null dereferences of `reply.connect` during subscription recovery and the connect handshake.
- Fixed a crash in server-ping handling when the connection is disconnected concurrently, by null-checking the websocket client before sending the pong.

## [1.4.4] - 2026-05-14

### Fixed

- Fixed wire failing to connect on WebGL when using multiple UnityServices instances.

## [1.4.3] - 2026-03-25

### Fixed

- Fixed wire channel subscriptions recovery when applications are returning from deep sleep.
- Ensure package can work with multithreaded WebGL builds.

## [1.4.2] - 2026-02-17

### Changed

- Added `ResetStaticsOnLoad` with annotation `RuntimeInitializeOnLoadMethod` to `HttpUtility` so static variables are reset upon entering playmode
- Added `ResetStaticsOnLoad` with annotation `RuntimeInitializeOnLoadMethod` to `CommandID` so static variables are reset upon entering playmode

## [1.4.0] - 2025-06-09

### Fixed

- Fixed WebSocketInvalidStateException raised when disconnecting, closing an already opened socket.
- Fixed Wire occasionally attempting to parse IP addresses as IPV6 on platforms that do not support IPV6.
- Fixed error getting thrown when application returns from sleep due to unhandled server ping request. (Not applicable to WebGL.)

## [1.3.0] - 2025-02-12

### Fixed

- Updated dyncall syntax
- Websocket jslib will no longer crash player loop on successive connections/disconnections
- Updated reconnection logic to check if internet is reachable, avoiding unnecessary connection attempts

## [1.2.8] - 2025-01-15

### Fixed

- Updated package docs to reflect the removal of `WIRE_EXCLUDE_WEBSOCKETSHARP` in v1.2.2

### Changed

- Updated the minimum supported Editor version to 2021.3.

## [1.2.7] - 2024-08-27

### Fixed

- Token retrieval failures can no longer break Wire reconnection attempts.
- Websocket channel will report error when failing to retrieve token.

## [1.2.6] - 2024-07-11

### Fixed

- Websocket will no longer stop attempting to reconnect after a certain amount of tries.

## [1.2.5] - 2024-04-24

### Added
- Added Apple Privacy Manifest
- Updated com.unity.services.core to 1.12.5
- Updated com.unity.services.authentication to 2.7.4

## [1.2.3] - 2024-03-20

### Changed

- Updated unity core to 1.12.4

### Added

- Added support for multiplayer integration

## [1.2.2] - 2023-09-21
### Fixed
* The unity-websocket-sharp is no longer disabled by the define `WIRE_EXCLUDE_WEBSOCKETSHARP`
* Fixed a bug that would make UnsubscribeAsync throw an exception when called on a disabled Wire connection.

## [1.2.0] - 2023-06-02
### Fixed
* Fixed a bug in the ping protocol
* Fixed an issue preventing the package to work with Nintendo Switch
* Fixed vulnerabilities in the Websocket library
### Changed
* Excluded WebGL and Switch platforms from the websocket-sharp target

## [1.1.8] - 2023-05-31
### Fixed
* fixed a websocket bug referencing nonexistent Runtime object
* removed useless meta files from the package
### Changed
* internet reachability is no longer a hard requirement for package initialization

## [1.1.6] - 2023-04-17
### Fixed
* improved logging
* removed error log when unsubscribe arrives on an unsubscribed channel

## [1.1.5] - 2023-03-28
### Fixed
* Prevent the state changed event to fire twice on IChannel objects
* Fixed issue in the jslib adapter for WebGL build (experimental)

## [1.1.4] - 2023-03-20
### Changed
* Fix: unit tests are now synchronous
* Fix: threading simplification
* Fixed an issue that occured when a Subscription was subscribed and unsubscribed to repeatedly.

## [1.1.3] - 2023-03-08
### Changed
* Fix: Race condition at package initialization time

## [1.1.2] - 2023-02-15
### Changed
* Fix: Wire now tracks when a Authentication changes the current user Id and resets the connection accordingly.

## [1.1.1] - 2022-10-05
### Changed
* Fixed a situation where the network thread would access an object being owned by the main thread.
* Add a 10s retry time upon custom Wire close code

## [1.1.0] - 2022-08-04
### Changed
* Dependency version bump for core and auth package

## [1.0.1] - 2022-05-25
### Changed
  * The IChannel methods will now throw an ObjectDisposedException if the object was disposed.
  * Fix some cases of unexpected disconnection that didn't trigger a reconnect.

## [1.0.0-preview.14] - 2022-03-09
### Changed
  * IChannel will unsubscribe on Dispose but not if triggered by the finalizer.

## [1.0.0-preview.5] - 2022-02-26
  * Updated changelog.

## [1.0.0-preview.4] - 2022-02-25
  * Wire service URLs updated to reflect the new DNS domain.

## [1.0.0-preview] - 2022-02-21
### This is the first supported release of the *Wire* SDK.
  * fix package being stripped away from iOS build.
  * fix bug where Unity Editor would hang on domain reload.

## [0.0.1-preview] - 2021-09-29
### This is the first release of the *Wire* SDK.
- Working prototype of the Wire SDK package.
