## Speed Test integration instructions

Before continuing check [Installation documentation](https://github.com/speedchecker/speedchecker-sdk-ios#installation)

### Register your app framework (only for Paid version)

The Speedchecker system needs to register your application identifier (with exception for free version), please communicate with our Speedchecker support team. You will need to know the Bundle Identifier of your application.


### Initialization test

```swift
import SpeedcheckerSDK

class MySpeedTest: InternetSpeedTestDelegate {
    private var internetTest: InternetSpeedTest?
    private var locationManager = CLLocationManager() // for free version
    
    func init() {
        // paid version
        internetTest = InternetSpeedTest(clientID: 49, userID: 0, delegate: self)

        // free version
        internetTest = InternetSpeedTest(delegate: self)
        if CLLocationManager.locationServicesEnabled() {
                locationManager.delegate = self
                locationManager.desiredAccuracy = kCLLocationAccuracyHundredMeters
                locationManager.requestWhenInUseAuthorization()
                locationManager.requestAlwaysAuthorization()
                locationManager.startUpdatingLocation()
        }
    }
}

```


### Start test

```swift
    func start() {
        // paid version
        internetTest?.start() { error in
            if (error != .none) { return print("speedTest did fail: \(error.rawValue)") }
        }
        // free version
        internetTest?.startTest() { error in
            if (error != .none) { return print("speedTest did fail: \(error.rawValue)") }
        }
    }
```

### Stop test

```swift
    func stop() {
        internetTest?.forceFinish({ (error) in
            //
        })
    }
```

### Delegate methods

```swift
    func internetTestError(error: SpeedTestError) {
        // Your code to handle the test finished by error
    }
    
    func internetTestFinish(result: SpeedTestResult) {
        // Your code to handle the test finished
        print(result.downloadSpeed.mbps)
        print(result.uploadSpeed.mbps)
        print(result.latencyInMs)
    }
    
    func internetTestReceived(servers: [SpeedTestServer]) {
        //
    }
    
    func internetTestSelected(server: SpeedTestServer, latency: Int, jitter: Int) {
        // Your code to handle latency result
    }
    
    func internetTestDownloadStart() {
        //
    }
    
    func internetTestDownloadFinish() {
        //
    }
    
    func internetTestDownload(progress: Double, speed: SpeedTestSpeed) {
        // Your code to handle result during the download test
    }
    
    func internetTestUploadStart() {
        //
    }
    
    func internetTestUploadFinish() {
        //
    }
    
    func internetTestUpload(progress: Double, speed: SpeedTestSpeed) {
        // Your code to handle result during the upload test
    }

```

# iOS Documentation


## InternetSpeedTest

This class provides speed test measurement between the device and a speed test server.

### Functions, paid version

- init(clientID: Int, userID: Int = 0, delegate: InternetSpeedTestDelegate?)
- start(_ completion: (_: SpeedTestError?) -> Void)

### Functions, free version

- init(delegate: InternetSpeedTestDelegate?)
- startTest(_ completion: (_: SpeedTestError?) -> Void)

## InternetSpeedTestDelegate

This protocol provides results from the InternetSpeedTest class to your code.

### Events

#### Speed test finished
- internetTestError(error: SpeedTestError)
- internetTestFinish(result: SpeedTestResult)
#### Speed test server connection established
- internetTestReceived(servers: [SpeedTestServer])
- internetTestSelected(server: SpeedTestServer, latency: Int, jitter: Int)
#### Speed test download
- internetTestDownloadStart()
- internetTestDownloadFinish()
- internetTestDownload(progress: Double, speed: SpeedTestSpeed)
#### Speed test upload
- internetTestUploadStart()
- internetTestUploadFinish()
- internetTestUpload(progress: Double, speed: SpeedTestSpeed)


### SpeedTestError

This enum provides types of errors that occur during a speed test.

##### Cases

- ok
- invalidSettings
- invalidServers
- inProgress
- failed
- notSaved
- cancelled
- locationUndefined

### SpeedTestResult

This object provides results once a speed test finished, typically used by the _InternetSpeedTest_ class.

#### Properties

- network: SpeedTestNetwork
- server: SpeedTestServer
- latencyType: SpeedTestLatencyType
- latencyInMs: Int
- downloadSpeed: SpeedTestSpeed
- uploadSpeed: SpeedTestSpeed
- ipAddress: String?
- ispName: String?
- date: Date?

### SpeedTestSpeed

This object provides details of some data speed test type.

#### Properties

- kbps: Double
- mbps: Double
- descriptionInKbps: String
- descriptionInMbps: String

### SpeedTestNetworkType

This enum provides network types, typically how a device was connected during the speed test.

#### Cases

- any
- wifi
- cellular
