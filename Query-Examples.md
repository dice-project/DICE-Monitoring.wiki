querying the platform is achieved by POST message, like this:


POST /v1/observer/query/{csv/json/plain} with the payload defined as follows:


{ "DMON": { "query": {     
      "size":"<SIZEinINT>",
      "ordering":"<asc|desc>",
      "queryString":"<query>",
      "tstart":"<startTime>",
      "tstop":"<stopTime>"
}}}


where:
size - is the limit on number of items to be returned; all - all items satisfying the query
ordering - sorting items in asc / desc order
(tstart, tstop) - start / stop time defining window of interest; these are expressed in UNIX time; from version 0.1.3 it is possible to omit the tstop parameter, and define the time window based on the current system time (e.g. “now-30s”); one can use s for second, m for minutes and h for hours.
queryString - filter


Example: Return all items in ascending order for past 24 hours satisfying a given query.


{ "DMON": { "query": {     "size":"all", 
"ordering":"asc", 
"queryString":"type:collectd AND host:"my-vm-1" AND collectd_type:cpu",
"tstart":"now-24h", } 
}}


The query string defines the metrics you need to extract from the platform. The query syntax is based on the Lucene query syntax. It allows boolean operators, wildcards, and field filtering. A query may consist of one or more words or a phrase. A phrase is a group of words surrounded by double quotation marks, such as "VM 1". 


Supported boolean operators are AND, OR and NOT. 
The platform allows to query for specific fields in format field_name:values


Example: To retrieve all CPU-related metrics from my-vm-1


type:collectd AND host:my-vm-1 AND collectd_type:cpu


where type, host and collectd_type are fields in documents indexed in DMon.


Range queries are supported. These allow a field to have values between the lower and upper bounds. The interval can include or exclude the bounds depending on the type of brackets that you use. 


Example: To retrieve slow transactions with a response time greater than or equal to 10ms:


responsetime: [10 TO *]




Final remark: The filter metrics must be in the form of a list. Also, filtering currently works only for CSV and plain output. Future versions will include the ability to export metrics in the form of RDF+XML in concordance with the OSLC Performance Monitoring 2.0 standard. It is important to note that we will export in this format only system metrics. No Big Data framework specific metrics.