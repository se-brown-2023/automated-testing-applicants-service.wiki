<h1 id="exam-manager-openapi-3-0">Exam manager - OpenAPI 3.0 v1.0.0</h1>

API for exam-manager-service.

License: <a href="http://www.apache.org/licenses/LICENSE-2.0.html">Apache 2.0</a>

<h1 id="exam-manager-openapi-3-0-exam">exam</h1>

Operations with exams.

## getAllExams

<a id="opIdgetAllExams"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/exam \
  -H 'Accept: application/json'

```

`GET /api/exam`

*Get all exams*

Endpoint for getting all exams with theirs tasks and tests.

> Example responses

> 200 Response

```json
[
  {
    "id": 10,
    "examiner_id": 10,
    "name": "string",
    "description": "string",
    "programming_language": "JAVA",
    "max_duration": "1000_000",
    "TTL": "1000_000",
    "creation_date": "2023-03-21 23:59:59",
    "tasks": [
      {
        "id": 10,
        "exam_id": 10,
        "name": "string",
        "description": "string",
        "author_source_code": "string",
        "tests": [
          {
            "id": 10,
            "name": "string",
            "task_id": 0,
            "input_data": "string",
            "output_data": "string"
          }
        ]
      }
    ]
  }
]
```

<h3 id="getallexams-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|Inline|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<h3 id="getallexams-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[ExamComponent](#schemaexamcomponent)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» examiner_id|integer(int64)|true|none|none|
|» name|string|true|none|none|
|» description|string|false|none|none|
|» programming_language|string|true|none|none|
|» max_duration|integer(int128)|false|none|none|
|» TTL|integer(int128)|false|none|none|
|» creation_date|string|false|none|none|
|» tasks|[[TaskComponent](#schemataskcomponent)]|false|none|none|
|»» id|integer(int64)|false|none|none|
|»» exam_id|integer(int64)|false|none|none|
|»» name|string|true|none|none|
|»» description|string|false|none|none|
|»» author_source_code|string|false|none|none|
|»» tests|[[TestComponent](#schematestcomponent)]|false|none|none|
|»»» id|integer(int64)|false|none|none|
|»»» name|string|false|none|none|
|»»» task_id|integer(int64)|false|none|none|
|»»» input_data|string|true|none|none|
|»»» output_data|string|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|programming_language|JAVA|
|programming_language|JAVA_SCRIPT|

Status Code **400**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[ApiError](#schemaapierror)]|false|none|none|
|» status|string|true|none|none|
|» message|string|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## createExam

<a id="opIdcreateExam"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8000/api/exam \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

`POST /api/exam`

*Creating a new exam*

Endpoint for creating a new exam. Requires a JSON payload with exam details in the request body.

> Body parameter

```json
{
  "id": 10,
  "examiner_id": 10,
  "name": "string",
  "description": "string",
  "programming_language": "JAVA",
  "max_duration": "1000_000",
  "TTL": "1000_000",
  "creation_date": "2023-03-21 23:59:59",
  "tasks": [
    {
      "id": 10,
      "exam_id": 10,
      "name": "string",
      "description": "string",
      "author_source_code": "string",
      "tests": [
        {
          "id": 10,
          "name": "string",
          "task_id": 0,
          "input_data": "string",
          "output_data": "string"
        }
      ]
    }
  ]
}
```

<h3 id="createexam-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ExamComponent](#schemaexamcomponent)|true|JSON payload containing Exam its tasks(optional) and their tests(optional).|

> Example responses

> 200 Response

```json
{
  "id": 10,
  "examiner_id": 10,
  "name": "string",
  "description": "string",
  "programming_language": "JAVA",
  "max_duration": "1000_000",
  "TTL": "1000_000",
  "creation_date": "2023-03-21 23:59:59",
  "tasks": [
    {
      "id": 10,
      "exam_id": 10,
      "name": "string",
      "description": "string",
      "author_source_code": "string",
      "tests": [
        {
          "id": 10,
          "name": "string",
          "task_id": 0,
          "input_data": "string",
          "output_data": "string"
        }
      ]
    }
  ]
}
```

<h3 id="createexam-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|[ExamComponent](#schemaexamcomponent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## getExam

<a id="opIdgetExam"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/exam/{exam_id} \
  -H 'Accept: application/json'

```

