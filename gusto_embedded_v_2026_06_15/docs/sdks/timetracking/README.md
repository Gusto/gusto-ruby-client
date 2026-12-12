# TimeTracking

## Overview

### Available Operations

* [get_companies_company_uuid_time_tracking_break_policies](#get_companies_company_uuid_time_tracking_break_policies) - Get all break policies for a company
* [post_companies_company_uuid_time_tracking_break_policies](#post_companies_company_uuid_time_tracking_break_policies) - Create a break policy
* [get_time_tracking_break_policies_break_policy_uuid](#get_time_tracking_break_policies_break_policy_uuid) - Get a break policy
* [put_time_tracking_break_policies_break_policy_uuid](#put_time_tracking_break_policies_break_policy_uuid) - Update a break policy
* [delete_time_tracking_break_policies_break_policy_uuid](#delete_time_tracking_break_policies_break_policy_uuid) - Delete a break policy
* [put_time_tracking_break_policies_break_policy_uuid_assign_employees](#put_time_tracking_break_policies_break_policy_uuid_assign_employees) - Assign employees to a break policy
* [put_time_tracking_break_policies_break_policy_uuid_remove_employees](#put_time_tracking_break_policies_break_policy_uuid_remove_employees) - Remove employees from a break policy
* [get_companies_company_uuid_time_tracking_overtime_policies](#get_companies_company_uuid_time_tracking_overtime_policies) - Get all overtime policies for a company
* [post_companies_company_uuid_time_tracking_overtime_policies](#post_companies_company_uuid_time_tracking_overtime_policies) - Create an overtime policy
* [get_time_tracking_overtime_policies_overtime_policy_uuid](#get_time_tracking_overtime_policies_overtime_policy_uuid) - Get an overtime policy
* [put_time_tracking_overtime_policies_overtime_policy_uuid](#put_time_tracking_overtime_policies_overtime_policy_uuid) - Update an overtime policy
* [delete_time_tracking_overtime_policies_overtime_policy_uuid](#delete_time_tracking_overtime_policies_overtime_policy_uuid) - Delete an overtime policy
* [put_time_tracking_overtime_policies_overtime_policy_uuid_assign_employees](#put_time_tracking_overtime_policies_overtime_policy_uuid_assign_employees) - Assign employees to an overtime policy

## get_companies_company_uuid_time_tracking_break_policies

Fetch all of a company's break policies.

scope: `break_policies:read`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="get-companies-company_uuid-time_tracking-break_policies" method="get" path="/v1/companies/{company_uuid}/time_tracking/break_policies" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetCompaniesCompanyUuidTimeTrackingBreakPoliciesRequest.new(
  company_uuid: '<id>'
)
res = s.time_tracking.get_companies_company_uuid_time_tracking_break_policies(request: req)

unless res.break_policy_list.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                         | Type                                                                                                                                                              | Required                                                                                                                                                          | Description                                                                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                                                                         | [Models::Operations::GetCompaniesCompanyUuidTimeTrackingBreakPoliciesRequest](../../models/operations/getcompaniescompanyuuidtimetrackingbreakpoliciesrequest.md) | :heavy_check_mark:                                                                                                                                                | The request object to use for the request.                                                                                                                        |

### Response

**[T.nilable(Models::Operations::GetCompaniesCompanyUuidTimeTrackingBreakPoliciesResponse)](../../models/operations/getcompaniescompanyuuidtimetrackingbreakpoliciesresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |

## post_companies_company_uuid_time_tracking_break_policies

Create a break policy for a company.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="post-companies-company_uuid-time_tracking-break_policies" method="post" path="/v1/companies/{company_uuid}/time_tracking/break_policies" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.time_tracking.post_companies_company_uuid_time_tracking_break_policies(company_uuid: '<id>', break_policy_create_body: Models::Shared::BreakPolicyCreateBody.new(
  name: '<value>',
  rules: [
    Models::Shared::Rules.new(
      break_type: Models::Shared::BreakPolicyCreateBodyBreakType::REST,
      is_paid: false,
      break_duration_in_minutes: 792_617,
      for_hours_worked_in_minutes: 611_042
    ),
  ]
), x_gusto_api_version: Models::Operations::PostCompaniesCompanyUuidTimeTrackingBreakPoliciesHeaderXGustoAPIVersion::TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

unless res.break_policy.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `company_uuid`                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                           | The UUID of the company                                                                                                                                                                                                      |
| `break_policy_create_body`                                                                                                                                                                                                   | [Models::Shared::BreakPolicyCreateBody](../../models/shared/breakpolicycreatebody.md)                                                                                                                                        | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |
| `x_gusto_api_version`                                                                                                                                                                                                        | [T.nilable(Models::Operations::PostCompaniesCompanyUuidTimeTrackingBreakPoliciesHeaderXGustoAPIVersion)](../../models/operations/postcompaniescompanyuuidtimetrackingbreakpoliciesheaderxgustoapiversion.md)                 | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |

### Response

**[T.nilable(Models::Operations::PostCompaniesCompanyUuidTimeTrackingBreakPoliciesResponse)](../../models/operations/postcompaniescompanyuuidtimetrackingbreakpoliciesresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::ConflictErrorObject      | 409                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |

## get_time_tracking_break_policies_break_policy_uuid

Fetch a break policy.

scope: `break_policies:read`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="get-time_tracking-break_policies-break_policy_uuid" method="get" path="/v1/time_tracking/break_policies/{break_policy_uuid}" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.time_tracking.get_time_tracking_break_policies_break_policy_uuid(break_policy_uuid: '<id>', x_gusto_api_version: Models::Operations::GetTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion::TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

unless res.break_policy.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `break_policy_uuid`                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the break policy                                                                                                                                                                                                     |
| `x_gusto_api_version`                                                                                                                                                                                                        | [T.nilable(Models::Operations::GetTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion)](../../models/operations/gettimetrackingbreakpoliciesbreakpolicyuuidheaderxgustoapiversion.md)                             | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `effective_date`                                                                                                                                                                                                             | [Date](https://ruby-doc.org/stdlib-2.6.1/libdoc/date/rdoc/Date.html)                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                                           | ISO 8601 date. Returns the version of the break policy in effect on that date, with the employees assigned on that date. Returns 404 if the policy did not exist on that date.                                               |

### Response

**[T.nilable(Models::Operations::GetTimeTrackingBreakPoliciesBreakPolicyUuidResponse)](../../models/operations/gettimetrackingbreakpoliciesbreakpolicyuuidresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |

## put_time_tracking_break_policies_break_policy_uuid

Replace a break policy's name, `pay_premium` setting, and rules. Send every rule the policy should keep: existing rules left out of `rules` are deleted. The jurisdiction can't be changed. Changes take effect today.

Deleting a rule fails if an employee on the policy has recorded a break under it today.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="put-time_tracking-break_policies-break_policy_uuid" method="put" path="/v1/time_tracking/break_policies/{break_policy_uuid}" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.time_tracking.put_time_tracking_break_policies_break_policy_uuid(break_policy_uuid: '<id>', break_policy_update_body: Models::Shared::BreakPolicyUpdateBody.new(
  version: '56d00c178bc7393b2a206ed6a86afcb4',
  name: '<value>',
  rules: [
    Models::Shared::BreakPolicyUpdateBodyRules.new(
      is_paid: false,
      break_duration_in_minutes: 53_672,
      for_hours_worked_in_minutes: 293_847
    ),
  ]
), x_gusto_api_version: Models::Operations::PutTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion::TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

unless res.break_policy.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `break_policy_uuid`                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the break policy                                                                                                                                                                                                     |
| `break_policy_update_body`                                                                                                                                                                                                   | [Models::Shared::BreakPolicyUpdateBody](../../models/shared/breakpolicyupdatebody.md)                                                                                                                                        | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |
| `x_gusto_api_version`                                                                                                                                                                                                        | [T.nilable(Models::Operations::PutTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion)](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidheaderxgustoapiversion.md)                             | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |

### Response

**[T.nilable(Models::Operations::PutTimeTrackingBreakPoliciesBreakPolicyUuidResponse)](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::ConflictErrorObject      | 409                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |

## delete_time_tracking_break_policies_break_policy_uuid

Delete a break policy. Employees assigned to it are removed from it.

Fails if an employee on the policy has recorded a break under one of its rules today.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="delete-time_tracking-break_policies-break_policy_uuid" method="delete" path="/v1/time_tracking/break_policies/{break_policy_uuid}" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.time_tracking.delete_time_tracking_break_policies_break_policy_uuid(break_policy_uuid: '<id>', version: '<value>', x_gusto_api_version: Models::Operations::DeleteTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion::TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `break_policy_uuid`                                                                                                                                                                                                          | *::String*                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the break policy                                                                                                                                                                                                     |
| `version`                                                                                                                                                                                                                    | *::String*                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                           | The current version of the object. See the [versioning guide](https://docs.gusto.com/embedded-payroll/docs/idempotency) for information on how to use this field.                                                            |
| `x_gusto_api_version`                                                                                                                                                                                                        | [T.nilable(Models::Operations::DeleteTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion)](../../models/operations/deletetimetrackingbreakpoliciesbreakpolicyuuidheaderxgustoapiversion.md)                       | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |

### Response

**[T.nilable(Models::Operations::DeleteTimeTrackingBreakPoliciesBreakPolicyUuidResponse)](../../models/operations/deletetimetrackingbreakpoliciesbreakpolicyuuidresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::ConflictErrorObject      | 409                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |

## put_time_tracking_break_policies_break_policy_uuid_assign_employees

Assign employees to a break policy. An employee already on a different break policy is moved to this one. Employees already on this policy who are not in the request stay assigned.

Fails if an employee has already recorded a break today.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="put-time_tracking-break_policies-break_policy_uuid-assign_employees" method="put" path="/v1/time_tracking/break_policies/{break_policy_uuid}/assign_employees" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.time_tracking.put_time_tracking_break_policies_break_policy_uuid_assign_employees(break_policy_uuid: '<id>', break_policy_employees_body: Models::Shared::BreakPolicyEmployeesBody.new(
  version: '56d00c178bc7393b2a206ed6a86afcb4',
  employees: []
), x_gusto_api_version: Models::Operations::PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesHeaderXGustoAPIVersion::TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

unless res.break_policy.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                      | Type                                                                                                                                                                                                                           | Required                                                                                                                                                                                                                       | Description                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `break_policy_uuid`                                                                                                                                                                                                            | *::String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                             | UUID of the break policy                                                                                                                                                                                                       |
| `break_policy_employees_body`                                                                                                                                                                                                  | [Models::Shared::BreakPolicyEmployeesBody](../../models/shared/breakpolicyemployeesbody.md)                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                             | N/A                                                                                                                                                                                                                            |
| `x_gusto_api_version`                                                                                                                                                                                                          | [T.nilable(Models::Operations::PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesHeaderXGustoAPIVersion)](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidassignemployeesheaderxgustoapiversion.md) | :heavy_minus_sign:                                                                                                                                                                                                             | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used.   |

### Response

**[T.nilable(Models::Operations::PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesResponse)](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidassignemployeesresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::ConflictErrorObject      | 409                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |

## put_time_tracking_break_policies_break_policy_uuid_remove_employees

Remove employees from a break policy. Employees who aren't on the policy are ignored.

Fails if an employee has recorded a break under the policy today.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="put-time_tracking-break_policies-break_policy_uuid-remove_employees" method="put" path="/v1/time_tracking/break_policies/{break_policy_uuid}/remove_employees" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.time_tracking.put_time_tracking_break_policies_break_policy_uuid_remove_employees(break_policy_uuid: '<id>', break_policy_employees_body: Models::Shared::BreakPolicyEmployeesBody.new(
  version: '56d00c178bc7393b2a206ed6a86afcb4',
  employees: []
), x_gusto_api_version: Models::Operations::PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesHeaderXGustoAPIVersion::TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

unless res.break_policy.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                      | Type                                                                                                                                                                                                                           | Required                                                                                                                                                                                                                       | Description                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `break_policy_uuid`                                                                                                                                                                                                            | *::String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                             | UUID of the break policy                                                                                                                                                                                                       |
| `break_policy_employees_body`                                                                                                                                                                                                  | [Models::Shared::BreakPolicyEmployeesBody](../../models/shared/breakpolicyemployeesbody.md)                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                             | N/A                                                                                                                                                                                                                            |
| `x_gusto_api_version`                                                                                                                                                                                                          | [T.nilable(Models::Operations::PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesHeaderXGustoAPIVersion)](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidremoveemployeesheaderxgustoapiversion.md) | :heavy_minus_sign:                                                                                                                                                                                                             | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used.   |

### Response

**[T.nilable(Models::Operations::PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesResponse)](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidremoveemployeesresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::ConflictErrorObject      | 409                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |

## get_companies_company_uuid_time_tracking_overtime_policies

Fetch all of a company's overtime policies.

scope: `overtime_policies:read`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="get-companies-company_uuid-time_tracking-overtime_policies" method="get" path="/v1/companies/{company_uuid}/time_tracking/overtime_policies" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesRequest.new(
  company_uuid: '<id>'
)
res = s.time_tracking.get_companies_company_uuid_time_tracking_overtime_policies(request: req)

unless res.overtime_policy_list.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                               | Type                                                                                                                                                                    | Required                                                                                                                                                                | Description                                                                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                                                                               | [Models::Operations::GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesRequest](../../models/operations/getcompaniescompanyuuidtimetrackingovertimepoliciesrequest.md) | :heavy_check_mark:                                                                                                                                                      | The request object to use for the request.                                                                                                                              |

### Response

**[T.nilable(Models::Operations::GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse)](../../models/operations/getcompaniescompanyuuidtimetrackingovertimepoliciesresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |

## post_companies_company_uuid_time_tracking_overtime_policies

Create an overtime policy for a company.

### Prerequisites
The company must have a pay schedule.

scope: `overtime_policies:write`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="post-companies-company_uuid-time_tracking-overtime_policies" method="post" path="/v1/companies/{company_uuid}/time_tracking/overtime_policies" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.time_tracking.post_companies_company_uuid_time_tracking_overtime_policies(company_uuid: '<id>', overtime_policy_create_body: Models::Shared::OvertimePolicyCreateBody.new(
  name: '<value>',
  weekly_overtime_hours_threshold: 137_278
), x_gusto_api_version: Models::Operations::PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesHeaderXGustoAPIVersion::TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

unless res.overtime_policy.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `company_uuid`                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                           | The UUID of the company                                                                                                                                                                                                      |
| `overtime_policy_create_body`                                                                                                                                                                                                | [Models::Shared::OvertimePolicyCreateBody](../../models/shared/overtimepolicycreatebody.md)                                                                                                                                  | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |
| `x_gusto_api_version`                                                                                                                                                                                                        | [T.nilable(Models::Operations::PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesHeaderXGustoAPIVersion)](../../models/operations/postcompaniescompanyuuidtimetrackingovertimepoliciesheaderxgustoapiversion.md)           | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |

### Response

**[T.nilable(Models::Operations::PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse)](../../models/operations/postcompaniescompanyuuidtimetrackingovertimepoliciesresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::ConflictErrorObject      | 409                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |

## get_time_tracking_overtime_policies_overtime_policy_uuid

Fetch an overtime policy.

scope: `overtime_policies:read`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="get-time_tracking-overtime_policies-overtime_policy_uuid" method="get" path="/v1/time_tracking/overtime_policies/{overtime_policy_uuid}" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.time_tracking.get_time_tracking_overtime_policies_overtime_policy_uuid(overtime_policy_uuid: '<id>', x_gusto_api_version: Models::Operations::GetTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion::TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

unless res.overtime_policy.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `overtime_policy_uuid`                                                                                                                                                                                                       | *::String*                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the overtime policy                                                                                                                                                                                                  |
| `x_gusto_api_version`                                                                                                                                                                                                        | [T.nilable(Models::Operations::GetTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion)](../../models/operations/gettimetrackingovertimepoliciesovertimepolicyuuidheaderxgustoapiversion.md)                 | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `effective_date`                                                                                                                                                                                                             | [Date](https://ruby-doc.org/stdlib-2.6.1/libdoc/date/rdoc/Date.html)                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                                           | ISO 8601 date. Returns the version of the overtime policy in effect on that date, with the employees assigned on that date. Policies created after that date are returned with their earliest version.                       |

### Response

**[T.nilable(Models::Operations::GetTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse)](../../models/operations/gettimetrackingovertimepoliciesovertimepolicyuuidresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |

## put_time_tracking_overtime_policies_overtime_policy_uuid

Update an overtime policy. Only the fields you send are changed.

scope: `overtime_policies:write`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="put-time_tracking-overtime_policies-overtime_policy_uuid" method="put" path="/v1/time_tracking/overtime_policies/{overtime_policy_uuid}" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.time_tracking.put_time_tracking_overtime_policies_overtime_policy_uuid(overtime_policy_uuid: '<id>', overtime_policy_update_body: Models::Shared::OvertimePolicyUpdateBody.new(
  version: '56d00c178bc7393b2a206ed6a86afcb4'
), x_gusto_api_version: Models::Operations::PutTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion::TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

unless res.overtime_policy.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `overtime_policy_uuid`                                                                                                                                                                                                       | *::String*                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the overtime policy                                                                                                                                                                                                  |
| `overtime_policy_update_body`                                                                                                                                                                                                | [Models::Shared::OvertimePolicyUpdateBody](../../models/shared/overtimepolicyupdatebody.md)                                                                                                                                  | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |
| `x_gusto_api_version`                                                                                                                                                                                                        | [T.nilable(Models::Operations::PutTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion)](../../models/operations/puttimetrackingovertimepoliciesovertimepolicyuuidheaderxgustoapiversion.md)                 | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |

### Response

**[T.nilable(Models::Operations::PutTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse)](../../models/operations/puttimetrackingovertimepoliciesovertimepolicyuuidresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::ConflictErrorObject      | 409                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |

## delete_time_tracking_overtime_policies_overtime_policy_uuid

Delete an overtime policy.

### Prerequisites
No employees can be assigned to the policy.

scope: `overtime_policies:write`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="delete-time_tracking-overtime_policies-overtime_policy_uuid" method="delete" path="/v1/time_tracking/overtime_policies/{overtime_policy_uuid}" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.time_tracking.delete_time_tracking_overtime_policies_overtime_policy_uuid(overtime_policy_uuid: '<id>', version: '<value>', x_gusto_api_version: Models::Operations::DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion::TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `overtime_policy_uuid`                                                                                                                                                                                                       | *::String*                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the overtime policy                                                                                                                                                                                                  |
| `version`                                                                                                                                                                                                                    | *::String*                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                           | The current version of the object. See the [versioning guide](https://docs.gusto.com/embedded-payroll/docs/idempotency) for information on how to use this field.                                                            |
| `x_gusto_api_version`                                                                                                                                                                                                        | [T.nilable(Models::Operations::DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion)](../../models/operations/deletetimetrackingovertimepoliciesovertimepolicyuuidheaderxgustoapiversion.md)           | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |

### Response

**[T.nilable(Models::Operations::DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse)](../../models/operations/deletetimetrackingovertimepoliciesovertimepolicyuuidresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::ConflictErrorObject      | 409                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |

## put_time_tracking_overtime_policies_overtime_policy_uuid_assign_employees

Assign employees to an overtime policy. Employees already on the policy who are not in the request stay assigned. To take an employee off a policy, assign them to a different policy.

scope: `overtime_policies:write`

### Example Usage

<!-- UsageSnippet language="ruby" operationID="put-time_tracking-overtime_policies-overtime_policy_uuid-assign_employees" method="put" path="/v1/time_tracking/overtime_policies/{overtime_policy_uuid}/assign_employees" -->
```ruby
require 'gusto_embedded_client_v_2026_06_15'

Models = ::GustoEmbedded::Models
s = ::GustoEmbedded::Client.new(
  security: Models::Shared::Security.new(
    company_access_auth: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.time_tracking.put_time_tracking_overtime_policies_overtime_policy_uuid_assign_employees(overtime_policy_uuid: '<id>', overtime_policy_assign_employees_body: Models::Shared::OvertimePolicyAssignEmployeesBody.new(
  version: '56d00c178bc7393b2a206ed6a86afcb4',
  employees: []
), x_gusto_api_version: Models::Operations::PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesHeaderXGustoAPIVersion::TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

unless res.overtime_policy.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                                                                            | Type                                                                                                                                                                                                                                 | Required                                                                                                                                                                                                                             | Description                                                                                                                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `overtime_policy_uuid`                                                                                                                                                                                                               | *::String*                                                                                                                                                                                                                           | :heavy_check_mark:                                                                                                                                                                                                                   | UUID of the overtime policy                                                                                                                                                                                                          |
| `overtime_policy_assign_employees_body`                                                                                                                                                                                              | [Models::Shared::OvertimePolicyAssignEmployeesBody](../../models/shared/overtimepolicyassignemployeesbody.md)                                                                                                                        | :heavy_check_mark:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `x_gusto_api_version`                                                                                                                                                                                                                | [T.nilable(Models::Operations::PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesHeaderXGustoAPIVersion)](../../models/operations/puttimetrackingovertimepoliciesovertimepolicyuuidassignemployeesheaderxgu_b6c742.md) | :heavy_minus_sign:                                                                                                                                                                                                                   | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used.         |

### Response

**[T.nilable(Models::Operations::PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesResponse)](../../models/operations/puttimetrackingovertimepoliciesovertimepolicyuuidassignemployeesresponse.md)**

### Errors

| Error Type                               | Status Code                              | Content Type                             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Models::Errors::NotFoundErrorObject      | 404                                      | application/json                         |
| Models::Errors::ConflictErrorObject      | 409                                      | application/json                         |
| Models::Errors::UnprocessableEntityError | 422                                      | application/json                         |
| Errors::APIError                         | 4XX, 5XX                                 | \*/\*                                    |