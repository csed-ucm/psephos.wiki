# API Reference

## Authentication

- oAuth2 authentication. 

    - Flow: password

    - Token URL = `auth/jwt/login`

* API Key (APIKeyCookie)
    - Parameter Name: **fastapiusersauth**, in: cookie. 

<h1 id="university-polling-api-workspaces">Workspaces</h1>

## get_workspaces_workspaces_get

<a id="opIdget_workspaces_workspaces_get"></a>

> Code samples

`GET /workspaces`

*Get Workspaces*

Returns all workspaces where the current user is a member.
The request does not accept any query parameters.

> Example responses

> 200 Response

```json
{
  "workspaces": [
    {
      "description": "This is an example workspace",
      "name": "Workspace 01",
      "owner": "true"
    },
    {
      "description": "This is another example workspace",
      "name": "Workspace 02",
      "owner": "false"
    }
  ]
}
```

<h3 id="get_workspaces_workspaces_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of all workspaces|[WorkspaceList](#schemaworkspacelist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## create_workspace_workspaces_post

<a id="opIdcreate_workspace_workspaces_post"></a>

> Code samples

`POST /workspaces`

*Create Workspace*

Creates a new workspace for the current user.
Body parameters:
- **name** (str): name of the workspace, must be unique
- **description** (str): description of the workspace

Returns the created workspace information.

> Body parameter

```json
{
  "description": "This is an example workspace",
  "name": "Workspace 01"
}
```

<h3 id="create_workspace_workspaces_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[WorkspaceCreateInput](#schemaworkspacecreateinput)|true|none|

> Example responses

> 201 Response

```json
{
  "description": "This is an example workspace",
  "name": "Workspace 01"
}
```

<h3 id="create_workspace_workspaces_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created workspaces|[WorkspaceCreateOutput](#schemaworkspacecreateoutput)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## get_workspace_permissions_workspaces_permissions_get

<a id="opIdget_workspace_permissions_workspaces_permissions_get"></a>

> Code samples

`GET /workspaces/permissions`

*Get Workspace Permissions*

> Example responses

> 200 Response

```json
{
  "permissions": [
    "get_workspaces",
    "create_workspace",
    "get_workspace",
    "update_workspace",
    "delete_workspace",
    "get_workspace_members",
    "add_workspace_members",
    "remove_workspace_member",
    "get_groups",
    "create_group",
    "get_workspace_policies",
    "get_workspace_policy",
    "set_workspace_policy",
    "get_workspace_permissions"
  ]
}
```

<h3 id="get_workspace_permissions_workspaces_permissions_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of all workspace permissions|[PermissionList](#schemapermissionlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## get_workspace_workspaces__workspace_id__get

<a id="opIdget_workspace_workspaces__workspace_id__get"></a>

> Code samples

`GET /workspaces/{workspace_id}`

*Get Workspace*

### Description:
Endpoint to get a workspace with the given id.
By default, it returns the basic information of the workspace such as id, name, and description.
The user can specify other resources to include in the response using the query parameters.

For example, to include groups and members in the response, the user can send the following GET request:
> `/workspaces/6497fdbafe12e8ff9017f253?include=groups&include=members`

To include all resources, the user can send the following GET request:
> `/workspaces/6497fdbafe12e8ff9017f253?include=all`

To get basic information of the workspace, the user can send the following GET request:
> `/workspaces/6497fdbafe12e8ff9017f253`

### Path parameters:
- **workspace_id** (str): id of the workspace

### Query parameters:
- **include** (str): resources to include in the response

    #### Possible values:
    - **groups**: include groups in the response
    - **members**: include members in the response
    - **policies**: include policies in the response
    - **all**: include all resources in the response

### Response:
Returns a workspace with the given id.

<h3 id="get_workspace_workspaces__workspace_id__get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace_id|path|string|true|none|
|include|query|any|false|none|

> Example responses

> 200 Response

```json
{
  "description": "This is an example workspace",
  "id": "1a2b3c4d5e6f7g8h9i0j",
  "name": "Workspace 01"
}
```

<h3 id="get_workspace_workspaces__workspace_id__get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Workspace data|[Workspace](#schemaworkspace)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## update_workspace_workspaces__workspace_id__patch

<a id="opIdupdate_workspace_workspaces__workspace_id__patch"></a>

> Code samples

`PATCH /workspaces/{workspace_id}`

*Update Workspace*

Updates the workspace with the given id.
Query parameters:
    @param workspace_id: id of the workspace to update
Body parameters:
- **name** (str): name of the workspace, must be unique
- **description** (str): description of the workspace

Returns the updated workspace.

> Body parameter

```json
{
  "description": "This is an example workspace",
  "name": "Workspace 01"
}
```

<h3 id="update_workspace_workspaces__workspace_id__patch-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace_id|path|string|true|none|
|body|body|[WorkspaceUpdateRequest](#schemaworkspaceupdaterequest)|true|none|

> Example responses

> 200 Response

```json
{
  "description": "This is an example workspace",
  "id": "1a2b3c4d5e6f7g8h9i0j",
  "name": "Workspace 01"
}
```

<h3 id="update_workspace_workspaces__workspace_id__patch-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Updated workspace|[Workspace](#schemaworkspace)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## delete_workspace_workspaces__workspace_id__delete

<a id="opIddelete_workspace_workspaces__workspace_id__delete"></a>

> Code samples

`DELETE /workspaces/{workspace_id}`

*Delete Workspace*

Deletes the workspace with the given id.
Query parameters:
    @param workspace_id: id of the workspace to delete

Returns status code 204 if the workspace is deleted successfully.
Response has no detail.

<h3 id="delete_workspace_workspaces__workspace_id__delete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace_id|path|string|true|none|

> Example responses

> 422 Response

```json
{
  "detail": [
    {
      "loc": [
        "string"
      ],
      "msg": "string",
      "type": "string"
    }
  ]
}
```

<h3 id="delete_workspace_workspaces__workspace_id__delete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Deleted workspace|None|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## get_groups_workspaces__workspace_id__groups_get

<a id="opIdget_groups_workspaces__workspace_id__groups_get"></a>

> Code samples

`GET /workspaces/{workspace_id}/groups`

*Get Groups*

<h3 id="get_groups_workspaces__workspace_id__groups_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace_id|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "groups": [
    {
      "id": "5eb7cf5a86d9755df3a6c593",
      "name": "string",
      "description": "string"
    }
  ]
}
```

<h3 id="get_groups_workspaces__workspace_id__groups_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of all groups|[GroupList](#schemagrouplist)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## create_group_workspaces__workspace_id__groups_post

<a id="opIdcreate_group_workspaces__workspace_id__groups_post"></a>

> Code samples

`POST /workspaces/{workspace_id}/groups`

*Create Group*

> Body parameter

```json
{
  "description": "My first Group",
  "name": "Group 01"
}
```

<h3 id="create_group_workspaces__workspace_id__groups_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace_id|path|string|true|none|
|body|body|[GroupCreateInput](#schemagroupcreateinput)|true|none|

> Example responses

> 201 Response

```json
{
  "id": "5eb7cf5a86d9755df3a6c593",
  "name": "string",
  "description": "string"
}
```

<h3 id="create_group_workspaces__workspace_id__groups_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created Group|[GroupCreateOutput](#schemagroupcreateoutput)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## get_workspace_members_workspaces__workspace_id__members_get

<a id="opIdget_workspace_members_workspaces__workspace_id__members_get"></a>

> Code samples

`GET /workspaces/{workspace_id}/members`

*Get Workspace Members*

<h3 id="get_workspace_members_workspaces__workspace_id__members_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace_id|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "members": [
    {
      "email": "jdoe@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "role": "admin"
    },
    {
      "email": "jsmith@example.com",
      "first_name": "Jack",
      "last_name": "Smith",
      "role": "user"
    }
  ]
}
```

<h3 id="get_workspace_members_workspaces__workspace_id__members_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of all groups|[MemberList](#schemamemberlist)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## add_workspace_members_workspaces__workspace_id__members_post

<a id="opIdadd_workspace_members_workspaces__workspace_id__members_post"></a>

> Code samples

`POST /workspaces/{workspace_id}/members`

*Add Workspace Members*

> Body parameter

