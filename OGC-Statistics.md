# Combined requests
This webservice return combined requests count for one user or group or globally.

* URL : `/analytics/ws/combinedRequests`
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

# Layers Usage
This webservice return usage of each layer sorted by usage. This webservice can be filtered by user or group. It can also be limited to `n` most used layers.

* URL : `/analytics/ws/layersUsage`
* Method : POST
* Parameter : JSON with following keys :
  * `user` : optional user to filter with
  * `group` : optional group to filter with
  * `limit` : optional limit results count
  * `startDate` : start date of statistics
  * `endDate` : end date of statistics

`user` and `group` parameters cannot be specified at the same time. This webservice can also be called with only required parameters : `startDate` and `endDate`
* Response format : JSON with following key :
  * `results` : array of JSON with following keys :
    * `count` : access count to service
    * `layer` : name of layer

# Distinct users
This webservice return distinct users that used services. This can be filtered to one group.

* URL : `/analytics/ws/distinctUsers`
* Method : POST
* Parameter : JSON with following keys :
  * `group` : optional group to filter with
  * `startDate` : start date of statistics
  * `endDate` : end date of statistics

This webservice can also be called with only required parameters : `startDate` and `endDate`
* Response format : JSON with following keys :
  * `results` : array of JSON with users
