# Combined requests
This webservice return combined requests count for one user or group or globally.

* URL : `/analytics/combinedRequests`
* Method : POST
* Parameter : JSON with following keys :
  * `user` : optional user to filter with
  * `group` : optional group to filter with
  * `startDate` : start date of statistics
  * `endDate` : end date of statistics

`user` and `group` parameters cannot be specified at the same time. This webservice can also be called with only required parameters : `startDate` and `endDate`
* Response format : JSON with following keys :
  * `granularity` : one of : `HOUR`, `DAY`, `WEEK`, `MONTH` indicate granularity used to aggregate results
  * `results` : array of JSON with following keys :
    * `count` : access count to service
    * `date` : date of access