```json
{
  "accounts": [
    "1a2b3c4d5e6f7g8h9i0j",
    "2a3b4c5d6e7f8g9h0i1j",
    "3a4b5c6d7e8f9g0h1i2j"
  ]
}
```

<h3 id="add_workspace_members_workspaces__workspace_id__members_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace_id|path|string|true|none|
|body|body|[AddMembers](#schemaaddmembers)|true|none|

> Example responses

> 200 Response

```json
{
  "members": [
    {
      "email": "jdoe@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "role": "admin"
    },
    {
      "email": "jsmith@example.com",
      "first_name": "Jack",
      "last_name": "Smith",
      "role": "user"
    }
  ]
}
```

<h3 id="add_workspace_members_workspaces__workspace_id__members_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List added members|[MemberList](#schemamemberlist)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## remove_workspace_member_workspaces__workspace_id__members__account_id__delete

<a id="opIdremove_workspace_member_workspaces__workspace_id__members__account_id__delete"></a>

> Code samples

`DELETE /workspaces/{workspace_id}/members/{account_id}`

*Remove Workspace Member*

<h3 id="remove_workspace_member_workspaces__workspace_id__members__account_id__delete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace_id|path|string|true|none|
|account_id|path|string|true|none|

> Example responses

> 200 Response

```json
null
```

<h3 id="remove_workspace_member_workspaces__workspace_id__members__account_id__delete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Updated list removed members|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="remove_workspace_member_workspaces__workspace_id__members__account_id__delete-responseschema">Response Schema</h3>

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## get_workspace_policies_workspaces__workspace_id__policies_get

<a id="opIdget_workspace_policies_workspaces__workspace_id__policies_get"></a>

> Code samples

`GET /workspaces/{workspace_id}/policies`

*Get Workspace Policies*

<h3 id="get_workspace_policies_workspaces__workspace_id__policies_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace_id|path|string|true|none|
|account_id|query|string|false|none|

> Example responses

> 200 Response

```json
{
  "policies": [
    {
      "permissions": [
        "get_workspace",
        "get_groups"
      ],
      "policy_holder": {
        "email": "email@example.com",
        "first_name": "Name",
        "id": "1a2b3c4d5e6f7g8h9i0j",
        "last_name": "Surname"
      }
    },
    {
      "permissions": [
        "get_workspace",
        "get_groups"
      ],
      "policy_holder": {
        "email": "email@example.com",
        "first_name": "Name",
        "id": "1a2b3c4d5e6f7g8h9i0j",
        "last_name": "Surname"
      }
    }
  ]
}
```

<h3 id="get_workspace_policies_workspaces__workspace_id__policies_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of all policies|[PolicyList](#schemapolicylist)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## set_workspace_policy_workspaces__workspace_id__policies__policy_id__put

<a id="opIdset_workspace_policy_workspaces__workspace_id__policies__policy_id__put"></a>

> Code samples

`PUT /workspaces/{workspace_id}/policies/{policy_id}`

*Set Workspace Policy*

Sets the permissions for a user in a workspace.
Query parameters:
    @param workspace_id: id of the workspace to update
Body parameters:
- **user_id** (str): id of the user to update
- **permissions** (int): new permissions for the user

Returns the updated workspace.

> Body parameter

```json
{
  "permissions": [
    "get_workspace_info",
    "list_members"
  ]
}
```

<h3 id="set_workspace_policy_workspaces__workspace_id__policies__policy_id__put-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace_id|path|string|true|none|
|policy_id|path|string|true|none|
|body|body|[PolicyInput](#schemapolicyinput)|true|none|

> Example responses

> 200 Response

```json
{
  "permissions": [
    "get_workspaces",
    "create_workspace",
    "get_workspace",
    "update_workspace",
    "delete_workspace",
    "get_workspace_members",
    "add_workspace_members",
    "remove_workspace_member",
    "get_groups",
    "create_group",
    "get_all_workspace_policies",
    "get_workspace_policy",
    "set_workspace_policy"
  ],
  "policy_holder": {
    "email": "email@example.com",
    "first_name": "Name",
    "id": "1a2b3c4d5e6f7g8h9i0j",
    "last_name": "Surname"
  }
}
```

<h3 id="set_workspace_policy_workspaces__workspace_id__policies__policy_id__put-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Updated permissions|[PolicyOutput](#schemapolicyoutput)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## get_polls_workspaces__workspace_id__polls_get

<a id="opIdget_polls_workspaces__workspace_id__polls_get"></a>

> Code samples

`GET /workspaces/{workspace_id}/polls`

*Get Polls*

<h3 id="get_polls_workspaces__workspace_id__polls_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace_id|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "polls": [
    {
      "description": "This is an example poll",
      "id": "1a2b3c4d5e6f7g8h9i0j",
      "name": "Poll 01",
      "published": true
    },
    {
      "description": "This is an example poll",
      "id": "1a2b3c4d5e6f7g8h9i0j",
      "name": "Poll 02",
      "published": true
    }
  ]
}
```

<h3 id="get_polls_workspaces__workspace_id__polls_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of all polls in the workspace|[PollList](#schemapolllist)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## create_poll_workspaces__workspace_id__polls_post

<a id="opIdcreate_poll_workspaces__workspace_id__polls_post"></a>

> Code samples

`POST /workspaces/{workspace_id}/polls`

*Create Poll*

> Body parameter

```json
{
  "name": "string",
  "description": "string",
  "public": true,
  "published": true,
  "questions": [
    {
      "id": 0,
      "question": "string",
      "question_type": "string",
      "options": [
        "string"
      ],
      "correct_answer": [
        0
      ]
    }
  ]
}
```

<h3 id="create_poll_workspaces__workspace_id__polls_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace_id|path|string|true|none|
|body|body|[CreatePollRequest](#schemacreatepollrequest)|true|none|

> Example responses

> 201 Response

```json
{
  "description": "This is an example poll",
  "id": "1a2b3c4d5e6f7g8h9i0j",
  "name": "Poll 01",
  "published": true
}
```

<h3 id="create_poll_workspaces__workspace_id__polls_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created poll|[PollResponse](#schemapollresponse)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

<h1 id="university-polling-api-groups">Groups</h1>

## get_all_groups_groups__get

<a id="opIdget_all_groups_groups__get"></a>

> Code samples

`GET /groups/`

*Get All Groups*

<h3 id="get_all_groups_groups__get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|workspace|query|any|false|none|
|account|query|any|false|none|
|name|query|any|false|none|

> Example responses

> 200 Response

```json
{
  "groups": [
    {
      "id": "5eb7cf5a86d9755df3a6c593",
      "name": "string",
      "description": "string"
    }
  ]
}
```

<h3 id="get_all_groups_groups__get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of groups|[GroupList](#schemagrouplist)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## create_group_groups__post

<a id="opIdcreate_group_groups__post"></a>

> Code samples

`POST /groups/`

*Create Group*

> Body parameter

```json
{
  "description": "My first Group",
  "name": "Group 01",
  "workspace": "60b9d1c8e1f1d5f5f5b4f8e1"
}
```

<h3 id="create_group_groups__post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[GroupCreateRequest](#schemagroupcreaterequest)|true|none|

> Example responses

> 201 Response

```json
{
  "id": "5eb7cf5a86d9755df3a6c593",
  "name": "string",
  "description": "string"
}
```

<h3 id="create_group_groups__post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created Group|[GroupCreateOutput](#schemagroupcreateoutput)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## get_group_permissions_groups_permissions_get

<a id="opIdget_group_permissions_groups_permissions_get"></a>

> Code samples

`GET /groups/permissions`

*Get Group Permissions*

> Example responses

> 200 Response

```json
{
  "permissions": [
    "get_workspaces",
    "create_workspace",
    "get_workspace",
    "update_workspace",
    "delete_workspace",
    "get_workspace_members",
    "add_workspace_members",
    "remove_workspace_member",
    "get_groups",
    "create_group",
    "get_workspace_policies",
    "get_workspace_policy",
    "set_workspace_policy",
    "get_workspace_permissions"
  ]
}
```

<h3 id="get_group_permissions_groups_permissions_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of all Group permissions|[PermissionList](#schemapermissionlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## get_group_groups__group_id__get

<a id="opIdget_group_groups__group_id__get"></a>

> Code samples

`GET /groups/{group_id}`

*Get Group*

<h3 id="get_group_groups__group_id__get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|group_id|path|string|true|none|
|include|query|any|false|none|

> Example responses

> 200 Response

```json
{
  "id": "5eb7cf5a86d9755df3a6c593",
  "name": "string",
  "description": "string",
  "workspace": {},
  "members": [
    null
  ],
  "policies": [
    null
  ]
}
```

<h3 id="get_group_groups__group_id__get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Get a group|[Group](#schemagroup)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## update_group_groups__group_id__patch

<a id="opIdupdate_group_groups__group_id__patch"></a>

> Code samples

`PATCH /groups/{group_id}`

*Update Group*

> Body parameter

```json
{
  "Description": "Updated description"
}
```

<h3 id="update_group_groups__group_id__patch-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|group_id|path|string|true|none|
|body|body|[GroupUpdateRequest](#schemagroupupdaterequest)|true|none|

> Example responses

> 200 Response

```json
{
  "id": "5eb7cf5a86d9755df3a6c593",
  "name": "string",
  "description": "string"
}
```

<h3 id="update_group_groups__group_id__patch-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Update a group|[GroupShort](#schemagroupshort)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## delete_group_groups__group_id__delete

<a id="opIddelete_group_groups__group_id__delete"></a>

> Code samples

`DELETE /groups/{group_id}`

*Delete Group*

<h3 id="delete_group_groups__group_id__delete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|group_id|path|string|true|none|

> Example responses

> 422 Response

```json
{
  "detail": [
    {
      "loc": [
        "string"
      ],
      "msg": "string",
      "type": "string"
    }
  ]
}
```

<h3 id="delete_group_groups__group_id__delete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Delete a group|None|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## get_group_members_groups__group_id__members_get

<a id="opIdget_group_members_groups__group_id__members_get"></a>

> Code samples

`GET /groups/{group_id}/members`

*Get Group Members*

<h3 id="get_group_members_groups__group_id__members_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|group_id|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "members": [
    {
      "email": "jdoe@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "role": "admin"
    },
    {
      "email": "jsmith@example.com",
      "first_name": "Jack",
      "last_name": "Smith",
      "role": "user"
    }
  ]
}
```

