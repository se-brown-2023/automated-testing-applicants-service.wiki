<h1 id="exam-conduct-service-api">Exam conduct service API v1.0.0</h1>

# Authentication

- HTTP Authentication, scheme: bearer 

<h1 id="exam-conduct-service-api-examsession">ExamSession</h1>

## Get exam session

> Code samples

```shell
# You can also use wget
curl -X GET /api/exam-session/{examSessionId} \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

`GET /api/exam-session/{examSessionId}`

*Get an exam session*

<h3 id="get__api_exam-session_{examsessionid}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|examSessionId|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "status": "string",
  "exam": {
    "id": 0,
    "examinerId": 0,
    "name": "string",
    "description": "string",
    "programmingLanguage": "string",
    "maxDuration": "string",
    "ttl": "string",
    "creationDate": "2019-08-24T14:15:22Z",
    "tasks": [
      {
        "id": 0,
        "name": "string",
        "description": "string",
        "authorSourceCode": "string"
      }
    ]
  },
  "examine": {
    "id": 0,
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "phoneNumber": "string"
  },
  "startTimestamp": "2019-08-24T14:15:22Z",
  "finishTimestamp": "2019-08-24T14:15:22Z"
}
```

> 404 Response

```json
{
  "status": "Not found",
  "message": "Exam session was not found"
}
```

<h3 id="get__api_exam-session_{examsessionid}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Exam session|[ExamSessionComponent](#schemaexamsessioncomponent)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Exam session not found|[ApiErrorDto](#schemaapierrordto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## Start exam session

> Code samples

```shell
# You can also use wget
curl -X GET /api/exam-session/{examSessionId}/start \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

`GET /api/exam-session/{examSessionId}/start`

*Start an exam session*

<h3 id="get__api_exam-session_{examsessionid}_start-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|examSessionId|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "status": "string",
  "exam": {
    "id": 0,
    "examinerId": 0,
    "name": "string",
    "description": "string",
    "programmingLanguage": "string",
    "maxDuration": "string",
    "ttl": "string",
    "creationDate": "2019-08-24T14:15:22Z",
    "tasks": [
      {
        "id": 0,
        "name": "string",
        "description": "string",
        "authorSourceCode": "string"
      }
    ]
  },
  "examine": {
    "id": 0,
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "phoneNumber": "string"
  },
  "startTimestamp": "2019-08-24T14:15:22Z",
  "finishTimestamp": "2019-08-24T14:15:22Z"
}
```

> 400 Response

```json
{
  "status": "Bad Request",
  "message": "Exam can not be started"
}
```

<h3 id="get__api_exam-session_{examsessionid}_start-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Exam session has been started|[ExamSessionComponent](#schemaexamsessioncomponent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|ExamSessionException|[ApiErrorDto](#schemaapierrordto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## Finish exam session

> Code samples

```shell
# You can also use wget
curl -X GET /api/exam-session/{examSessionId}/finish \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

`GET /api/exam-session/{examSessionId}/finish`

*Finish an exam session*

<h3 id="get__api_exam-session_{examsessionid}_finish-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|examSessionId|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "status": "string"
}
```

> 400 Response

```json
{
  "status": "Bad Request",
  "message": "Exam session can not be finished"
}
```

<h3 id="get__api_exam-session_{examsessionid}_finish-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Exam session has been finished|[FinishExamSessionResponse](#schemafinishexamsessionresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|ExamSessionException|[ApiErrorDto](#schemaapierrordto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## Send solution

> Code samples

