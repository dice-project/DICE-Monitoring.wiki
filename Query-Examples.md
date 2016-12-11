Querying the DICE Monitoring Platform is achieved by the following REST API call:

`POST` `/v1/observer/query/{csv/json/plain}`

with the payload defined as follows:

```json
{
  "DMON":{
    "query":{
      "size":"<SIZEinINT>",
      "ordering":"<asc|desc>",
      "queryString":"<query>",
      "tstart":"now-30s",
      "tstop":"<stopTime>"
    }
  }
}
```

where:
* size - is the limit on number of items to be returned; all - all items satisfying the query
* ordering - sorting items in asc / desc order
* (tstart, tstop) - start / stop time defining window of interest; these are expressed in UNIX time; from version 0.1.3 it is possible to omit the tstop parameter, and define the time window based on the current system time (e.g. “now-30s”); one can use s for second, m for minutes and h for hours.
* queryString - filter

**Example 1**: Return all items in ascending order for past 24 hours satisfying a given query.

```json
{
  "DMON":{
    "query":{
      "size":"all",
      "ordering":"asc",
      "queryString":"type:collectd AND host:"my-vm-1" AND collectd_type:cpu",
      "tstart":"now-24h"
    }
  }
}
```

The query string defines the metrics you need to extract from the platform. The query syntax is based on the [Lucene query syntax](http://lucene.apache.org/core/3_5_0/queryparsersyntax.html). It allows boolean operators, wildcards, and field filtering. A query may consist of one or more words or a phrase. A phrase is a group of words surrounded by double quotation marks, such as "VM 1". Supported boolean operators are AND, OR and NOT. The platform allows to query for specific fields in format field_name:values

**Example 2**: Return all CPU-related metrics from my-vm-1

'"queryString":"type:collectd AND host:"my-vm-1" AND collectd_type:cpu"'

where type, host and collectd_type are fields in documents indexed in DMon.

Range queries are also supported. These allow a field to have values between the lower and upper bounds. The interval can include or exclude the bounds depending on the type of brackets that you use. 

**Example 3**: Return slow transactions with a response time greater than or equal to 10ms:

'"queryString":"responsetime: [10 TO *]"

