# Yandex Monium API v4

Yandex Monium provides a gRPC API for automating monitoring tasks. For example, you can create an alert, check its status, or update a dashboard.

This repository contains the `.proto` files for API v4. Use them to generate a client in your preferred language or look up the request and response fields for each method.

## Service reference

Select a service name to open its `.proto` file. The `service` block lists the methods. The corresponding `message` definitions describe the request and response fields. All services belong to the `monium.api.v4` package.

### Alerts and service level objectives

| Service | What you can do |
| --- | --- |
| [AlertService](v4/alerting/alert/alert_service.proto) | Create and edit alerts, check sub-alert states, and view notification delivery statistics. |
| [AlertEvaluationService](v4/alerting/alert_evaluation/alert_evaluation_service.proto) | Evaluate a saved alert or test a new configuration without sending notifications or saving changes. |
| [MuteService](v4/alerting/mute/mute_service.proto) | Temporarily silence notifications that match specific conditions. Alerts continue to run. |
| [SloService](v4/alerting/slo/slo_service.proto) | Define service level objectives (SLOs), check their status, and review their evaluation history. |

### Visualization

| Service | What you can do |
| --- | --- |
| [DashboardService](v4/dashboard/dashboard_service.proto) | Manage dashboards, widgets, parameters, and labels. |
| [NotebookService](v4/notebook/notebook_service.proto) | Create and edit notebooks with markup and time range settings. |
| [ContextLinkService](v4/context_link/context_link_service.proto) | Configure links from charts and preview the links users will see for a given set of labels and time range. |

### Logs

| Service | What you can do |
| --- | --- |
| [LogsSearchService](v4/logs/logs_search/logs_search_service.proto) | Find log entries that match one or more selectors within a specified time range. |

### Compatibility

Services marked with the [`service_experimental` annotation](annotations/experimental.proto) may change in ways that break backward compatibility.

<a id="schemas"></a>
## Explore the schemas locally