<h3 id="get_group_members_groups__group_id__members_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of group members|[MemberList](#schemamemberlist)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## add_group_members_groups__group_id__members_post

<a id="opIdadd_group_members_groups__group_id__members_post"></a>

> Code samples

`POST /groups/{group_id}/members`

*Add Group Members*

> Body parameter

```json
{
  "accounts": [
    "1a2b3c4d5e6f7g8h9i0j",
    "2a3b4c5d6e7f8g9h0i1j",
    "3a4b5c6d7e8f9g0h1i2j"
  ]
}
```

<h3 id="add_group_members_groups__group_id__members_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|group_id|path|string|true|none|
|body|body|[AddMembers](#schemaaddmembers)|true|none|

> Example responses

> 200 Response

```json
{
  "members": [
    {
      "email": "jdoe@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "role": "admin"
    },
    {
      "email": "jsmith@example.com",
      "first_name": "Jack",
      "last_name": "Smith",
      "role": "user"
    }
  ]
}
```

<h3 id="add_group_members_groups__group_id__members_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of group members|[MemberList](#schemamemberlist)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## remove_group_member_groups__group_id__members__account_id__delete

<a id="opIdremove_group_member_groups__group_id__members__account_id__delete"></a>

> Code samples

`DELETE /groups/{group_id}/members/{account_id}`

*Remove Group Member*

<h3 id="remove_group_member_groups__group_id__members__account_id__delete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|group_id|path|string|true|none|
|account_id|path|string|true|none|

> Example responses

> 200 Response

```json
null
```

<h3 id="remove_group_member_groups__group_id__members__account_id__delete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Updated list removed members|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="remove_group_member_groups__group_id__members__account_id__delete-responseschema">Response Schema</h3>

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## get_group_policies_groups__group_id__policies_get

<a id="opIdget_group_policies_groups__group_id__policies_get"></a>

> Code samples

`GET /groups/{group_id}/policies`

*Get Group Policies*

<h3 id="get_group_policies_groups__group_id__policies_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|group_id|path|string|true|none|
|account_id|query|string|false|none|

> Example responses

> 200 Response

```json
{
  "policies": [
    {
      "permissions": [
        "get_workspace",
        "get_groups"
      ],
      "policy_holder": {
        "email": "email@example.com",
        "first_name": "Name",
        "id": "1a2b3c4d5e6f7g8h9i0j",
        "last_name": "Surname"
      }
    },
    {
      "permissions": [
        "get_workspace",
        "get_groups"
      ],
      "policy_holder": {
        "email": "email@example.com",
        "first_name": "Name",
        "id": "1a2b3c4d5e6f7g8h9i0j",
        "last_name": "Surname"
      }
    }
  ]
}
```

<h3 id="get_group_policies_groups__group_id__policies_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of all policies|[PolicyList](#schemapolicylist)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## set_group_policy_groups__group_id__policies__policy_id__put

<a id="opIdset_group_policy_groups__group_id__policies__policy_id__put"></a>

> Code samples

`PUT /groups/{group_id}/policies/{policy_id}`

*Set Group Policy*

Sets the permissions for a user in a workspace.
Query parameters:
    @param workspace_id: id of the workspace to update
Body parameters:
- **user_id** (str): id of the user to update
- **permissions** (int): new permissions for the user

> Body parameter

```json
{
  "permissions": [
    "get_workspace_info",
    "list_members"
  ]
}
```

<h3 id="set_group_policy_groups__group_id__policies__policy_id__put-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|group_id|path|string|true|none|
|policy_id|path|string|true|none|
|body|body|[PolicyInput](#schemapolicyinput)|true|none|

> Example responses

> 200 Response

```json
{
  "permissions": [
    "get_workspaces",
    "create_workspace",
    "get_workspace",
    "update_workspace",
    "delete_workspace",
    "get_workspace_members",
    "add_workspace_members",
    "remove_workspace_member",
    "get_groups",
    "create_group",
    "get_all_workspace_policies",
    "get_workspace_policy",
    "set_workspace_policy"
  ],
  "policy_holder": {
    "email": "email@example.com",
    "first_name": "Name",
    "id": "1a2b3c4d5e6f7g8h9i0j",
    "last_name": "Surname"
  }
}
```

<h3 id="set_group_policy_groups__group_id__policies__policy_id__put-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Updated policy|[PolicyOutput](#schemapolicyoutput)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

<h1 id="university-polling-api-polls">Polls</h1>

## get_poll_polls__poll_id__get

<a id="opIdget_poll_polls__poll_id__get"></a>

> Code samples

`GET /polls/{poll_id}`

*Get Poll*

<h3 id="get_poll_polls__poll_id__get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|poll_id|path|string|true|none|
|include|query|any|false|none|

> Example responses

> 200 Response

```json
{
  "description": "This is an example poll",
  "id": "1a2b3c4d5e6f7g8h9i0j",
  "name": "Poll 01",
  "published": true
}
```

<h3 id="get_poll_polls__poll_id__get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Poll details|[PollResponse](#schemapollresponse)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## update_poll_polls__poll_id__patch

<a id="opIdupdate_poll_polls__poll_id__patch"></a>

> Code samples

`PATCH /polls/{poll_id}`

*Update Poll*

> Body parameter

```json
{
  "description": "This is an example poll",
  "name": "Poll 01",
  "published": true
}
```

<h3 id="update_poll_polls__poll_id__patch-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|poll_id|path|string|true|none|
|body|body|[UpdatePollRequest](#schemaupdatepollrequest)|true|none|

> Example responses

> 200 Response

```json
{
  "description": "This is an example poll",
  "id": "1a2b3c4d5e6f7g8h9i0j",
  "name": "Poll 01",
  "published": true
}
```

<h3 id="update_poll_polls__poll_id__patch-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Update Poll detail|[PollResponse](#schemapollresponse)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## delete_poll_polls__poll_id__delete

<a id="opIddelete_poll_polls__poll_id__delete"></a>

> Code samples

`DELETE /polls/{poll_id}`

*Delete Poll*

<h3 id="delete_poll_polls__poll_id__delete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|poll_id|path|string|true|none|

> Example responses

> 422 Response

```json
{
  "detail": [
    {
      "loc": [
        "string"
      ],
      "msg": "string",
      "type": "string"
    }
  ]
}
```

<h3 id="delete_poll_polls__poll_id__delete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Result of delete operation|None|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## get_questions_polls__poll_id__questions_get

<a id="opIdget_questions_polls__poll_id__questions_get"></a>

> Code samples

`GET /polls/{poll_id}/questions`

*Get Questions*

<h3 id="get_questions_polls__poll_id__questions_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|poll_id|path|string|true|none|
|include|query|any|false|none|

> Example responses

> 200 Response

```json
{
  "questions": [
    {
      "id": 0,
      "question": "string",
      "question_type": "string",
      "options": [
        "string"
      ],
      "correct_answer": [
        0
      ]
    }
  ]
}
```

<h3 id="get_questions_polls__poll_id__questions_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Questions in a poll|[QuestionList](#schemaquestionlist)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## get_policies_polls__poll_id__policies_get

<a id="opIdget_policies_polls__poll_id__policies_get"></a>

> Code samples

`GET /polls/{poll_id}/policies`

*Get Policies*

<h3 id="get_policies_polls__poll_id__policies_get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|poll_id|path|string|true|none|
|include|query|any|false|none|

> Example responses

> 200 Response

```json
{
  "policies": [
    {
      "permissions": [
        "get_workspace",
        "get_groups"
      ],
      "policy_holder": {
        "email": "email@example.com",
        "first_name": "Name",
        "id": "1a2b3c4d5e6f7g8h9i0j",
        "last_name": "Surname"
      }
    },
    {
      "permissions": [
        "get_workspace",
        "get_groups"
      ],
      "policy_holder": {
        "email": "email@example.com",
        "first_name": "Name",
        "id": "1a2b3c4d5e6f7g8h9i0j",
        "last_name": "Surname"
      }
    }
  ]
}
```

<h3 id="get_policies_polls__poll_id__policies_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Policy list of a poll|[PolicyList](#schemapolicylist)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

<h1 id="university-polling-api-accounts">Accounts</h1>

## get_all_accounts_accounts_get

<a id="opIdget_all_accounts_accounts_get"></a>

> Code samples

`GET /accounts`

*Get All Accounts*

> Example responses

> 200 Response

```json
{
  "accounts": [
    {
      "id": "5eb7cf5a86d9755df3a6c593",
      "email": "user@example.com",
      "first_name": "string",
      "last_name": "string"
    }
  ]
}
```

<h3 id="get_all_accounts_accounts_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[AccountList](#schemaaccountlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## users_current_user_accounts_me_get

<a id="opIdusers_current_user_accounts_me_get"></a>

> Code samples

`GET /accounts/me`

*Users:Current User*

> Example responses

> 200 Response

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Smith",
  "password": "pass1234"
}
```

<h3 id="users_current_user_accounts_me_get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[Account](#schemaaccount)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Missing token or inactive user.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## delete_my_account_accounts_me_delete

<a id="opIddelete_my_account_accounts_me_delete"></a>

> Code samples

`DELETE /accounts/me`

*Delete My Account*

## Delete current user account

This route deletes the account of the currently logged in user.

### Request body

- **user** - User object

### Expected Response

**204** - *The account has been deleted*

<h3 id="delete_my_account_accounts_me_delete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Successful Response|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## users_patch_current_user_accounts_me_patch

<a id="opIdusers_patch_current_user_accounts_me_patch"></a>

> Code samples

`PATCH /accounts/me`

*Users:Patch Current User*

> Body parameter

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Smith",
  "password": "pass1234"
}
```

<h3 id="users_patch_current_user_accounts_me_patch-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[UpdateAccount](#schemaupdateaccount)|true|none|

> Example responses

> 200 Response

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Smith",
  "password": "pass1234"
}
```

> Bad Request

```json
{
  "detail": "UPDATE_USER_EMAIL_ALREADY_EXISTS"
}
```

```json
{
  "detail": {
    "code": "UPDATE_USER_INVALID_PASSWORD",
    "reason": "Password should beat least 3 characters"
  }
}
```

<h3 id="users_patch_current_user_accounts_me_patch-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[Account](#schemaaccount)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request|[ErrorModel](#schemaerrormodel)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Missing token or inactive user.|None|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## users_delete_user_accounts__id__delete

<a id="opIdusers_delete_user_accounts__id__delete"></a>

> Code samples

`DELETE /accounts/{id}`

*Users:Delete User*

<h3 id="users_delete_user_accounts__id__delete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string|true|none|

> Example responses

> 422 Response

```json
{
  "detail": [
    {
      "loc": [
        "string"
      ],
      "msg": "string",
      "type": "string"
    }
  ]
}
```

<h3 id="users_delete_user_accounts__id__delete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|Successful Response|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Missing token or inactive user.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Not a superuser.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|The user does not exist.|None|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## users_user_accounts__id__get

<a id="opIdusers_user_accounts__id__get"></a>

> Code samples

`GET /accounts/{id}`

*Users:User*

<h3 id="users_user_accounts__id__get-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Smith",
  "password": "pass1234"
}
```

<h3 id="users_user_accounts__id__get-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[Account](#schemaaccount)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Missing token or inactive user.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Not a superuser.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|The user does not exist.|None|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

## users_patch_user_accounts__id__patch

<a id="opIdusers_patch_user_accounts__id__patch"></a>

> Code samples

`PATCH /accounts/{id}`

*Users:Patch User*

> Body parameter

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Smith",
  "password": "pass1234"
}
```

<h3 id="users_patch_user_accounts__id__patch-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string|true|none|
|body|body|[UpdateAccount](#schemaupdateaccount)|true|none|

> Example responses

> 200 Response

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Smith",
  "password": "pass1234"
}
```

