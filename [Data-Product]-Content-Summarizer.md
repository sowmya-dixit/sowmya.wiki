### Summary

* **Type** - `Content Summary` - Summary of each content
* **Computation Level** - `Level 2` (computed from session summary) 

### Inputs

* ME_SESSION_SUMMARY

### Output

Output is the aggregate record for the content summary in a given time period. Here output will be dispatched to two sources

1. Measured Event of Content Summary, pushed to kafka 
2. Update contentsummarizer database 

```javascript
// Schema for the Content Summary
{ 

    "eid" : ME_CONTENT_SUMMARY, 
    "ets" : 1461063281441, 
    "syncts" : 1459926017872, 
    "ver" : 1.0, 
    "mid" : 7B29B095027BE507FD84F0D5747F9628, 
    "context" : -{ 
        "pdata" : -{ 
            "id" : AnalyticsDataPipeline, 
            "model" : ContentSummary, 
            "ver" : 1.0 
        }, 
        "granularity" : DAY, 
        "date_range" : -{ 
            "from" : 1451883918160, 
            "to" : 1459926017872 
        } 
    }, 
    "dimensions" : -{ 
        "gdata" : -{ 
            "id" : org.ekstep.lit.moon_cap.story, 
            "ver" : 1.0.42 
        } 
    }, 
    "edata" : -{ 
        "eks" : -{ 
            "averageInteractionsPerMin" : 22.86, 
            "averageTimeSpent" : 216.72, 
            "timeSpent" : 121365.09999999998, 
            "totalInteractionEvents" : 46240, 
            "tsPerWeek" : 8668.935714285713, 
            "totalSessions" : 560, 
            "sessionsPerWeek" : 40 
        } 
    } 

}
```

and save the content summary to contentsummary table in content_db(key space)
```sql
CREATE KEYSPACE content_db WITH replication = { 
  'class': 'SimpleStrategy', 
  'replication_factor': '1' 
}; 

CREATE TABLE contentsummary ( 
	content_id text, 
	start_date bigint, 
	total_ts double, 
	total_num_sessions bigint, 
	average_ts_session double, 
	interactions_min_session list<double>, 
	average_interactions_min double, 
	num_sessions_week bigint, 
	ts_week double, 
	PRIMARY KEY (content_id) 
);
```

### Config Parameters

* **`Granularity`** - Per day,per week  etc. Defaults to `Day`
* **`producerId`** - Producer Id of the job. Defaults to `AnalyticsDataPipeline`
* **`modelId`** - Model ID. Defaults to `ContentSummary`
* **`modelVersion`** - Model version. Defaults to `1.0`

