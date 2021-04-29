# 2021-05-12 Call

Attendees:

# 2021-04-28 Call

Attendees:
BJ Hargrave,
Tom Watson,
Todor Boev,
Mark Hoffmann,
Karl Pauls,
David Bosschaert,
Ray Augé,
James Hunt

BJ mentions that Tim Ward is now a committer, as can be seen here: https://projects.eclipse.org/projects/technology.osgi/who

Mark mentions that Stefan Bischof is willing to help with the TCK for the Features Spec. As Stefan is not (yet) a committer, BJ assigned the TCK issue (https://github.com/osgi/osgi/issues/188) to Mark. Stefan can contribute in the usual OpenSource way by filing PRs and issues.

Discussion about how often we can do releases of Technology projects. The Features spec will likely be a technology project and so is the Converter. 
There are 2 converter implementations that stem from the same origin, the Felix one and the OSGi one. As they were originally the same codebase it's a problem to keep them in sync. It would be nice if we could collapse them to a single project again.
Question is: how often can we release technology projects?
BJ says:
* If the release is a bugfix (i.e. a micro version update) then a lightweight release process can be used. 
* If the release is a change to the API the spec release process must be used.

Discussion about various issues in https://github.com/osgi/osgi/issues

It looks like the Messaging spec will not yet be ready for Compendium R8, so it's taken off the plan for the moment. 

BJ is pulling together the plan for Compendium R8.

James brings up Resource Enforcement (RFP 189). It looks like this RFP has been voted on and accepted during the OSGi Alliance days. Kai Hackbarth will confirm on the issue: https://github.com/osgi/osgi/issues/194
James is planning to work on the technical design for this spec in the near future.

Meeting finished. Next meeting: Wednesday May 12th, at 1500 UTC (correct for your own timezone / daylight saving time)

* Meeting location: https://eclipse.zoom.us/j/93367977807

# 2021-04-14 Call

Attendees:
BJ Hargrave,
James Hunt,
Tim Ward,
Ray Augé,
Jürgen Albert,
Tom Watson,
Todor Boev,
David Bosschaert,
Mark Hoffmann

Discussion about planning for Compendium R8.

BJ put the Messaging work on a new design branch as per the Contribution Guidelines.

The spec that have the design phase finished need 3 issues in the github project:

* one for the spec chapter
* one for the TCK
* one for the compliant implementation. For this one the assignee is not necessarily the person doing the work but rather the person ensuring that the work is being done somewhere.

James mentions the Resource Enforcement work. It seems that the requirements for this are done, but no design has been proposed yet. James will start on the technical design for this.

Going through issues relating to Compendium R8

When will we do Compendium R8? Aim for the end of Q3, 2021.

Discussion about the Converter implementation. Currently there are 2 variants of the same implementation: one in Apache Felix and one in OSGi. As it's a util spec, OSGi directly provides the implementation. It would be good to merge these back into 1 implementation as they originate from the same codebase.
Question arises: if this component becomes part of OSGi@Eclipse, can we release it as often as we like? For example for bugfixes?
BJ will find out.

BJ created a new Core R9 project and updated the Compendium R8 project.

Next meeting: Wednesday April 28th, at 1500 UTC (correct for your own timezone / daylight saving time)

* Meeting location: https://eclipse.zoom.us/j/93367977807

# 2021-03-31 Call

Attendees:
BJ Hargrave,
Kai Hackbarth,
Tim Ward,
Ray Augé,
Jürgen Albert,
Tom Watson,
Todor Boev,
David Bosschaert

BJ goes through the specification process from the `CONTRIBUTING.md` file.

Discussion of vote rules. -1 votes must be accompanied by an explanation.

BJ goes through the project plan.
* Add Messaging

Discussing issues/bugs.

Discussion about Initial Provisioning ( [#155](https://github.com/osgi/osgi/issues/155) ). General consensus is that this spec does not need to be included in the specs going forward, unless someone requests to bring it back.

Next meeting: Wednesday April 14th, at 1500 UTC (correct for your own timezone / daylight saving time)

* Meeting location: https://eclipse.zoom.us/j/93367977807

# 2021-03-17 Call

Attendees:
BJ Hargrave,
James Hunt,
David Bosschaert,
Tom Watson,
Tim Ward,
Kai Hackbarth,
Ray Augé,
Todor Boev,
Jürgen Albert,
Karl Pauls,
Mark Hoffman

This is the first OSGi Specification Project call held at Eclipse.

BJ opens the meeting.

Question: what do we do with existing OSGi Compendium R8 specs that are in-flight?

We need to create issues for each of these specs in the project which point to where the work is going on.

Requirements, design and API will be done in a branch on the main osgi/osgi repository. 
Requirements and design will be done in Markdown or Asciidoc files on this branch. People can file PRs on these and they automatically get rendered by github.

[after meeting edit: diagrams can be included via plant uml embedding in either format, see <https://github.com/rotty3000/design/blob/rotty3000-patch-1/ditaa.md> for an example]

Action for everyone involved in an OSGi R8 compendium spec chapter:
* create a pointer issue for your spec in flight

### AOB

Tom suggests to post an agenda in advance of this meeting going forward.

Meeting finished.

Next meeting: Wednesday March 31st, at 1500 UTC (correct for your own timezone / daylight saving time)

* Meeting location: https://eclipse.zoom.us/j/93367977807