> Bad Request

```json
{
  "detail": "UPDATE_USER_EMAIL_ALREADY_EXISTS"
}
```

```json
{
  "detail": {
    "code": "UPDATE_USER_INVALID_PASSWORD",
    "reason": "Password should beat least 3 characters"
  }
}
```

<h3 id="users_patch_user_accounts__id__patch-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[Account](#schemaaccount)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request|[ErrorModel](#schemaerrormodel)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Missing token or inactive user.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Not a superuser.|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|The user does not exist.|None|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
OAuth2PasswordBearer, APIKeyCookie
</aside>

<h1 id="university-polling-api-authentication">Authentication</h1>

## auth_token_login_auth_jwt_login_post

<a id="opIdauth_token_login_auth_jwt_login_post"></a>

> Code samples

`POST /auth/jwt/login`

*Auth:Token.Login*

> Body parameter

```yaml
grant_type: string
username: string
password: string
scope: ""
client_id: string
client_secret: string

```

<h3 id="auth_token_login_auth_jwt_login_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Body_auth_token_login_auth_jwt_login_post](#schemabody_auth_token_login_auth_jwt_login_post)|true|none|

> Example responses

> 200 Response

```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiOTIyMWZmYzktNjQwZi00MzcyLTg2ZDMtY2U2NDJjYmE1NjAzIiwiYXVkIjoiZmFzdGFwaS11c2VyczphdXRoIiwiZXhwIjoxNTcxNTA0MTkzfQ.M10bjOe45I5Ncu_uXvOmVV8QxnL-nZfcH96U90JaocI",
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiOTIyMWZmYzktNjQwZi00MzcyLTg2ZDMtY2U2NDJjYmE1NjAzIiwiYXVkIjoiZmFzdGFwaS11c2VyczphdXRoIiwiZXhwIjoxNTcxNTA0MTkzfQ.M10bjOe45I5Ncu_uXvOmVV8QxnL-nZfcH96U90JaocI",
  "token_type": "bearer",
  "expires_in": 3600
}
```

> Bad Request

```json
{
  "detail": "LOGIN_BAD_CREDENTIALS"
}
```

```json
{
  "detail": "LOGIN_USER_NOT_VERIFIED"
}
```

> 422 Response

```json
{
  "detail": [
    {
      "loc": [
        "string"
      ],
      "msg": "string",
      "type": "string"
    }
  ]
}
```

<h3 id="auth_token_login_auth_jwt_login_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[LoginResponse](#schemaloginresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request|[ErrorModel](#schemaerrormodel)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## refresh_jwt_auth_jwt_refresh_post

<a id="opIdrefresh_jwt_auth_jwt_refresh_post"></a>

