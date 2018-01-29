ClusterWS Swift Client provides an easy interface to handling `client`, `server` and `web socket` errors. 

### Handling errors
To handle errors you have to listen delegate method `onError`:
```swift
func onConnect() {}
    
func onDisconnect(code: Int?, reason: String?) {}
    
func onError(error: Error) {
    if let error = error as? CWSErrors {
        /**
            Handling ClusterWS client / server errors
        */
        print(error.localizedDescription)
    } else {
        /**
            Handling web socket / connection errors
        */
        print(error.localizedDescription)
    }
}
```