`GET /api/exam/{exam_id}`

*Get an exam by id*

Endpoint for getting exam with theirs tasks and tests by id.

<h3 id="getexam-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|exam_id|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
{
  "id": 10,
  "examiner_id": 10,
  "name": "string",
  "description": "string",
  "programming_language": "JAVA",
  "max_duration": "1000_000",
  "TTL": "1000_000",
  "creation_date": "2023-03-21 23:59:59",
  "tasks": [
    {
      "id": 10,
      "exam_id": 10,
      "name": "string",
      "description": "string",
      "author_source_code": "string",
      "tests": [
        {
          "id": 10,
          "name": "string",
          "task_id": 0,
          "input_data": "string",
          "output_data": "string"
        }
      ]
    }
  ]
}
```

<h3 id="getexam-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|[ExamComponent](#schemaexamcomponent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## deleteExam

<a id="opIddeleteExam"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE http://localhost:8000/api/exam/{exam_id}

```

`DELETE /api/exam/{exam_id}`

*Delete an exam*

Endpoint for exam deleting.

<h3 id="deleteexam-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|exam_id|path|integer(int64)|true|none|

<h3 id="deleteexam-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|Invalid id or the specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## addTasksToExam

<a id="opIdaddTasksToExam"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8000/api/exam/{exam_id}/add_tasks \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

`POST /api/exam/{exam_id}/add_tasks`

*Adding tasks to exam*

Endpoint for adding tasks to exam. Requires a JSON payload with tasks ids in the request body.

> Body parameter

```json
[
  0
]
```

<h3 id="addtaskstoexam-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|exam_id|path|integer(int64)|true|none|
|body|body|array[integer]|true|JSON payload containing tasks ids.|

> Example responses

> 200 Response

```json
{
  "id": 10,
  "examiner_id": 10,
  "name": "string",
  "description": "string",
  "programming_language": "JAVA",
  "max_duration": "1000_000",
  "TTL": "1000_000",
  "creation_date": "2023-03-21 23:59:59",
  "tasks": [
    {
      "id": 10,
      "exam_id": 10,
      "name": "string",
      "description": "string",
      "author_source_code": "string",
      "tests": [
        {
          "id": 10,
          "name": "string",
          "task_id": 0,
          "input_data": "string",
          "output_data": "string"
        }
      ]
    }
  ]
}
```

<h3 id="addtaskstoexam-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|[ExamComponent](#schemaexamcomponent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## getExamsForExaminer

<a id="opIdgetExamsForExaminer"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/exam/examinee/{examiner_id} \
  -H 'Accept: application/json'

```

`GET /api/exam/examinee/{examiner_id}`

*Get exams by examiner id*

Endpoint for getting exams with theirs tasks and tests by examiner id.

<h3 id="getexamsforexaminer-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|examiner_id|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
[
  {
    "id": 10,
    "examiner_id": 10,
    "name": "string",
    "description": "string",
    "programming_language": "JAVA",
    "max_duration": "1000_000",
    "TTL": "1000_000",
    "creation_date": "2023-03-21 23:59:59",
    "tasks": [
      {
        "id": 10,
        "exam_id": 10,
        "name": "string",
        "description": "string",
        "author_source_code": "string",
        "tests": [
          {
            "id": 10,
            "name": "string",
            "task_id": 0,
            "input_data": "string",
            "output_data": "string"
          }
        ]
      }
    ]
  }
]
```