> Code samples

`POST /auth/jwt/refresh`

*Refresh Jwt*

Refresh the access token using the refresh token.

Headers:
    authorization: `Authorization` header with the access token
    refresh_token: `Refresh-Token` header with the refresh token

<h3 id="refresh_jwt_auth_jwt_refresh_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|authorization|header|string|true|none|
|refresh-token|header|string|true|none|

> Example responses

> 200 Response

```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiOTIyMWZmYzktNjQwZi00MzcyLTg2ZDMtY2U2NDJjYmE1NjAzIiwiYXVkIjoiZmFzdGFwaS11c2VyczphdXRoIiwiZXhwIjoxNTcxNTA0MTkzfQ.M10bjOe45I5Ncu_uXvOmVV8QxnL-nZfcH96U90JaocI",
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiOTIyMWZmYzktNjQwZi00MzcyLTg2ZDMtY2U2NDJjYmE1NjAzIiwiYXVkIjoiZmFzdGFwaS11c2VyczphdXRoIiwiZXhwIjoxNTcxNTA0MTkzfQ.M10bjOe45I5Ncu_uXvOmVV8QxnL-nZfcH96U90JaocI",
  "token_type": "bearer",
  "expires_in": 3600
}
```

> Bad Request

```json
{
  "detail": "LOGIN_BAD_CREDENTIALS"
}
```

```json
{
  "detail": "LOGIN_USER_NOT_VERIFIED"
}
```

> 422 Response

```json
{
  "detail": [
    {
      "loc": [
        "string"
      ],
      "msg": "string",
      "type": "string"
    }
  ]
}
```

<h3 id="refresh_jwt_auth_jwt_refresh_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[LoginResponse](#schemaloginresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request|[ErrorModel](#schemaerrormodel)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## refresh_jwt_with_client_ID_auth_jwt_postman_refresh_post

<a id="opIdrefresh_jwt_with_client_ID_auth_jwt_postman_refresh_post"></a>

> Code samples

`POST /auth/jwt/postman_refresh`

*Refresh Jwt With Client Id*

Refresh the access token using the refresh token.

Headers:
    authorization: `Authorization` header with the access token
Body:
    refresh_token: `Refresh-Token` header with the refresh token

> Body parameter

```json
"string"
```

<h3 id="refresh_jwt_with_client_id_auth_jwt_postman_refresh_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|authorization|header|string|true|none|
|body|body|string|true|none|

> Example responses

> 200 Response

```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiOTIyMWZmYzktNjQwZi00MzcyLTg2ZDMtY2U2NDJjYmE1NjAzIiwiYXVkIjoiZmFzdGFwaS11c2VyczphdXRoIiwiZXhwIjoxNTcxNTA0MTkzfQ.M10bjOe45I5Ncu_uXvOmVV8QxnL-nZfcH96U90JaocI",
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiOTIyMWZmYzktNjQwZi00MzcyLTg2ZDMtY2U2NDJjYmE1NjAzIiwiYXVkIjoiZmFzdGFwaS11c2VyczphdXRoIiwiZXhwIjoxNTcxNTA0MTkzfQ.M10bjOe45I5Ncu_uXvOmVV8QxnL-nZfcH96U90JaocI",
  "token_type": "bearer",
  "expires_in": 3600
}
```

> Bad Request

```json
{
  "detail": "LOGIN_BAD_CREDENTIALS"
}
```

```json
{
  "detail": "LOGIN_USER_NOT_VERIFIED"
}
```

> 422 Response

```json
{
  "detail": [
    {
      "loc": [
        "string"
      ],
      "msg": "string",
      "type": "string"
    }
  ]
}
```

<h3 id="refresh_jwt_with_client_id_auth_jwt_postman_refresh_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[LoginResponse](#schemaloginresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request|[ErrorModel](#schemaerrormodel)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## register_register_auth_register_post

<a id="opIdregister_register_auth_register_post"></a>

> Code samples

`POST /auth/register`

*Register:Register*

> Body parameter

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Smith",
  "password": "pass1234"
}
```

<h3 id="register_register_auth_register_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[CreateAccount](#schemacreateaccount)|true|none|

> Example responses

> 201 Response

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Smith",
  "password": "pass1234"
}
```

> Bad Request

```json
{
  "detail": "REGISTER_USER_ALREADY_EXISTS"
}
```

```json
{
  "detail": {
    "code": "REGISTER_INVALID_PASSWORD",
    "reason": "Password should beat least 3 characters"
  }
}
```

<h3 id="register_register_auth_register_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Successful Response|[Account](#schemaaccount)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request|[ErrorModel](#schemaerrormodel)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

## reset_forgot_password_auth_forgot_password_post

<a id="opIdreset_forgot_password_auth_forgot_password_post"></a>

> Code samples

`POST /auth/forgot-password`

*Reset:Forgot Password*

> Body parameter

```json
{
  "email": "user@example.com"
}
```

<h3 id="reset_forgot_password_auth_forgot_password_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Body_reset_forgot_password_auth_forgot_password_post](#schemabody_reset_forgot_password_auth_forgot_password_post)|true|none|

> Example responses

> 202 Response

```json
null
```

<h3 id="reset_forgot_password_auth_forgot_password_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|202|[Accepted](https://tools.ietf.org/html/rfc7231#section-6.3.3)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="reset_forgot_password_auth_forgot_password_post-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## reset_reset_password_auth_reset_password_post

<a id="opIdreset_reset_password_auth_reset_password_post"></a>

> Code samples

`POST /auth/reset-password`

*Reset:Reset Password*

> Body parameter

```json
{
  "token": "string",
  "password": "string"
}
```

<h3 id="reset_reset_password_auth_reset_password_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Body_reset_reset_password_auth_reset_password_post](#schemabody_reset_reset_password_auth_reset_password_post)|true|none|

> Example responses

> 200 Response

```json
null
```

> Bad Request

```json
{
  "detail": "RESET_PASSWORD_BAD_TOKEN"
}
```

```json
{
  "detail": {
    "code": "RESET_PASSWORD_INVALID_PASSWORD",
    "reason": "Password should be at least 3 characters"
  }
}
```

<h3 id="reset_reset_password_auth_reset_password_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request|[ErrorModel](#schemaerrormodel)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="reset_reset_password_auth_reset_password_post-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## verify_request_token_auth_request_verify_token_post

<a id="opIdverify_request_token_auth_request_verify_token_post"></a>

> Code samples

`POST /auth/request-verify-token`

*Verify:Request-Token*

> Body parameter

```json
{
  "email": "user@example.com"
}
```

<h3 id="verify_request_token_auth_request_verify_token_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Body_verify_request_token_auth_request_verify_token_post](#schemabody_verify_request_token_auth_request_verify_token_post)|true|none|

> Example responses

> 202 Response

```json
null
```

<h3 id="verify_request_token_auth_request_verify_token_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|202|[Accepted](https://tools.ietf.org/html/rfc7231#section-6.3.3)|Successful Response|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<h3 id="verify_request_token_auth_request_verify_token_post-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## verify_verify_auth_verify_post

<a id="opIdverify_verify_auth_verify_post"></a>

> Code samples

`POST /auth/verify`

*Verify:Verify*

> Body parameter

```json
{
  "token": "string"
}
```

<h3 id="verify_verify_auth_verify_post-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Body_verify_verify_auth_verify_post](#schemabody_verify_verify_auth_verify_post)|true|none|

> Example responses

> 200 Response

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Smith",
  "password": "pass1234"
}
```

> Bad Request

```json
{
  "detail": "VERIFY_USER_BAD_TOKEN"
}
```

```json
{
  "detail": "VERIFY_USER_ALREADY_VERIFIED"
}
```

<h3 id="verify_verify_auth_verify_post-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful Response|[Account](#schemaaccount)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request|[ErrorModel](#schemaerrormodel)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation Error|[HTTPValidationError](#schemahttpvalidationerror)|

<aside class="success">
This operation does not require authentication
</aside>

# Schemas

<h2 id="tocS_Account">Account</h2>
<!-- backwards compatibility -->
<a id="schemaaccount"></a>
<a id="schema_Account"></a>
<a id="tocSaccount"></a>
<a id="tocsaccount"></a>

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Smith",
  "password": "pass1234"
}

```

