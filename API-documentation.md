## Speed Test integration instructions

Before continuing check [Installation documentation](https://github.com/speedchecker/speedchecker-sdk-ios#installation)

### Initialization framework (in AppDelegate class)

| import SpeedcheckerReportSDK
classAppDelegate: UIResponder, UIApplicationDelegate {

funcapplication(\_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -\&gt; Bool {
SpeedcheckerReportSDK.shared.initialize()
 }
 } |
| --- |

### Initialization test

| importSpeedcheckerReportSDKimport SpeedcheckerSDK
classMySpeedTest: InternetSpeedTestDelegate {

...
 } |
| --- |

### Start test

| funcstart() {
SpeedcheckerReportSDK.shared.speedTest(delegate: self) { error in **if**** let** error = error {print(&quot;speedTest did fail: \(error.rawValue)&quot;)}}
 }
 |
| --- |

###

### Report connection issue - example of case: No signal

| funcreportNoSignal() {SpeedcheckerReportSDK.shared.reportConnectionIssue(type: .noSignal, phoneNumber: &quot;+12223334444&quot;) { (error) inif let error = error {print(&quot;sendReport did fail: \(error)&quot;)}}
 } |
| --- |

### Delegate finished test

| internetTest(finish error: SpeedTestError) {
// Your code to handle the test finished by error
 }
 internetTest(finish result: SpeedTestResult) {
// Your code to handle the test finished successfully with result
 } |
| --- |

### Delegate test progress

| funcinternetTest(selected server: SpeedTestServer, latency: Int) {
// Your code to handle latency result
 }
funcinternetTestDownload(progress: Double, \_ speed: SpeedTestSpeed?) {
// Your code to handle result during the download test
 }
funcinternetTestUpload(progress: Double, \_ speed: SpeedTestSpeed?) {
// Your code to handle result during the upload test
 }

# iOS Documentation
 |
| --- |

## SpeedcheckerReportSDK

This class provides connection issue reporting function and speed test measurement between the device and a speed test server.

### Functions

- reportConnectionIssue(type: SpeedcheckerReportSDK.SRIssueType, phoneNumber: String, completion: (Error?) -\&gt; Void)
- speedTest(delegate: InternetSpeedTestDelegate, completion: ( SpeedTestError?) -\&gt; Void)

###

### SpeedcheckerReportSDK.SRIssueType

This enum provides issue types, typically used by the _reportConnectionIssue(...)_ function.

#### Cases

- callDrop
- poorCallQuality
- noSignal
- unableToMakeCall
- noMobileInternet
- slowInternetSpeed

###

###

### InternetSpeedTestDelegate

This protocol provides results from the _InternetSpeedTest_ class to your code.

### Events

##### Speed test finished

- internetTest(finish error: SpeedTestError)
- internetTest(finish result: SpeedTestResult)

##### Speed test server connection established

- internetTest(received servers: [SpeedTestServer])
- internetTest(selected server: SpeedTestServer, latency: Int)

##### Speed test download

- internetTestDownloadStart()
- internetTestDownloadFinish()
- internetTestDownload(progress: Double, \_ speed: SpeedTestSpeed?)

##### Speed test upload

- internetTestUploadStart()
- internetTestUploadFinish()
- internetTestUpload(progress: Double, \_ speed: SpeedTestSpeed?)

### SpeedTestError

This enum provides types of errors occur during a speed test.

#### Cases

- invalidSettings
- invalidServers
- case inProgress
- case failed
- case notSaved
- case cancelled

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