```shell
# You can also use wget
curl -X PUT /api/exam-session/{examSessionId}/sendSolution \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

`PUT /api/exam-session/{examSessionId}/sendSolution`

*Send task solution*

> Body parameter

```json
{
  "submission": {
    "taskId": 0,
    "userSourceCode": "string",
    "examSessionId": "30786900-f4f8-40b9-9f2c-a70754e96e38",
    "submitTime": "2019-08-24T14:15:22Z"
  }
}
```

<h3 id="put__api_exam-session_{examsessionid}_sendsolution-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|examSessionId|path|string(uuid)|true|none|
|body|body|[SendTaskSolutionRequest](#schemasendtasksolutionrequest)|true|none|

> Example responses

> 200 Response

```json
"string"
```

> 400 Response

```json
{
  "status": "Bad Request",
  "message": "Solution can not be send"
}
```

<h3 id="put__api_exam-session_{examsessionid}_sendsolution-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Solution has been sent successfully|[SendTaskSolutionResponse](#schemasendtasksolutionresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|ExamSessionException|[ApiErrorDto](#schemaapierrordto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## Get exam session time

> Code samples

```shell
# You can also use wget
curl -X GET /api/exam-session/{examSessionId}/time \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer {access-token}'

```

`GET /api/exam-session/{examSessionId}/time`

*Get exam time*

<h3 id="get__api_exam-session_{examsessionid}_time-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|examSessionId|path|string(uuid)|true|none|

> Example responses

> 200 Response

```json
0
```

> 400 Response

```json
{
  "status": "Bad Request",
  "message": "Exam can not be started. No any time available."
}
```

<h3 id="get__api_exam-session_{examsessionid}_time-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Exam session time successfully get|[GetExamSessionTimeResponse](#schemagetexamsessiontimeresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|ExamSessionException|[ApiErrorDto](#schemaapierrordto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

# Schemas

<h2 id="tocS_SendTaskSolutionResponse">SendTaskSolutionResponse</h2>
<!-- backwards compatibility -->
<a id="schemasendtasksolutionresponse"></a>
<a id="schema_SendTaskSolutionResponse"></a>
<a id="tocSsendtasksolutionresponse"></a>
<a id="tocssendtasksolutionresponse"></a>

```json
"string"

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|none|

<h2 id="tocS_ExamSessionComponent">ExamSessionComponent</h2>
<!-- backwards compatibility -->
<a id="schemaexamsessioncomponent"></a>
<a id="schema_ExamSessionComponent"></a>
<a id="tocSexamsessioncomponent"></a>
<a id="tocsexamsessioncomponent"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "status": "string",
  "exam": {
    "id": 0,
    "examinerId": 0,
    "name": "string",
    "description": "string",
    "programmingLanguage": "string",
    "maxDuration": "string",
    "ttl": "string",
    "creationDate": "2019-08-24T14:15:22Z",
    "tasks": [
      {
        "id": 0,
        "name": "string",
        "description": "string",
        "authorSourceCode": "string"
      }
    ]
  },
  "examine": {
    "id": 0,
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "phoneNumber": "string"
  },
  "startTimestamp": "2019-08-24T14:15:22Z",
  "finishTimestamp": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|none|none|