Install Git, [protoc](https://protobuf.dev/installation/), and [grpcurl](https://github.com/fullstorydev/grpcurl#installation). Run the commands in Bash. To parse the schemas, you'll also need the Google APIs and Protovalidate definitions.

```bash
git clone https://github.com/monium-platform/api.git
cd api
git clone --depth 1 https://github.com/googleapis/googleapis.git ../googleapis
git clone --depth 1 --branch v1.0.0 https://github.com/bufbuild/protovalidate.git ../protovalidate
```

From the root of the `api` repository, build `../monium.protoset` from all published schemas and list the services. Rebuild the descriptor set whenever you update the schemas.

```bash
set -e
protos=()
while IFS= read -r -d '' proto; do
  protos+=("$proto")
done < <(find v4 annotations -type f -name '*.proto' -print0)

protoc -I . \
  -I ../googleapis \
  -I ../protovalidate/proto/protovalidate \
  --include_imports \
  --descriptor_set_out=../monium.protoset \
  "${protos[@]}"

grpcurl -protoset ../monium.protoset list
```

Use `list` with a fully qualified service name to see its methods. Use `describe` to inspect a method signature or the fields of a message. Both commands work offline without an IAM token.

```bash
grpcurl -protoset ../monium.protoset list monium.api.v4.SloService
grpcurl -protoset ../monium.protoset describe monium.api.v4.LogsSearchService.SearchLogs
grpcurl -protoset ../monium.protoset describe monium.api.v4.SearchLogsRequest
```

For example, `SearchLogsRequest` includes the start of the time range (`startTime`) and excludes the end (`endTime`). A log entry matches if it satisfies any selector in `queries`. This request searches five minutes of logs for the `checkout` service:

```json
{
  "startTime": "2026-12-01T10:00:00Z",
  "endTime": "2026-12-01T10:05:00Z",
  "queries": ["{project=\"demo\", service=\"checkout\"}"],
  "pageSize": 10
}
```

<a id="cloud"></a>
## Connect to Yandex Cloud

The following examples use `grpcurl` to send gRPC requests over TLS.

[Build the descriptor set](#schemas) and stay in the `api` directory. Install [jq](https://jqlang.org/download/) and the [Yandex Cloud CLI](https://yandex.cloud/en/docs/cli/quickstart). Configure your `yc` profile for your region and check your [access permissions](https://yandex.cloud/en/docs/monium/security/).

Run the command for your project's region to set the gRPC endpoint.

| Region | Command |
| --- | --- |
| Russia | `export MONIUM_ENDPOINT='api.monium.yandex.cloud:443'` |
| Kazakhstan | `export MONIUM_ENDPOINT='api.monium.yacloudkz.tech:443'` |

Set the Monium project ID. Use `folder__<folder_id>` for a folder project or `cloud__<cloud_id>` for a cloud project. For a standalone project, use its full ID.

```bash
export PROJECT_ID='folder__<folder_id>'
export IAM_TOKEN="$(yc iam create-token)"
```

The Bash function below takes a method name and reads JSON from standard input. It sends your [IAM token](https://yandex.cloud/en/docs/iam/concepts/authorization/iam-token) in the `Authorization` header and loads the schemas from the local descriptor set.

```bash
monium() {
  grpcurl -protoset ../monium.protoset -expand-headers -H 'Authorization: Bearer ${IAM_TOKEN}' \
    -d @ "$MONIUM_ENDPOINT" "monium.api.v4.$1"
}
```

### List alerts

The `monium.alerts.viewer` role lets you list alerts and view their settings.

```bash
jq -n --arg project "$PROJECT_ID" '{projectId: $project, pageSize: 10}' |
  monium AlertService/ListAlerts
```

The `alerts` array contains the alerts on the current page. To get the settings for a specific alert, copy its `id` from the response.

```bash
ALERT_ID='<alert_id>'
jq -n --arg project "$PROJECT_ID" --arg id "$ALERT_ID" '{projectId: $project, id: $id}' |
  monium AlertService/GetAlert
```

### List dashboards

The `monium.dashboards.viewer` role lets you view dashboards.

```bash
jq -n --arg project "$PROJECT_ID" '{projectId: $project, pageSize: 10}' |
  monium DashboardService/ListDashboards
```

Find the dashboard you want in the `dashboards` array and copy its `id`.

### Get the next page of results

The same role lets you read all pages of the list.

For both lists, pass the response's `nextPageToken` as `pageToken` in the next request to the same method. Keep the project and filters unchanged. You can change the page size. An empty or missing `nextPageToken` indicates the last page.

```bash
PAGE_TOKEN='<nextPageToken from ListDashboards>'
jq -n --arg project "$PROJECT_ID" --arg token "$PAGE_TOKEN" \
  '{projectId: $project, pageSize: 10, pageToken: $token}' |
  monium DashboardService/ListDashboards
```

### Update only the dashboard description

The `monium.dashboards.editor` role lets you read the dashboard and edit its description.

First, retrieve the dashboard. Review its current description and copy the `etag` from the response. The service uses it to check the dashboard version when you save your changes.

```bash
DASHBOARD_ID='<dashboard_id>'
jq -n --arg project "$PROJECT_ID" --arg id "$DASHBOARD_ID" '{projectId: $project, id: $id}' |
  monium DashboardService/GetDashboard
```

The next command **modifies the dashboard**. Set the new description and pass the exact `etag` you received. The `updateMask` limits the change to the `description` field. If you omit the mask, `UpdateDashboard` replaces all editable fields, including widgets and labels.

```bash
ETAG='<etag from GetDashboard>'
DESCRIPTION='API latency and error rate'
jq -n --arg project "$PROJECT_ID" --arg id "$DASHBOARD_ID" \
  --arg etag "$ETAG" --arg description "$DESCRIPTION" \
  '{dashboard: {projectId: $project, id: $id, etag: $etag, description: $description},
    updateMask: {paths: ["description"]}}' |
  monium DashboardService/UpdateDashboard
```

On success, the service returns the updated dashboard. If someone changed the dashboard in the meantime, the service returns `ABORTED`. Call `GetDashboard` again, compare the descriptions, and incorporate any changes before retrying with the new `etag`.

### Troubleshooting

| gRPC code | What to check |
| --- | --- |
| `UNAUTHENTICATED` | Check your `yc` profile and run `export IAM_TOKEN="$(yc iam create-token)"` to get a new IAM token. |
| `PERMISSION_DENIED` | Make sure the user or service account has the required role in the selected project. |
| `NOT_FOUND` | Check the region, project ID, and resource `id`. |
| `INVALID_ARGUMENT` | Read the error message and compare your request fields with the method definition in the `.proto` file. |

## License

[Apache License 2.0](LICENSE)