Account

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|none|
|email|string(email)|true|none|none|
|is_active|boolean|false|none|none|
|is_superuser|boolean|false|none|none|
|is_verified|boolean|false|none|none|
|first_name|string|false|none|none|
|last_name|string|false|none|none|

<h2 id="tocS_AccountList">AccountList</h2>
<!-- backwards compatibility -->
<a id="schemaaccountlist"></a>
<a id="schema_AccountList"></a>
<a id="tocSaccountlist"></a>
<a id="tocsaccountlist"></a>

```json
{
  "accounts": [
    {
      "id": "5eb7cf5a86d9755df3a6c593",
      "email": "user@example.com",
      "first_name": "string",
      "last_name": "string"
    }
  ]
}

```

AccountList

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|accounts|[[AccountShort](#schemaaccountshort)]|true|none|none|

<h2 id="tocS_AccountShort">AccountShort</h2>
<!-- backwards compatibility -->
<a id="schemaaccountshort"></a>
<a id="schema_AccountShort"></a>
<a id="tocSaccountshort"></a>
<a id="tocsaccountshort"></a>

```json
{
  "id": "5eb7cf5a86d9755df3a6c593",
  "email": "user@example.com",
  "first_name": "string",
  "last_name": "string"
}

```

AccountShort

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|none|
|email|string(email)|true|none|none|
|first_name|string|true|none|none|
|last_name|string|true|none|none|

<h2 id="tocS_AddMembers">AddMembers</h2>
<!-- backwards compatibility -->
<a id="schemaaddmembers"></a>
<a id="schema_AddMembers"></a>
<a id="tocSaddmembers"></a>
<a id="tocsaddmembers"></a>

```json
{
  "accounts": [
    "1a2b3c4d5e6f7g8h9i0j",
    "2a3b4c5d6e7f8g9h0i1j",
    "3a4b5c6d7e8f9g0h1i2j"
  ]
}

```

AddMembers

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|accounts|[string]|true|none|none|

<h2 id="tocS_Body_auth_token_login_auth_jwt_login_post">Body_auth_token_login_auth_jwt_login_post</h2>
<!-- backwards compatibility -->
<a id="schemabody_auth_token_login_auth_jwt_login_post"></a>
<a id="schema_Body_auth_token_login_auth_jwt_login_post"></a>
<a id="tocSbody_auth_token_login_auth_jwt_login_post"></a>
<a id="tocsbody_auth_token_login_auth_jwt_login_post"></a>

```json
{
  "grant_type": "string",
  "username": "string",
  "password": "string",
  "scope": "",
  "client_id": "string",
  "client_secret": "string"
}

```

Body_auth_token_login_auth_jwt_login_post

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|grant_type|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|username|string|true|none|none|
|password|string|true|none|none|
|scope|string|false|none|none|
|client_id|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|client_secret|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

<h2 id="tocS_Body_reset_forgot_password_auth_forgot_password_post">Body_reset_forgot_password_auth_forgot_password_post</h2>
<!-- backwards compatibility -->
<a id="schemabody_reset_forgot_password_auth_forgot_password_post"></a>
<a id="schema_Body_reset_forgot_password_auth_forgot_password_post"></a>
<a id="tocSbody_reset_forgot_password_auth_forgot_password_post"></a>
<a id="tocsbody_reset_forgot_password_auth_forgot_password_post"></a>

```json
{
  "email": "user@example.com"
}

```

Body_reset_forgot_password_auth_forgot_password_post

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string(email)|true|none|none|

<h2 id="tocS_Body_reset_reset_password_auth_reset_password_post">Body_reset_reset_password_auth_reset_password_post</h2>
<!-- backwards compatibility -->
<a id="schemabody_reset_reset_password_auth_reset_password_post"></a>
<a id="schema_Body_reset_reset_password_auth_reset_password_post"></a>
<a id="tocSbody_reset_reset_password_auth_reset_password_post"></a>
<a id="tocsbody_reset_reset_password_auth_reset_password_post"></a>

```json
{
  "token": "string",
  "password": "string"
}

```

Body_reset_reset_password_auth_reset_password_post

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|token|string|true|none|none|
|password|string|true|none|none|

<h2 id="tocS_Body_verify_request_token_auth_request_verify_token_post">Body_verify_request_token_auth_request_verify_token_post</h2>
<!-- backwards compatibility -->
<a id="schemabody_verify_request_token_auth_request_verify_token_post"></a>
<a id="schema_Body_verify_request_token_auth_request_verify_token_post"></a>
<a id="tocSbody_verify_request_token_auth_request_verify_token_post"></a>
<a id="tocsbody_verify_request_token_auth_request_verify_token_post"></a>

```json
{
  "email": "user@example.com"
}

```

Body_verify_request_token_auth_request_verify_token_post

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string(email)|true|none|none|

<h2 id="tocS_Body_verify_verify_auth_verify_post">Body_verify_verify_auth_verify_post</h2>
<!-- backwards compatibility -->
<a id="schemabody_verify_verify_auth_verify_post"></a>
<a id="schema_Body_verify_verify_auth_verify_post"></a>
<a id="tocSbody_verify_verify_auth_verify_post"></a>
<a id="tocsbody_verify_verify_auth_verify_post"></a>

```json
{
  "token": "string"
}

```

Body_verify_verify_auth_verify_post

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|token|string|true|none|none|

<h2 id="tocS_CreateAccount">CreateAccount</h2>
<!-- backwards compatibility -->
<a id="schemacreateaccount"></a>
<a id="schema_CreateAccount"></a>
<a id="tocScreateaccount"></a>
<a id="tocscreateaccount"></a>

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Smith",
  "password": "pass1234"
}

```

CreateAccount

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string(email)|true|none|none|
|password|string|true|none|none|
|is_active|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|boolean|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|is_superuser|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|boolean|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|is_verified|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|boolean|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|first_name|string|false|none|none|
|last_name|string|false|none|none|

<h2 id="tocS_CreatePollRequest">CreatePollRequest</h2>
<!-- backwards compatibility -->
<a id="schemacreatepollrequest"></a>
<a id="schema_CreatePollRequest"></a>
<a id="tocScreatepollrequest"></a>
<a id="tocscreatepollrequest"></a>

```json
{
  "name": "string",
  "description": "string",
  "public": true,
  "published": true,
  "questions": [
    {
      "id": 0,
      "question": "string",
      "question_type": "string",
      "options": [
        "string"
      ],
      "correct_answer": [
        0
      ]
    }
  ]
}

```

CreatePollRequest

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|true|none|none|
|description|string|true|none|none|
|public|boolean|true|none|none|
|published|boolean|true|none|none|
|questions|[[Question](#schemaquestion)]|true|none|none|

<h2 id="tocS_ErrorModel">ErrorModel</h2>
<!-- backwards compatibility -->
<a id="schemaerrormodel"></a>
<a id="schema_ErrorModel"></a>
<a id="tocSerrormodel"></a>
<a id="tocserrormodel"></a>

```json
{
  "detail": "string"
}

```

ErrorModel

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|detail|any|true|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|
|»» **additionalProperties**|string|false|none|none|

<h2 id="tocS_Group">Group</h2>
<!-- backwards compatibility -->
<a id="schemagroup"></a>
<a id="schema_Group"></a>
<a id="tocSgroup"></a>
<a id="tocsgroup"></a>

```json
{
  "id": "5eb7cf5a86d9755df3a6c593",
  "name": "string",
  "description": "string",
  "workspace": {},
  "members": [
    null
  ],
  "policies": [
    null
  ]
}

```

Group

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|description|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|workspace|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|any|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|members|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[any]|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|policies|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[any]|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

<h2 id="tocS_GroupCreateInput">GroupCreateInput</h2>
<!-- backwards compatibility -->
<a id="schemagroupcreateinput"></a>
<a id="schema_GroupCreateInput"></a>
<a id="tocSgroupcreateinput"></a>
<a id="tocsgroupcreateinput"></a>

```json
{
  "description": "My first Group",
  "name": "Group 01"
}

```

GroupCreateInput

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|false|none|none|
|description|string|false|none|none|

<h2 id="tocS_GroupCreateOutput">GroupCreateOutput</h2>
<!-- backwards compatibility -->
<a id="schemagroupcreateoutput"></a>
<a id="schema_GroupCreateOutput"></a>
<a id="tocSgroupcreateoutput"></a>
<a id="tocsgroupcreateoutput"></a>

```json
{
  "id": "5eb7cf5a86d9755df3a6c593",
  "name": "string",
  "description": "string"
}

```

GroupCreateOutput

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|none|
|name|string|true|none|none|
|description|string|true|none|none|

<h2 id="tocS_GroupCreateRequest">GroupCreateRequest</h2>
<!-- backwards compatibility -->
<a id="schemagroupcreaterequest"></a>
<a id="schema_GroupCreateRequest"></a>
<a id="tocSgroupcreaterequest"></a>
<a id="tocsgroupcreaterequest"></a>

```json
{
  "description": "My first Group",
  "name": "Group 01",
  "workspace": "60b9d1c8e1f1d5f5f5b4f8e1"
}

```

GroupCreateRequest

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|false|none|none|
|workspace|string|true|none|none|
|description|string|false|none|none|

<h2 id="tocS_GroupList">GroupList</h2>
<!-- backwards compatibility -->
<a id="schemagrouplist"></a>
<a id="schema_GroupList"></a>
<a id="tocSgrouplist"></a>
<a id="tocsgrouplist"></a>

```json
{
  "groups": [
    {
      "id": "5eb7cf5a86d9755df3a6c593",
      "name": "string",
      "description": "string"
    }
  ]
}

```

GroupList

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|groups|any|true|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[[GroupShort](#schemagroupshort)]|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[[Group](#schemagroup)]|false|none|none|

<h2 id="tocS_GroupShort">GroupShort</h2>
<!-- backwards compatibility -->
<a id="schemagroupshort"></a>
<a id="schema_GroupShort"></a>
<a id="tocSgroupshort"></a>
<a id="tocsgroupshort"></a>

```json
{
  "id": "5eb7cf5a86d9755df3a6c593",
  "name": "string",
  "description": "string"
}

```

GroupShort

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|none|
|name|string|true|none|none|
|description|string|true|none|none|

<h2 id="tocS_GroupUpdateRequest">GroupUpdateRequest</h2>
<!-- backwards compatibility -->
<a id="schemagroupupdaterequest"></a>
<a id="schema_GroupUpdateRequest"></a>
<a id="tocSgroupupdaterequest"></a>
<a id="tocsgroupupdaterequest"></a>

```json
{
  "Description": "Updated description"
}

```

GroupUpdateRequest

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|description|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

<h2 id="tocS_HTTPValidationError">HTTPValidationError</h2>
<!-- backwards compatibility -->
<a id="schemahttpvalidationerror"></a>
<a id="schema_HTTPValidationError"></a>
<a id="tocShttpvalidationerror"></a>
<a id="tocshttpvalidationerror"></a>

```json
{
  "detail": [
    {
      "loc": [
        "string"
      ],
      "msg": "string",
      "type": "string"
    }
  ]
}

```

HTTPValidationError

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|detail|[[ValidationError](#schemavalidationerror)]|false|none|none|

<h2 id="tocS_LoginResponse">LoginResponse</h2>
<!-- backwards compatibility -->
<a id="schemaloginresponse"></a>
<a id="schema_LoginResponse"></a>
<a id="tocSloginresponse"></a>
<a id="tocsloginresponse"></a>

```json
{
  "access_token": "string",
  "token_type": "Bearer",
  "scope": "string",
  "client_id": "string",
  "expires_in": 3600,
  "refresh_token": "string"
}

```

LoginResponse

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|access_token|string|true|none|none|
|token_type|string|false|none|none|
|scope|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|client_id|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|expires_in|integer|false|none|none|
|refresh_token|string|true|none|none|

<h2 id="tocS_Member">Member</h2>
<!-- backwards compatibility -->
<a id="schemamember"></a>
<a id="schema_Member"></a>
<a id="tocSmember"></a>
<a id="tocsmember"></a>

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "id": "1a2b3c4d5e6f7g8h9i0j",
  "last_name": "Doe"
}

```

Member

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|none|
|email|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string(email)|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|first_name|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|last_name|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|description|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

<h2 id="tocS_MemberList">MemberList</h2>
<!-- backwards compatibility -->
<a id="schemamemberlist"></a>
<a id="schema_MemberList"></a>
<a id="tocSmemberlist"></a>
<a id="tocsmemberlist"></a>

```json
{
  "members": [
    {
      "email": "jdoe@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "role": "admin"
    },
    {
      "email": "jsmith@example.com",
      "first_name": "Jack",
      "last_name": "Smith",
      "role": "user"
    }
  ]
}

```

MemberList

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|members|[[Member](#schemamember)]|true|none|none|

<h2 id="tocS_PermissionList">PermissionList</h2>
<!-- backwards compatibility -->
<a id="schemapermissionlist"></a>
<a id="schema_PermissionList"></a>
<a id="tocSpermissionlist"></a>
<a id="tocspermissionlist"></a>

```json
{
  "permissions": [
    "get_workspaces",
    "create_workspace",
    "get_workspace",
    "update_workspace",
    "delete_workspace",
    "get_workspace_members",
    "add_workspace_members",
    "remove_workspace_member",
    "get_groups",
    "create_group",
    "get_workspace_policies",
    "get_workspace_policy",
    "set_workspace_policy",
    "get_workspace_permissions"
  ]
}

```

PermissionList

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|permissions|[string]|true|none|none|

<h2 id="tocS_PolicyInput">PolicyInput</h2>
<!-- backwards compatibility -->
<a id="schemapolicyinput"></a>
<a id="schema_PolicyInput"></a>
<a id="tocSpolicyinput"></a>
<a id="tocspolicyinput"></a>

```json
{
  "permissions": [
    "get_workspace_info",
    "list_members"
  ]
}

```

PolicyInput

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|policy_id|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|account_id|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|group_id|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|permissions|[string]|true|none|none|

<h2 id="tocS_PolicyList">PolicyList</h2>
<!-- backwards compatibility -->
<a id="schemapolicylist"></a>
<a id="schema_PolicyList"></a>
<a id="tocSpolicylist"></a>
<a id="tocspolicylist"></a>

```json
{
  "policies": [
    {
      "permissions": [
        "get_workspace",
        "get_groups"
      ],
      "policy_holder": {
        "email": "email@example.com",
        "first_name": "Name",
        "id": "1a2b3c4d5e6f7g8h9i0j",
        "last_name": "Surname"
      }
    },
    {
      "permissions": [
        "get_workspace",
        "get_groups"
      ],
      "policy_holder": {
        "email": "email@example.com",
        "first_name": "Name",
        "id": "1a2b3c4d5e6f7g8h9i0j",
        "last_name": "Surname"
      }
    }
  ]
}

```

PolicyList

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|policies|[[PolicyShort](#schemapolicyshort)]|true|none|none|

<h2 id="tocS_PolicyOutput">PolicyOutput</h2>
<!-- backwards compatibility -->
<a id="schemapolicyoutput"></a>
<a id="schema_PolicyOutput"></a>
<a id="tocSpolicyoutput"></a>
<a id="tocspolicyoutput"></a>

```json
{
  "permissions": [
    "get_workspaces",
    "create_workspace",
    "get_workspace",
    "update_workspace",
    "delete_workspace",
    "get_workspace_members",
    "add_workspace_members",
    "remove_workspace_member",
    "get_groups",
    "create_group",
    "get_all_workspace_policies",
    "get_workspace_policy",
    "set_workspace_policy"
  ],
  "policy_holder": {
    "email": "email@example.com",
    "first_name": "Name",
    "id": "1a2b3c4d5e6f7g8h9i0j",
    "last_name": "Surname"
  }
}

```

PolicyOutput

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|permissions|[string]|true|none|none|
|policy_holder|any|false|none|none|

<h2 id="tocS_PolicyShort">PolicyShort</h2>
<!-- backwards compatibility -->
<a id="schemapolicyshort"></a>
<a id="schema_PolicyShort"></a>
<a id="tocSpolicyshort"></a>
<a id="tocspolicyshort"></a>

```json
{
  "id": "5eb7cf5a86d9755df3a6c593",
  "policy_holder_type": "account",
  "policy_holder": null,
  "permissions": {}
}

```

PolicyShort

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|none|
|policy_holder_type|string|true|none|none|
|policy_holder|any|false|none|none|
|permissions|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|any|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|policy_holder_type|account|
|policy_holder_type|group|

<h2 id="tocS_PollList">PollList</h2>
<!-- backwards compatibility -->
<a id="schemapolllist"></a>
<a id="schema_PollList"></a>
<a id="tocSpolllist"></a>
<a id="tocspolllist"></a>

```json
{
  "polls": [
    {
      "description": "This is an example poll",
      "id": "1a2b3c4d5e6f7g8h9i0j",
      "name": "Poll 01",
      "published": true
    },
    {
      "description": "This is an example poll",
      "id": "1a2b3c4d5e6f7g8h9i0j",
      "name": "Poll 02",
      "published": true
    }
  ]
}

```

PollList

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|polls|[[PollShort](#schemapollshort)]|true|none|none|

<h2 id="tocS_PollResponse">PollResponse</h2>
<!-- backwards compatibility -->
<a id="schemapollresponse"></a>
<a id="schema_PollResponse"></a>
<a id="tocSpollresponse"></a>
<a id="tocspollresponse"></a>

```json
{
  "description": "This is an example poll",
  "id": "1a2b3c4d5e6f7g8h9i0j",
  "name": "Poll 01",
  "published": true
}

```

PollResponse

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|workspace|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|any|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|true|none|none|
|description|string|true|none|none|
|public|boolean|true|none|none|
|published|boolean|true|none|none|
|questions|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[[Question](#schemaquestion)]|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|policies|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[any]|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

<h2 id="tocS_PollShort">PollShort</h2>
<!-- backwards compatibility -->
<a id="schemapollshort"></a>
<a id="schema_PollShort"></a>
<a id="tocSpollshort"></a>
<a id="tocspollshort"></a>

```json
{
  "poll": {
    "description": "This is an example poll",
    "id": "1a2b3c4d5e6f7g8h9i0j",
    "name": "Poll 01",
    "published": true
  }
}

```

PollShort

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|none|
|name|string|true|none|none|
|description|string|true|none|none|
|public|boolean|true|none|none|
|published|boolean|true|none|none|

<h2 id="tocS_Question">Question</h2>
<!-- backwards compatibility -->
<a id="schemaquestion"></a>
<a id="schema_Question"></a>
<a id="tocSquestion"></a>
<a id="tocsquestion"></a>

```json
{
  "id": 0,
  "question": "string",
  "question_type": "string",
  "options": [
    "string"
  ],
  "correct_answer": [
    0
  ]
}

```

Question

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|none|none|
|question|string|true|none|none|
|question_type|string|true|none|none|
|options|[string]|true|none|none|
|correct_answer|[integer]|true|none|none|

<h2 id="tocS_QuestionList">QuestionList</h2>
<!-- backwards compatibility -->
<a id="schemaquestionlist"></a>
<a id="schema_QuestionList"></a>
<a id="tocSquestionlist"></a>
<a id="tocsquestionlist"></a>

```json
{
  "questions": [
    {
      "id": 0,
      "question": "string",
      "question_type": "string",
      "options": [
        "string"
      ],
      "correct_answer": [
        0
      ]
    }
  ]
}

```

QuestionList

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|questions|[[Question](#schemaquestion)]|true|none|none|

<h2 id="tocS_UpdateAccount">UpdateAccount</h2>
<!-- backwards compatibility -->
<a id="schemaupdateaccount"></a>
<a id="schema_UpdateAccount"></a>
<a id="tocSupdateaccount"></a>
<a id="tocsupdateaccount"></a>

```json
{
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Smith",
  "password": "pass1234"
}

```

UpdateAccount

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|password|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string(email)|true|none|none|
|is_active|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|boolean|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|is_superuser|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|boolean|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|is_verified|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|boolean|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|first_name|string|false|none|none|
|last_name|string|false|none|none|

<h2 id="tocS_UpdatePollRequest">UpdatePollRequest</h2>
<!-- backwards compatibility -->
<a id="schemaupdatepollrequest"></a>
<a id="schema_UpdatePollRequest"></a>
<a id="tocSupdatepollrequest"></a>
<a id="tocsupdatepollrequest"></a>

```json
{
  "description": "This is an example poll",
  "name": "Poll 01",
  "published": true
}

```

UpdatePollRequest

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|description|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|public|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|boolean|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|published|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|boolean|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|questions|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[[Question](#schemaquestion)]|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

<h2 id="tocS_ValidationError">ValidationError</h2>
<!-- backwards compatibility -->
<a id="schemavalidationerror"></a>
<a id="schema_ValidationError"></a>
<a id="tocSvalidationerror"></a>
<a id="tocsvalidationerror"></a>

```json
{
  "loc": [
    "string"
  ],
  "msg": "string",
  "type": "string"
}

```

ValidationError

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|loc|[anyOf]|true|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|integer|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|msg|string|true|none|none|
|type|string|true|none|none|

<h2 id="tocS_Workspace">Workspace</h2>
<!-- backwards compatibility -->
<a id="schemaworkspace"></a>
<a id="schema_Workspace"></a>
<a id="tocSworkspace"></a>
<a id="tocsworkspace"></a>

```json
{
  "description": "This is an example workspace",
  "id": "1a2b3c4d5e6f7g8h9i0j",
  "name": "Workspace 01"
}

```

Workspace

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|description|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|members|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[any]|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|groups|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[any]|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|policies|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[any]|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|polls|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[any]|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

<h2 id="tocS_WorkspaceCreateInput">WorkspaceCreateInput</h2>
<!-- backwards compatibility -->
<a id="schemaworkspacecreateinput"></a>
<a id="schema_WorkspaceCreateInput"></a>
<a id="tocSworkspacecreateinput"></a>
<a id="tocsworkspacecreateinput"></a>

```json
{
  "description": "This is an example workspace",
  "name": "Workspace 01"
}

```

WorkspaceCreateInput

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|true|none|none|
|description|string|true|none|none|

<h2 id="tocS_WorkspaceCreateOutput">WorkspaceCreateOutput</h2>
<!-- backwards compatibility -->
<a id="schemaworkspacecreateoutput"></a>
<a id="schema_WorkspaceCreateOutput"></a>
<a id="tocSworkspacecreateoutput"></a>
<a id="tocsworkspacecreateoutput"></a>

```json
{
  "description": "This is an example workspace",
  "name": "Workspace 01"
}

```

WorkspaceCreateOutput

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|none|
|name|string|true|none|none|
|description|string|true|none|none|

<h2 id="tocS_WorkspaceList">WorkspaceList</h2>
<!-- backwards compatibility -->
<a id="schemaworkspacelist"></a>
<a id="schema_WorkspaceList"></a>
<a id="tocSworkspacelist"></a>
<a id="tocsworkspacelist"></a>

```json
{
  "workspaces": [
    {
      "description": "This is an example workspace",
      "name": "Workspace 01",
      "owner": "true"
    },
    {
      "description": "This is another example workspace",
      "name": "Workspace 02",
      "owner": "false"
    }
  ]
}

```

WorkspaceList

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|workspaces|any|true|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[[WorkspaceShort](#schemaworkspaceshort)]|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[[Workspace](#schemaworkspace)]|false|none|none|

<h2 id="tocS_WorkspaceShort">WorkspaceShort</h2>
<!-- backwards compatibility -->
<a id="schemaworkspaceshort"></a>
<a id="schema_WorkspaceShort"></a>
<a id="tocSworkspaceshort"></a>
<a id="tocsworkspaceshort"></a>

```json
{
  "id": "5eb7cf5a86d9755df3a6c593",
  "name": "string",
  "description": "string"
}

```

WorkspaceShort

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|true|none|none|
|name|string|true|none|none|
|description|string|true|none|none|

<h2 id="tocS_WorkspaceUpdateRequest">WorkspaceUpdateRequest</h2>
<!-- backwards compatibility -->
<a id="schemaworkspaceupdaterequest"></a>
<a id="schema_WorkspaceUpdateRequest"></a>
<a id="tocSworkspaceupdaterequest"></a>
<a id="tocsworkspaceupdaterequest"></a>

```json
{
  "description": "This is an example workspace",
  "name": "Workspace 01"
}

```

WorkspaceUpdateRequest

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|

continued

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|description|any|false|none|none|

anyOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|string|false|none|none|

or

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|null|false|none|none|
