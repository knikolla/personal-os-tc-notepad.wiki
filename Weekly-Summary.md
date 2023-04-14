This is the template used for the weekly summary of the Technical Committee workings.

***

Hi all,

Here’s another edition of “What’s happening on the Technical Committee.”

Meeting
=======
The Technical Committee met on %DATE% on the {#openstack-tc channel on OFTC IRC, Zoom}.

Happenings
==========

Changes
=======
* Merged
* New Open
* Abandoned
* Open

How to contact the TC
=====================

If you would like to discuss or give feedback to TC, you can reach out to us in multiple ways:

1. Email: you can send an email with the tag [tc] on the openstack-discuss mailing list.
2. Weekly meeting: The Technical Committee conduct a weekly meeting every Thursday 16:00 UTC
3. IRC: Ping us using the 'tc-members' keyword on the #openstack-tc IRC channel on OFTC.

***

# Summary of April 14th, 2023

Hi all,

Here’s another edition of “What’s happening on the Technical Committee.”

Meeting
=======
The Technical Committee met on April 11 on the #openstack-tc channel on OFTC IRC. The next weekly meeting will happen on April 18th. For more information visit https://wiki.openstack.org/wiki/Meetings/TechnicalCommittee#Next_Meeting

Happenings
==========

Final call for Winstackers (and Windows Support)
------------------------------------------------
Cloudbase Solutions are no longer in a position to maintain support for running OpenStack on Windows and have also ceased operation of their 3rd party CI for the windows support across a number of OpenStack projects.

This is the final call for any maintainers to step forward for maintaining Winstackers if this feature is important to them in OpenStack[0][1].

[0]. https://lists.openstack.org/pipermail/openstack-discuss/2023-April/033342.html
[1]. https://lists.openstack.org/pipermail/openstack-discuss/2023-April/033273.html

Final call for Vitrage maintainers
----------------------------------
This is the final call for maintainers. If anyone is using or interested in this project, this is the right time to step up. If there is no response by the end of April 2023, we will discuss the retirement of this project.[0]

[0]. https://lists.openstack.org/pipermail/openstack-discuss/2023-April/033348.html

Patrole retirement
------------------
As notified on the mailing list yesterday[0] and by a patch proposed to the governance repo[1], the Patrole project is being retired.
The project is inactive, and there was no interest from prospective maintainers.

[0]. https://lists.openstack.org/pipermail/openstack-discuss/2023-April/033346.html
[1]. https://review.opendev.org/c/openstack/governance/+/880014

Gate status
-----------
Every week we have a look at the overall status of the "gate". In the last meeting the status was reported and not super healthy[0].

* The U-C bump broke Glance's functional test and there is a desire to put Glance's functional tests behind the U-C gate so that future breakages are caught before they happen.
* It was also reported that we were seeing some guest kernel crashes on volume tests. These may be related to nested virtualization.

[0]. https://meetings.opendev.org/meetings/tc/2023/tc.2023-04-11-17.59.log.html#l-33


Changes
=======
* Merged
  * Add ovn-bgp-agent to Neutron governed projects (project-update) | https://review.opendev.org/c/openstack/governance/+/879455
  * Add xstatic-angular-fileupload as Horizon team deliverables (project-update) | https://review.opendev.org/c/openstack/governance/+/873845
  * Retire puppet-tacker - Step 3: Retire Repository (project-update) | https://review.opendev.org/c/openstack/governance/+/875295
* New Open
  * Appoint Jerry Zhou as Sahara PTL (formal-vote) | https://review.opendev.org/c/openstack/governance/+/879847
  * Retire patrole (project-update) | https://review.opendev.org/c/openstack/governance/+/880014
  * Correct the old deprecated policies removal timeline for SLURP release (formal-vote) | https://review.opendev.org/c/openstack/governance/+/880238
  * Add missing governance-sigs repo in technical-committee-repos.yaml (project-update) | https://review.opendev.org/c/openstack/governance/+/880237
  * Retire puppet-rally - Step 3: Retire Repository (project-update) | https://review.opendev.org/c/openstack/governance/+/880018
* All Open
  * https://review.opendev.org/q/project:openstack/governance+status:open

How to contact the TC
=====================

If you would like to discuss or give feedback to TC, you can reach out to us in multiple ways:

1. Email: you can send an email with the tag [tc] on the openstack-discuss mailing list.
2. Weekly meeting: The Technical Committee conduct a weekly meeting every Thursday 16:00 UTC
3. IRC: Ping us using the 'tc-members' keyword on the #openstack-tc IRC channel on OFTC.
