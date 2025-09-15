Starting from version 1.4.0, an optional new feature dedicated to tasks' results release will be available.

By default, this feature will be __DISABLED__ and there will be no oprational difference on how the Federated Node chart works.

## How to enable it
Simply set 
```yaml
taskReview: true
```
in your values if deploying with ArgoCD, or `--set taskReview=true` if deploying it with helm CLI

## How does it work
If enabled, once the task is completed, regardless on how it gets triggered, the [automatic result](https://github.com/Aridhia-Open-Source/federated-node-task-controller/wiki/Automatic-results-delivery) delivery will be held.

### Approval
To allow a task's results to be either retrieved by the user (if not on outbound mode) or delivered to to the choosen destination (i.e. GitHub), the Federated Node administrator(s) can retrieve the results via `/tasks/<id>/results`, verified, and if deemed suitable, allowed to be released by sending a POST request to `/tasks/<id>/results/approve`.

That will mark the resutls as safe, and the normal process resumed, allow the user to retrieve them by an API call (if not on outbound mode) or delivered to to the choosen destination (i.e. GitHub).

### Blocking
There is also a counterpart for the approval, and it's mostly for auditing purposes, as non reviewing and denying the release, will not yield anything.

The endpoint to do so is POST `/tasks/<id>/results/block`