<h3 id="getexamsforexaminer-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<h3 id="getexamsforexaminer-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[ExamComponent](#schemaexamcomponent)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» examiner_id|integer(int64)|true|none|none|
|» name|string|true|none|none|
|» description|string|false|none|none|
|» programming_language|string|true|none|none|
|» max_duration|integer(int128)|false|none|none|
|» TTL|integer(int128)|false|none|none|
|» creation_date|string|false|none|none|
|» tasks|[[TaskComponent](#schemataskcomponent)]|false|none|none|
|»» id|integer(int64)|false|none|none|
|»» exam_id|integer(int64)|false|none|none|
|»» name|string|true|none|none|
|»» description|string|false|none|none|
|»» author_source_code|string|false|none|none|
|»» tests|[[TestComponent](#schematestcomponent)]|false|none|none|
|»»» id|integer(int64)|false|none|none|
|»»» name|string|false|none|none|
|»»» task_id|integer(int64)|false|none|none|
|»»» input_data|string|true|none|none|
|»»» output_data|string|true|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|programming_language|JAVA|
|programming_language|JAVA_SCRIPT|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

<h1 id="exam-manager-openapi-3-0-task">task</h1>

Operations with tasks.

## getAllTasks

<a id="opIdgetAllTasks"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/task \
  -H 'Accept: application/json'

```

`GET /api/task`

*Get all tasks*

Endpoint for getting all tasks with theirs tests.

> Example responses

> 200 Response

```json
[
  {
    "id": 10,
    "exam_id": 10,
    "name": "string",
    "description": "string",
    "author_source_code": "string",
    "tests": [
      {
        "id": 10,
        "name": "string",
        "task_id": 0,
        "input_data": "string",
        "output_data": "string"
      }
    ]
  }
]
```

<h3 id="getalltasks-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<h3 id="getalltasks-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[TaskComponent](#schemataskcomponent)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» exam_id|integer(int64)|false|none|none|
|» name|string|true|none|none|
|» description|string|false|none|none|
|» author_source_code|string|false|none|none|
|» tests|[[TestComponent](#schematestcomponent)]|false|none|none|
|»» id|integer(int64)|false|none|none|
|»» name|string|false|none|none|
|»» task_id|integer(int64)|false|none|none|
|»» input_data|string|true|none|none|
|»» output_data|string|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## createTask

<a id="opIdcreateTask"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8000/api/task \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

`POST /api/task`

*Creating a new task*

Endpoint for creating a new task. Requires a JSON payload with task details in the request body.

> Body parameter

```json
{
  "id": 10,
  "exam_id": 10,
  "name": "string",
  "description": "string",
  "author_source_code": "string",
  "tests": [
    {
      "id": 10,
      "name": "string",
      "task_id": 0,
      "input_data": "string",
      "output_data": "string"
    }
  ]
}
```

<h3 id="createtask-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[TaskComponent](#schemataskcomponent)|true|JSON payload containing Task with its tests(optional).|

> Example responses

> 200 Response

```json
{
  "id": 10,
  "exam_id": 10,
  "name": "string",
  "description": "string",
  "author_source_code": "string",
  "tests": [
    {
      "id": 10,
      "name": "string",
      "task_id": 0,
      "input_data": "string",
      "output_data": "string"
    }
  ]
}
```

<h3 id="createtask-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|[TaskComponent](#schemataskcomponent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## getTask

<a id="opIdgetTask"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/task/{task_id} \
  -H 'Accept: application/json'

```

`GET /api/task/{task_id}`

*Get a task by id*

Endpoint for getting task with its tests by id.

<h3 id="gettask-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|task_id|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
{
  "id": 10,
  "exam_id": 10,
  "name": "string",
  "description": "string",
  "author_source_code": "string",
  "tests": [
    {
      "id": 10,
      "name": "string",
      "task_id": 0,
      "input_data": "string",
      "output_data": "string"
    }
  ]
}
```

<h3 id="gettask-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|[TaskComponent](#schemataskcomponent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## deleteTask

<a id="opIddeleteTask"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE http://localhost:8000/api/task/{task_id}

```

`DELETE /api/task/{task_id}`

*Delete a task*

Endpoint for task deleting.

<h3 id="deletetask-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|task_id|path|integer(int64)|true|none|

<h3 id="deletetask-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|Invalid id or the specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## getTasksForExam

<a id="opIdgetTasksForExam"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/task/exam/{exam_id} \
  -H 'Accept: application/json'

```

`GET /api/task/exam/{exam_id}`

*Get tasks by exam id*

Endpoint for getting tasks with theirs tests by exam id.

<h3 id="gettasksforexam-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|exam_id|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
[
  {
    "id": 10,
    "exam_id": 10,
    "name": "string",
    "description": "string",
    "author_source_code": "string",
    "tests": [
      {
        "id": 10,
        "name": "string",
        "task_id": 0,
        "input_data": "string",
        "output_data": "string"
      }
    ]
  }
]
```

<h3 id="gettasksforexam-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<h3 id="gettasksforexam-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[TaskComponent](#schemataskcomponent)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» exam_id|integer(int64)|false|none|none|
|» name|string|true|none|none|
|» description|string|false|none|none|
|» author_source_code|string|false|none|none|
|» tests|[[TestComponent](#schematestcomponent)]|false|none|none|
|»» id|integer(int64)|false|none|none|
|»» name|string|false|none|none|
|»» task_id|integer(int64)|false|none|none|
|»» input_data|string|true|none|none|
|»» output_data|string|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

<h1 id="exam-manager-openapi-3-0-test">test</h1>

Operations with tests.

## getAllTests

<a id="opIdgetAllTests"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/test \
  -H 'Accept: application/json'

```

`GET /api/test`

*Get all tests*

Endpoint for getting all tests.

> Example responses

> 200 Response

```json
[
  {
    "id": 10,
    "name": "string",
    "task_id": 0,
    "input_data": "string",
    "output_data": "string"
  }
]
```

<h3 id="getalltests-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<h3 id="getalltests-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[TestComponent](#schematestcomponent)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» name|string|false|none|none|
|» task_id|integer(int64)|false|none|none|
|» input_data|string|true|none|none|
|» output_data|string|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## createTest

<a id="opIdcreateTest"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8000/api/test \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

`POST /api/test`

*Creating a new test*

Endpoint for creating a new test. Requires a JSON payload with test details in the request body.

> Body parameter

```json
{
  "id": 10,
  "name": "string",
  "task_id": 0,
  "input_data": "string",
  "output_data": "string"
}
```

<h3 id="createtest-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[TestComponent](#schematestcomponent)|true|JSON payload containing Test.|

> Example responses

> 200 Response

```json
{
  "id": 10,
  "name": "string",
  "task_id": 0,
  "input_data": "string",
  "output_data": "string"
}
```

<h3 id="createtest-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|[TestComponent](#schematestcomponent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## getTest

<a id="opIdgetTest"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/test/{test_id} \
  -H 'Accept: application/json'

```

`GET /api/test/{test_id}`

*Get an test by id*

Endpoint for getting test by id.

<h3 id="gettest-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|test_id|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
{
  "id": 10,
  "name": "string",
  "task_id": 0,
  "input_data": "string",
  "output_data": "string"
}
```

<h3 id="gettest-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|[TestComponent](#schematestcomponent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## deleteTest

<a id="opIddeleteTest"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE http://localhost:8000/api/test/{test_id}

```

`DELETE /api/test/{test_id}`

*Delete a test*

Endpoint for test deleting.

<h3 id="deletetest-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|test_id|path|integer(int64)|true|none|

<h3 id="deletetest-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|Invalid id or the specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## getTestsForTask

<a id="opIdgetTestsForTask"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/test/task/{test_id} \
  -H 'Accept: application/json'

```

`GET /api/test/task/{test_id}`

*Get tests by task id*

Endpoint for getting tests with by task id.

<h3 id="gettestsfortask-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|test_id|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
[
  {
    "id": 10,
    "name": "string",
    "task_id": 0,
    "input_data": "string",
    "output_data": "string"
  }
]
```

<h3 id="gettestsfortask-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<h3 id="gettestsfortask-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[TestComponent](#schematestcomponent)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» name|string|false|none|none|
|» task_id|integer(int64)|false|none|none|
|» input_data|string|true|none|none|
|» output_data|string|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

<h1 id="exam-manager-openapi-3-0-exam_session">exam_session</h1>

Operations with tests.

## getAllExamSessions

<a id="opIdgetAllExamSessions"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/exam_session \
  -H 'Accept: application/json'

```

`GET /api/exam_session`

*Get all exam sessions*

Endpoint for getting all exam sessions with examinee.

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "exam_id": 0,
    "status": "CREATED",
    "start_time_stamp": "string",
    "finish_time_stamp": "string",
    "examinee": {
      "id": 10,
      "first_name": "string",
      "last_name": "string",
      "email": "string",
      "phone_number": "string"
    }
  }
]
```

<h3 id="getallexamsessions-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<h3 id="getallexamsessions-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[ExamSessionComponent](#schemaexamsessioncomponent)]|false|none|none|
|» id|string|false|none|none|
|» exam_id|integer(int64)|false|none|none|
|» status|string|false|none|none|
|» start_time_stamp|string|false|none|none|
|» finish_time_stamp|string|false|none|none|
|» examinee|object|false|none|none|
|»» id|integer(int64)|false|none|none|
|»» first_name|string|false|none|none|
|»» last_name|string|false|none|none|
|»» email|string|false|none|none|
|»» phone_number|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|CREATED|
|status|STARTED|
|status|FINISHED|
|status|EXPIRED|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## createExamSession

<a id="opIdcreateExamSession"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8000/api/exam_session \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

`POST /api/exam_session`

*Creating a new exam session*

Endpoint for creating a new exam session. Requires a JSON payload with exam session details in the request body.

> Body parameter

```json
{
  "id": "string",
  "exam_id": 0,
  "status": "CREATED",
  "start_time_stamp": "string",
  "finish_time_stamp": "string",
  "examinee": {
    "id": 10,
    "first_name": "string",
    "last_name": "string",
    "email": "string",
    "phone_number": "string"
  }
}
```

<h3 id="createexamsession-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ExamSessionComponent](#schemaexamsessioncomponent)|true|JSON payload containing Test.|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "exam_id": 0,
  "status": "CREATED",
  "start_time_stamp": "string",
  "finish_time_stamp": "string",
  "examinee": {
    "id": 10,
    "first_name": "string",
    "last_name": "string",
    "email": "string",
    "phone_number": "string"
  }
}
```

<h3 id="createexamsession-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|[ExamSessionComponent](#schemaexamsessioncomponent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## getExamSession

<a id="opIdgetExamSession"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/exam_session/{exam_session_id} \
  -H 'Accept: application/json'

```

`GET /api/exam_session/{exam_session_id}`

*Get an exam session by id*

Endpoint for getting exam session with examinee by id.

<h3 id="getexamsession-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|exam_session_id|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "exam_id": 0,
  "status": "CREATED",
  "start_time_stamp": "string",
  "finish_time_stamp": "string",
  "examinee": {
    "id": 10,
    "first_name": "string",
    "last_name": "string",
    "email": "string",
    "phone_number": "string"
  }
}
```

<h3 id="getexamsession-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|[ExamSessionComponent](#schemaexamsessioncomponent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|Inline|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<h3 id="getexamsession-responseschema">Response Schema</h3>

Status Code **400**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[ApiError](#schemaapierror)]|false|none|none|
|» status|string|true|none|none|
|» message|string|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## deleteExamSession

<a id="opIddeleteExamSession"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE http://localhost:8000/api/exam_session/{exam_session_id}

```

`DELETE /api/exam_session/{exam_session_id}`

*Delete an exam session*

Endpoint for exam session deleting.

<h3 id="deleteexamsession-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|exam_session_id|path|string|true|none|

<h3 id="deleteexamsession-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|Invalid id or the specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## getExamSessionsByExam

<a id="opIdgetExamSessionsByExam"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/exam_session/{exam_id} \
  -H 'Accept: application/json'

```

`GET /api/exam_session/{exam_id}`

*Get exam sessions by exam id*

Endpoint for getting exam sessions by exam id.

<h3 id="getexamsessionsbyexam-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|exam_id|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "exam_id": 0,
    "status": "CREATED",
    "start_time_stamp": "string",
    "finish_time_stamp": "string",
    "examinee": {
      "id": 10,
      "first_name": "string",
      "last_name": "string",
      "email": "string",
      "phone_number": "string"
    }
  }
]
```

<h3 id="getexamsessionsbyexam-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<h3 id="getexamsessionsbyexam-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[ExamSessionComponent](#schemaexamsessioncomponent)]|false|none|none|
|» id|string|false|none|none|
|» exam_id|integer(int64)|false|none|none|
|» status|string|false|none|none|
|» start_time_stamp|string|false|none|none|
|» finish_time_stamp|string|false|none|none|
|» examinee|object|false|none|none|
|»» id|integer(int64)|false|none|none|
|»» first_name|string|false|none|none|
|»» last_name|string|false|none|none|
|»» email|string|false|none|none|
|»» phone_number|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|CREATED|
|status|STARTED|
|status|FINISHED|
|status|EXPIRED|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

<h1 id="exam-manager-openapi-3-0-submission">submission</h1>

Operations with submissions.

## getSubmission

<a id="opIdgetSubmission"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/submission/{submission_id} \
  -H 'Accept: application/json'

```

`GET /api/submission/{submission_id}`

*Get submission by id*

Endpoint for getting submission by id.

<h3 id="getsubmission-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|submission_id|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
{
  "id": 10,
  "task_id": 10,
  "exam_session_id": "string",
  "user_source_code": "string",
  "submit_time": "2023-03-21 23:59:59",
  "testResults": [
    {
      "id": 10,
      "submission_id": 10,
      "test_id": 10,
      "actual_output_data": "string",
      "passed": true,
      "elapsed_time": "1000_000"
    }
  ]
}
```

<h3 id="getsubmission-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|[SubmissionComponent](#schemasubmissioncomponent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## getSubmissionsByExamSessionId

<a id="opIdgetSubmissionsByExamSessionId"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/submission/by_exam_session_id/{exam_session_id} \
  -H 'Accept: application/json'

```

`GET /api/submission/by_exam_session_id/{exam_session_id}`

*Get submissions by exam session id*

Endpoint for getting submissions by exam sessions id.

<h3 id="getsubmissionsbyexamsessionid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|exam_session_id|path|string|true|none|

> Example responses

> 200 Response

```json
[
  {
    "id": 10,
    "task_id": 10,
    "exam_session_id": "string",
    "user_source_code": "string",
    "submit_time": "2023-03-21 23:59:59",
    "testResults": [
      {
        "id": 10,
        "submission_id": 10,
        "test_id": 10,
        "actual_output_data": "string",
        "passed": true,
        "elapsed_time": "1000_000"
      }
    ]
  }
]
```

<h3 id="getsubmissionsbyexamsessionid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<h3 id="getsubmissionsbyexamsessionid-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[SubmissionComponent](#schemasubmissioncomponent)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» task_id|integer(int64)|false|none|none|
|» exam_session_id|string|false|none|none|
|» user_source_code|string|false|none|none|
|» submit_time|string|false|none|none|
|» testResults|[[TestResultComponent](#schematestresultcomponent)]|false|none|none|
|»» id|integer(int64)|false|none|none|
|»» submission_id|integer(int64)|false|none|none|
|»» test_id|integer(int64)|false|none|none|
|»» actual_output_data|string|false|none|none|
|»» passed|boolean|false|none|none|
|»» elapsed_time|integer(int128)|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

<h1 id="exam-manager-openapi-3-0-examinee">examinee</h1>

## getExaminees

<a id="opIdgetExaminees"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/examinee \
  -H 'Accept: application/json'

```

`GET /api/examinee`

*Get examinees*

Endpoint for getting examinees.

> Example responses

> 200 Response

```json
[
  {
    "id": 10,
    "first_name": "string",
    "last_name": "string",
    "email": "string",
    "phone_number": "string"
  }
]
```

<h3 id="getexaminees-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|Inline|

<h3 id="getexaminees-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[ExamineeComponent](#schemaexamineecomponent)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» first_name|string|false|none|none|
|» last_name|string|false|none|none|
|» email|string|false|none|none|
|» phone_number|string|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## createExaminee

<a id="opIdcreateExaminee"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8000/api/examinee \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

`POST /api/examinee`

*Creating a new examinee*

Endpoint for creating a new examinee. Requires a JSON payload with exam session details in the request body.

> Body parameter

```json
{
  "id": 10,
  "first_name": "string",
  "last_name": "string",
  "email": "string",
  "phone_number": "string"
}
```

<h3 id="createexaminee-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ExamineeComponent](#schemaexamineecomponent)|true|JSON payload containing Test.|

> Example responses

> 200 Response

```json
{
  "id": 10,
  "first_name": "string",
  "last_name": "string",
  "email": "string",
  "phone_number": "string"
}
```

<h3 id="createexaminee-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|[ExamineeComponent](#schemaexamineecomponent)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request. The request was invalid or malformed.|None|
|405|[Method Not Allowed](https://tools.ietf.org/html/rfc7231#section-6.5.5)|The specified HTTP method is not supported for this resource.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## getExamineeById

<a id="opIdgetExamineeById"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8000/api/examinee/{examinee_id} \
  -H 'Accept: application/json'

```

`GET /api/examinee/{examinee_id}`

*Get examinee by id*

Endpoint for getting examinee by id.

<h3 id="getexamineebyid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|examinee_id|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
{
  "id": 10,
  "first_name": "string",
  "last_name": "string",
  "email": "string",
  "phone_number": "string"
}
```

<h3 id="getexamineebyid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation.|[ExamineeComponent](#schemaexamineecomponent)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

# Schemas

<h2 id="tocS_ExamComponent">ExamComponent</h2>
<!-- backwards compatibility -->
<a id="schemaexamcomponent"></a>
<a id="schema_ExamComponent"></a>
<a id="tocSexamcomponent"></a>
<a id="tocsexamcomponent"></a>

```json
{
  "id": 10,
  "examiner_id": 10,
  "name": "string",
  "description": "string",
  "programming_language": "JAVA",
  "max_duration": "1000_000",
  "TTL": "1000_000",
  "creation_date": "2023-03-21 23:59:59",
  "tasks": [
    {
      "id": 10,
      "exam_id": 10,
      "name": "string",
      "description": "string",
      "author_source_code": "string",
      "tests": [
        {
          "id": 10,
          "name": "string",
          "task_id": 0,
          "input_data": "string",
          "output_data": "string"
        }
      ]
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|examiner_id|integer(int64)|true|none|none|
|name|string|true|none|none|
|description|string|false|none|none|
|programming_language|string|true|none|none|
|max_duration|integer(int128)|false|none|none|
|TTL|integer(int128)|false|none|none|
|creation_date|string|false|none|none|
|tasks|[[TaskComponent](#schemataskcomponent)]|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|programming_language|JAVA|
|programming_language|JAVA_SCRIPT|

<h2 id="tocS_TaskComponent">TaskComponent</h2>
<!-- backwards compatibility -->
<a id="schemataskcomponent"></a>
<a id="schema_TaskComponent"></a>
<a id="tocStaskcomponent"></a>
<a id="tocstaskcomponent"></a>

```json
{
  "id": 10,
  "exam_id": 10,
  "name": "string",
  "description": "string",
  "author_source_code": "string",
  "tests": [
    {
      "id": 10,
      "name": "string",
      "task_id": 0,
      "input_data": "string",
      "output_data": "string"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|exam_id|integer(int64)|false|none|none|
|name|string|true|none|none|
|description|string|false|none|none|
|author_source_code|string|false|none|none|
|tests|[[TestComponent](#schematestcomponent)]|false|none|none|

<h2 id="tocS_TestComponent">TestComponent</h2>
<!-- backwards compatibility -->
<a id="schematestcomponent"></a>
<a id="schema_TestComponent"></a>
<a id="tocStestcomponent"></a>
<a id="tocstestcomponent"></a>

```json
{
  "id": 10,
  "name": "string",
  "task_id": 0,
  "input_data": "string",
  "output_data": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|name|string|false|none|none|
|task_id|integer(int64)|false|none|none|
|input_data|string|true|none|none|
|output_data|string|true|none|none|

<h2 id="tocS_ExamSessionComponent">ExamSessionComponent</h2>
<!-- backwards compatibility -->
<a id="schemaexamsessioncomponent"></a>
<a id="schema_ExamSessionComponent"></a>
<a id="tocSexamsessioncomponent"></a>
<a id="tocsexamsessioncomponent"></a>

```json
{
  "id": "string",
  "exam_id": 0,
  "status": "CREATED",
  "start_time_stamp": "string",
  "finish_time_stamp": "string",
  "examinee": {
    "id": 10,
    "first_name": "string",
    "last_name": "string",
    "email": "string",
    "phone_number": "string"
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|exam_id|integer(int64)|false|none|none|
|status|string|false|none|none|
|start_time_stamp|string|false|none|none|
|finish_time_stamp|string|false|none|none|
|examinee|[ExamineeComponent](#schemaexamineecomponent)|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|CREATED|
|status|STARTED|
|status|FINISHED|
|status|EXPIRED|

<h2 id="tocS_ExamineeComponent">ExamineeComponent</h2>
<!-- backwards compatibility -->
<a id="schemaexamineecomponent"></a>
<a id="schema_ExamineeComponent"></a>
<a id="tocSexamineecomponent"></a>
<a id="tocsexamineecomponent"></a>

```json
{
  "id": 10,
  "first_name": "string",
  "last_name": "string",
  "email": "string",
  "phone_number": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|first_name|string|false|none|none|
|last_name|string|false|none|none|
|email|string|false|none|none|
|phone_number|string|false|none|none|

<h2 id="tocS_TestResultComponent">TestResultComponent</h2>
<!-- backwards compatibility -->
<a id="schematestresultcomponent"></a>
<a id="schema_TestResultComponent"></a>
<a id="tocStestresultcomponent"></a>
<a id="tocstestresultcomponent"></a>

```json
{
  "id": 10,
  "submission_id": 10,
  "test_id": 10,
  "actual_output_data": "string",
  "passed": true,
  "elapsed_time": "1000_000"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|submission_id|integer(int64)|false|none|none|
|test_id|integer(int64)|false|none|none|
|actual_output_data|string|false|none|none|
|passed|boolean|false|none|none|
|elapsed_time|integer(int128)|false|none|none|

<h2 id="tocS_SubmissionComponent">SubmissionComponent</h2>
<!-- backwards compatibility -->
<a id="schemasubmissioncomponent"></a>
<a id="schema_SubmissionComponent"></a>
<a id="tocSsubmissioncomponent"></a>
<a id="tocssubmissioncomponent"></a>

```json
{
  "id": 10,
  "task_id": 10,
  "exam_session_id": "string",
  "user_source_code": "string",
  "submit_time": "2023-03-21 23:59:59",
  "testResults": [
    {
      "id": 10,
      "submission_id": 10,
      "test_id": 10,
      "actual_output_data": "string",
      "passed": true,
      "elapsed_time": "1000_000"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|task_id|integer(int64)|false|none|none|
|exam_session_id|string|false|none|none|
|user_source_code|string|false|none|none|
|submit_time|string|false|none|none|
|testResults|[[TestResultComponent](#schematestresultcomponent)]|false|none|none|

<h2 id="tocS_ApiError">ApiError</h2>
<!-- backwards compatibility -->
<a id="schemaapierror"></a>
<a id="schema_ApiError"></a>
<a id="tocSapierror"></a>
<a id="tocsapierror"></a>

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

