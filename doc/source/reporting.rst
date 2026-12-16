.. :Copyright: 2015, OpenStack Vulnerability Management Team
.. :License: This work is licensed under a Creative Commons
             Attribution 3.0 Unported License.
             http://creativecommons.org/licenses/by/3.0/legalcode

============================================
 How to report security issues to OpenStack
============================================

If you think you've identified a vulnerability, please work with us to rectify
and disclose the issue together. We provide two ways to report issues to the
OpenStack Vulnerability Management Team depending on how sensitive the issue
is:

* Check the project's documentation to determine where it receives bug reports.
  If on https://storyboard.openstack.org/ then log in and create a new story,
  making sure to check both the **Private** and **Vulnerability or
  Security-related** checkboxes, and selecting the relevant project for the
  initial task before saving. If on https://bugs.launchpad.net/ then find the
  project there, log in click the 'Report a bug' link at the right, fill in the
  'Summary' and 'Further information' fields describing the issue, then click
  the 'This bug is a security vulnerability' checkbox near the bottom of the
  page before submitting it. This will make the bug Private and only accessible
  to the Vulnerability Management Team.

* Remember to mention the version(s) of relevant OpenStack software in which
  you encountered the bug, as well as where you obtained it and how you
  installed it.

* When possible, including a simple reproducer for your primary exploit
  scenario helps with confirming report legitimacy. Any suggested fixes, for
  example patches you may have already written to mitigate the discovered risk
  on your own production systems, may also benefit the project maintainers
  tasked with developing upstream fixes.

* If the issue is extremely sensitive or you're otherwise unable to use the
  bug tracker directly, please send an E-mail message to one or more of the
  :doc:`vmt`'s members. You're encouraged to encrypt messages to their OpenPGP
  keys.

.. note::

  All private reports of suspected vulnerabilities are embargoed for a maximum
  of 90 days. Unless unusual circumstances arise, any defect reported in
  private will be made public within 90 calendar days from when it is received,
  even if a solution has not been identified.

Vulnerabilities in Other Software
---------------------------------

In the event that a reported bug is actually a previously unknown vulnerability
in software outside OpenStack, such as in a dependency, OpenStack's
Vulnerability Management Team will make a best effort attempt to follow their
vulnerability reporting process and forward the details to that project's
security contacts or put them in touch with the original reporter. Our own
policies, such as our maximum embargo time, do not apply to these cases.

Bug Bounties
------------

OpenStack is a community-run free/libre open source project. We gladly accept
reports of suspected vulnerabilities, but we do not have any sort of bounty or
reward program.