|status|string|true|none|none|
|exam|[Exam](#schemaexam)|true|none|none|
|examine|[Examine](#schemaexamine)|true|none|none|
|startTimestamp|string(date-time)|true|none|none|
|finishTimestamp|string(date-time)|true|none|none|

<h2 id="tocS_FinishExamSessionResponse">FinishExamSessionResponse</h2>
<!-- backwards compatibility -->
<a id="schemafinishexamsessionresponse"></a>
<a id="schema_FinishExamSessionResponse"></a>
<a id="tocSfinishexamsessionresponse"></a>
<a id="tocsfinishexamsessionresponse"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "status": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|true|none|none|
|status|string|true|none|none|

<h2 id="tocS_GetExamSessionTimeResponse">GetExamSessionTimeResponse</h2>
<!-- backwards compatibility -->
<a id="schemagetexamsessiontimeresponse"></a>
<a id="schema_GetExamSessionTimeResponse"></a>
<a id="tocSgetexamsessiontimeresponse"></a>
<a id="tocsgetexamsessiontimeresponse"></a>

```json
0

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|integer(int64)|false|none|none|

<h2 id="tocS_SendTaskSolutionRequest">SendTaskSolutionRequest</h2>
<!-- backwards compatibility -->
<a id="schemasendtasksolutionrequest"></a>
<a id="schema_SendTaskSolutionRequest"></a>
<a id="tocSsendtasksolutionrequest"></a>
<a id="tocssendtasksolutionrequest"></a>

```json
{
  "submission": {
    "taskId": 0,
    "userSourceCode": "string",
    "examSessionId": "30786900-f4f8-40b9-9f2c-a70754e96e38",
    "submitTime": "2019-08-24T14:15:22Z"
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|submission|[Submission](#schemasubmission)|true|none|none|

<h2 id="tocS_Exam">Exam</h2>
<!-- backwards compatibility -->
<a id="schemaexam"></a>
<a id="schema_Exam"></a>
<a id="tocSexam"></a>
<a id="tocsexam"></a>

```json
{
  "id": 0,
  "examinerId": 0,
  "name": "string",
  "description": "string",
  "programmingLanguage": "string",
  "maxDuration": "string",
  "ttl": "string",
  "creationDate": "2019-08-24T14:15:22Z",
  "tasks": [
    {
      "id": 0,
      "name": "string",
      "description": "string",
      "authorSourceCode": "string"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|examinerId|integer(int64)|false|none|none|
|name|string|false|none|none|
|description|string|false|none|none|
|programmingLanguage|string|false|none|none|
|maxDuration|string|false|none|none|
|ttl|string|false|none|none|
|creationDate|string(date-time)|false|none|none|
|tasks|[Tasks](#schematasks)|false|none|none|

<h2 id="tocS_Examine">Examine</h2>
<!-- backwards compatibility -->
<a id="schemaexamine"></a>
<a id="schema_Examine"></a>
<a id="tocSexamine"></a>
<a id="tocsexamine"></a>

```json
{
  "id": 0,
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "phoneNumber": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|firstName|string|false|none|none|
|lastName|string|false|none|none|
|email|string|false|none|none|
|phoneNumber|string|false|none|none|

<h2 id="tocS_Tasks">Tasks</h2>
<!-- backwards compatibility -->
<a id="schematasks"></a>
<a id="schema_Tasks"></a>
<a id="tocStasks"></a>
<a id="tocstasks"></a>

```json
[
  {
    "id": 0,
    "name": "string",
    "description": "string",
    "authorSourceCode": "string"
  }
]

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[Task](#schematask)]|false|none|none|

<h2 id="tocS_Task">Task</h2>
<!-- backwards compatibility -->
<a id="schematask"></a>
<a id="schema_Task"></a>
<a id="tocStask"></a>
<a id="tocstask"></a>

```json
{
  "id": 0,
  "name": "string",
  "description": "string",
  "authorSourceCode": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|name|string|false|none|none|
|description|string|false|none|none|
|authorSourceCode|string|false|none|none|

<h2 id="tocS_Submission">Submission</h2>
<!-- backwards compatibility -->
<a id="schemasubmission"></a>
<a id="schema_Submission"></a>
<a id="tocSsubmission"></a>
<a id="tocssubmission"></a>

```json
{
  "taskId": 0,
  "userSourceCode": "string",
  "examSessionId": "30786900-f4f8-40b9-9f2c-a70754e96e38",
  "submitTime": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|taskId|integer(int64)|false|none|none|
|userSourceCode|string|false|none|none|
|examSessionId|string(uuid)|false|none|none|
|submitTime|string(date-time)|false|none|none|

<h2 id="tocS_ApiErrorDto">ApiErrorDto</h2>
<!-- backwards compatibility -->
<a id="schemaapierrordto"></a>
<a id="schema_ApiErrorDto"></a>
<a id="tocSapierrordto"></a>
<a id="tocsapierrordto"></a>

```json
{
  "status": "string",
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|true|none|none|
|message|string|true|none|none|

