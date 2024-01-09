[Triage docs]: https://github.com/opendatahub-io/odh-dashboard/blob/main/docs/process-definition/triage.md
[Dev issues]: https://github.com/orgs/opendatahub-io/projects/24/views/1
[opendatahub-community general issues]: https://github.com/opendatahub-io/opendatahub-community/issues?q=is%3Aissue+is%3Aopen+-label%3Atracker+
[untriaged label]: https://github.com/opendatahub-io/odh-dashboard/issues?q=is%3Aissue+label%3Auntriaged
[log upstream]: https://github.com/opendatahub-io/odh-dashboard/issues/new/choose

<!-- is:issue is:open -label:"feature/adminui",(other labels)  -->
<!-- To update, copy all labels and wrap in quotes and prefix with "-label:" -->
[feature label]: https://github.com/opendatahub-io/odh-dashboard/issues?q=is%3Aissue+is%3Aopen+-label%3A%22feature%2Fadminui%22%2C%22feature%2Fcnbi%22%2C%22feature%2Fbyon%22%2C%22feature%2Fdistributed-workloads%22%2C%22feature%2Fhabana%22%2C%22feature%2Fmodel-serving%22%2C%22feature%2Fdep-detection%22%2C%22feature%2Fstorage-classes%22%2C%22feature%2Fmodel-registry%22%2C%22feature%2Fexplainability%22%2C%22feature%2Fnotebook-controller%22%2C%22feature%2Fds-pipelines%22%2C%22feature%2Fds-projects%22%2C%22feature%2Fns-migration%22%2C%22feature%2Faccelerator-support%22%2C%22feature%2Foperator-rework%22%2C%22feature%2Fedge%22%2C%22feature%2Fossm%22%2C%22feature%2Ffoundational-models%22%2C%22feature%2Ffeature-store%22%2C%22infrastructure%22%2C+

# Triage

This is just the triage steps. Please see the [Triage docs] for more information on the state of triaging.

## Triage Steps

> New objective: Continue to triage & cleanup backlog

1. Review [ODH below](#ODH) **only for new tickets**
2. Review [RHOAI Dashboard Triage](https://issues.redhat.com/secure/Dashboard.jspa?selectPageId=12358004) - the goal is to empty all filters
    * General triage tips:
        * Is the ticket understandable? If yes, move out of `New` and into `Backlog`
            * If not, mark as `needs-info` and tag people (reporter? team lead? etc) with questions
            * If needs ux, add a label `needs-ux` (TBD if this changes)
       * Priority (validate and add if not there)
       * Severity (validate and add if not there)
       * Are components properly set? (overlapping product needs)
       * Is the team properly set? Dashboard if us, another component team if them...
    * Dashboard: Left side
        * `RHOAI Dashboard Triage Gaps`
            * **Goal:** cleanup the gaps in tickets and make sure they are logged properly
            * Fix general triage
        * `RHOAI No Team - Dashboard + Others`
            * **Goal:** Cleanup any 2+ component based tickets to make sure it's assigned to a team
            * Fix by adding a team to the ticket
    * Dashboard: Right side
        * `RHOAI Dashboard Untriaged (but assigned)`
            * **Goal:** Make sure tickets are properly triaged if they are assigned
            * Fix by either removing the assignee and it will fall back into the triage bucket or finalize the general triage
        * `RHOAI Dashboard Untriaged`
            * **Goal:** General backlog grooming, reduce as we triage
            * Fix by doing general triage
4. Review [ODH Backlog](https://github.com/opendatahub-io/odh-dashboard/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc)
    * Keep? Assign someone to move issue over to RHOAIENG & close in GitHub
    * Outdated? Close issue with comment on why

### ODH

1. Locate all the `Untriaged` issues in the first column of the [Dev Issues] tab, for each issue, do the following items in order:
   * Determine the future it belongs to
     * Mark with as many `feature/*` labels as needed
     * If no feature, set to `infrastructure`
   * Does the ticket have a valid priority?
     * Priorities options
         * `priority/blocker` - This is a critical flow, the next release cannot go out without this fixed
         * `priority/high` - This is highly important, let us fix this asap; it either is a critical break or a highly undesired flow
         * `priority/normal` - Standard issue priority, we'll get to it asap
         * `priority/low` - Not something we should prioritize, might get done if someone has a break in the flow
     * If not, add `priorty/normal` or a more specific priority
     * If yes, is this the right priority for the issue?
   * Do we have enough to understand the goal of the ticket?
     * No?
       * Request more from the Author - add `needs-info` label
       * Set to `Dev To Do` & **move on to the next issue**
   * Does it have a clear UX solution?
     * No?
       * Set to `UX Backlog`
       * Add a comment why we need the UX assistance
     * Yes: Set to `Dev To Do`
2. Check on the [opendatahub-community general issues]
   * Only look at issues after `#142`
   * We are looking for anything Dashboard related
     * Move to Dashboard repo if we find one & repeat steps from no1
3. Make sure everything has a [feature label]
4. Make sure nothing has [untriaged label]
   * Make sure we have triaged the ticket properly, run through no1 steps again for each issue
