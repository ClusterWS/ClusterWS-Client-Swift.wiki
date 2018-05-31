## Installation

ClusterWS-Client-Swift is compatible with
[CocoaPods](http://cocoapods.org/). With CocoaPods, just add this to
your Podfile:

```ruby
pod 'ClusterWS-Client-Swift', '~> 3.0.2'
```
## Configuration
To connect to the server use `ClusterWS` instance: 
```swift
let webSocket = ClusterWS(url: "ws://localhost:80")
webSocket.delegate = self
webSocket.connect()
```
## Optional configurations
```swift
/**
    autoReconnect: Bool - allow to auto-reconnect to the server on lost connection (default false),
    reconnectionIntervalMin: Double - how often it will try to reconnect in seconds (default 1.0),
    reconnectionIntervalMax: Double - how often it will try to reconnect in seconds (default 5.0),
    reconnectionAttempts: Int - how many attempts, 0 means without limit (default 0)
*/
webSocket.setReconnection(autoReconnect: true, reconnectionIntervalMin: 1.0, reconnectionIntervalMax: 5.0, reconnectionAttempts: 0)
```