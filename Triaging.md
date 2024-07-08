[Triage docs]: https://github.com/opendatahub-io/odh-dashboard/blob/main/docs/process-definition/triage.md
[Dev issues]: https://github.com/orgs/opendatahub-io/projects/24/views/1
[opendatahub-community general issues]: https://github.com/opendatahub-io/opendatahub-community/issues?q=is%3Aissue+is%3Aopen+-label%3Atracker+
[untriaged label]: https://github.com/opendatahub-io/odh-dashboard/issues?q=is%3Aissue+label%3Auntriaged
[log upstream]: https://github.com/opendatahub-io/odh-dashboard/issues/new/choose

<!-- is:issue is:open -label:"feature/adminui",(other labels)  -->
<!-- To update, copy all labels and wrap in quotes and prefix with "-label:" -->
[feature label]: https://github.com/opendatahub-io/odh-dashboard/issues?q=is%3Aissue+is%3Aopen+-label%3A%22feature%2Fadminui%22%2C%22feature%2Fcnbi%22%2C%22feature%2Fbyon%22%2C%22feature%2Fdistributed-workloads%22%2C%22feature%2Fhabana%22%2C%22feature%2Fmodel-serving%22%2C%22feature%2Fdep-detection%22%2C%22feature%2Fstorage-classes%22%2C%22feature%2Fmodel-registry%22%2C%22feature%2Fexplainability%22%2C%22feature%2Fnotebook-controller%22%2C%22feature%2Fds-pipelines%22%2C%22feature%2Fds-projects%22%2C%22feature%2Fns-migration%22%2C%22feature%2Faccelerator-support%22%2C%22feature%2Foperator-rework%22%2C%22feature%2Fedge%22%2C%22feature%2Fossm%22%2C%22feature%2Ffoundational-models%22%2C%22feature%2Ffeature-store%22%2C%22infrastructure%22%2C+

# Triage

## **This page is deprecated.** [The process is in confluence](https://spaces.redhat.com/display/RHODS/Dashboard+Triage).

Content below may be added to the confluence at some point, but currently there is no motion in those areas so it's not being performed today.

---


This is just the triage steps. Please see the [Triage docs] for more information on the state of triaging.

## Triage Steps

> New objective: Continue to triage & cleanup backlog

1. Review [ODH below](#odh-deprecated----log-in-jira) **only for new tickets**
2. **Moved and updated in [confluence](https://spaces.redhat.com/display/RHODS/Dashboard+Triage)**
3. Review [GitHub Backlog](https://github.com/opendatahub-io/odh-dashboard/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc)
    * Keep? Assign someone to move issue over to RHOAIENG 'Dashboard' component & close in GitHub
    * Outdated? Close issue with comment on why

### ODH (deprecated -- log in Jira)

1. Locate all the `Untriaged` issues in the first column of the [Dev Issues] tab, for each issue, do the following items in order:
   * Do we have enough to understand the goal of the ticket?
       * If not, ask more from the author
       * If yes, Assign someone to move issue over to RHOAIENG 'Dashboard' component & close in GitHub
2. Check on the [opendatahub-community general issues]
   * Only look at issues after `#150`
   * Do we have enough to understand the goal of the ticket?
       * If not, ask more from the author
       * If yes, Assign someone to move issue over to RHOAIENG 'Dashboard' component & close in GitHub
