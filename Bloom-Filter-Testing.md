# Overview

One challenge we've faced with putting our Zeek/Bro logs into ClickHouse is the desire to search on Source IP (orig_h) or Destination IP (resp_h) as quickly as possible in the conn.log. Our initial approach of setting ORDER BY (day, orig_h, resp_h) in the schema would result in fast searching of Source IP but very slow searching of Destination IP - because effectively, Source IP would be sorted but Destination IP would be unsorted. 

The current workaround we use is what I'll refer to as the "Row Duplication" method - for each connection in conn.log, we ingest it first with a column named "ip" that is populated with the Source IP (orig_h), and then ingest the same row again but with the "ip" column populated with the Destination IP (resp_h). The schema is created with ORDER BY (day, ip) so that the "ip" column is pre-sorted. This results in very fast searches on IP addresses, but at the cost of disk space (and thus retention capability).

Seeking a better alternative, we explore using various "data skipping indices" such as Bloom Filters and compare how they affect search time and disk usage.

## Adjusting index granularity with bloom_filter type (Test 1 vs. 2 vs. 3 vs. 4)

Perform 4x queries while adjusting the index granularity, the bloom_filter's "probability of receiving a false positive response" is kept at default value of 0.025 (on scale of 0-1).

orig_h OR resp_h = 192.0.2.8 		dense results

orig_h = 192.0.2.8			sparse results

orig_h OR resp_h = 192.0.2.69	sparse results

resp_h = 192.0.2.69			sparse results