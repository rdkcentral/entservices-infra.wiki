# Downloading
Plugin can reuse other Thunder components such as Network Service Manager, Power State manager to internally handle download scenarios.

Plugin can support allowing the caller to set the number retries for an install default for retries will be set to 2 or 3(implementation detail). Retries are only applicable during download phase of the installation, and not during signature verification and installation phases. Retries need to be on specific HTTP error codes, for eg not retry for 404.

Should an app download fail, the Plugin will notify the subscriber (EntOS Store) along with the failure reason. App download can fail for many reasons

Download Failure after retries
Disk Persistent Failure


Plugin can maintain 2 queues or 1 dequeue (Implementation detail) and must prioritize scheduling the jobs in the below order

Priority Downloads - Check this queue for any apps which are about to be launched and needs immediate priority for downloads. Once all jobs in this queue is executed move on to the Regular download Queue.
Regular Downloads - Once a job from regular queue is completed move the check back to Uninstall queue.


# Thunder Plugin Classes and Interfaces
## IPackageDownloader Interface
This interface is used to generate JSON-RPC code. This API is used by the RDK to schedule downloads

### Notification Methods

| Method Name | Arguments | Notifies | Description |
|----------|----------|----------|----------|
| onAppDownloadStatus | None | array - object <br> - downloadId - string <br> - fileLocator - string <br> - failReason - enum <br> -- DownloadFailure <br> -- DiskPersistenceFailure | Emitted when the Download status of a queued requested has changed, including if it's terminated either gracefully or via a crash.|


### Interface Methods

| Method Name | In Parameters | Out Parameters | Description |
|----------|----------|----------|----------|
| download | url - string <br><br> options - object (optional) <br> - priority - bool <br> - retries - uint_32 <br> - rateLimit - long | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> downloadId - string | Adds the Download Request to either a priority queue or regular queue, result has to be immediately returned. <br><br> Caller would need to listen to onAppDownloadStatus  event for asynchronous updates. <br><br> Download Rate limiting will be in the measure of Bytes per second (existing AI feature) <br><br> Default Retry needs to be decided 2 or 3 (implementation detail). <br><br> Retries need to be on specific HTTP error codes, for eg not retry for 404.|
| getStorageDetails | None | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> quotaKb - string <br><br> usedKb - string |          |
| pause | downloadId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | |
| resume | downloadId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | |
| rateLimit | downloadId - string <br><br> limit - long | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | |
| cancel | downloadId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | |
| delete | fileLocator - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | |
| progress | downloadId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error| |         
