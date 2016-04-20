### Summary

* **Type** - `Content Summary` - Summary of each content
* **Computation Level** - `Level 2` (computed from session summary) 

### Inputs

* ME_SESSION_SUMMARY

### Output

Output is the aggregate record for the content summary in a given time period. Here output will be dispatched to two sources

1. Measured Event of Content Summary, pushed to kafka 
2. Update contentsummary database 

```javascript
// Schema for the Content Summary
{

    "eid" : ME_CONTENT_SUMMARY,
    "ets" : 1461148037364,
    "syncts" : 1460453154012,
    "ver" : 1.0,
    "mid" : B42674904184D60BB31D3A707B84D035,
    "context" : -{
        "pdata" : -{
            "id" : AnalyticsDataPipeline,
            "model" : ContentSummary,
            "ver" : 1.0
        },
        "granularity" : DAY,
        "date_range" : -{
            "from" : 1451883918030,
            "to" : 1460453154012
        }
    },
    "dimensions" : -{
        "gdata" : -{
            "id" : org.ekstep.story.en.elephant,
            "ver" : 1.0.42
        }
    },
    "edata" : -{
        "eks" : -{
            "averageInteractionsPerMin" : 15.87,
            "averageTimeSpent" : 91.89,
            "timeSpent" : 16908.36,
            "mimeType" : application/vnd.ekstep.ecml-archive,
            "contentType" : Story,
            "totalInteractionEvents" : 4471,
            "tsPerWeek" : 1127.224,
            "totalSessions" : 184,
            "sessionsPerWeek" : 12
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
	start_date timestamp, 
	total_ts double,
	total_num_sessions bigint, 
	average_ts_session double, 
	total_interactions bigint,
	average_interactions_min double,
	num_sessions_week double,
	ts_week double,
	content_type text,
	mime_type text,
	PRIMARY KEY (content_id)
);
```

### Config Parameters

* **`Granularity`** - Per day,per week  etc. Defaults to `Day`
* **`producerId`** - Producer Id of the job. Defaults to `AnalyticsDataPipeline`
* **`modelId`** - Model ID. Defaults to `ContentSummary`
* **`modelVersion`** - Model version. Defaults to `1.0`

