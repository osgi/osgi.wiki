# Coordinator Service Specification 1.0

To know when a task involving multiple collaborators has ended is the primary purpose of the Coordinator service specification. The Coordinator service provides a rendezvous for an initiator to create a Coordination where collaborators can decide to participate. When the Coordination has ended, all participants are informed.

This Coordinator service provides an explicit Coordination model, the Coordination is explicitly passed as a parameter, and an implicit model where the Coordination is associated with the current thread. Implicit Coordinations can be nested.

* [Release Record](https://projects.eclipse.org/projects/technology.osgi/releases/1.0-coordinator-service)

* [Specification Document (Compendium Release 8 PDF)](https://github.com/osgi/materials/raw/db0b87d4164841a8bd82ebbdf880621a20f3bf48/Compendium%20Release%208/osgi.cmpn-8.0.0.pdf)

* [Specification Document (Compendium Release 8 HTML zip)](https://github.com/osgi/materials/raw/db0b87d4164841a8bd82ebbdf880621a20f3bf48/Compendium%20Release%208/osgi.cmpn-8.0.0-html.zip)

* [TCK](https://github.com/osgi/materials/raw/db0b87d4164841a8bd82ebbdf880621a20f3bf48/Compendium%20Release%208/repo/org/osgi/osgi.tck.cmpn/8.0.0/osgi.tck.cmpn-8.0.0.jar)

* API
  * [org.osgi:org.osgi.service.coordinator:1.0.2](https://github.com/osgi/materials/raw/db0b87d4164841a8bd82ebbdf880621a20f3bf48/Compendium%20Release%208/repo/org/osgi/org.osgi.service.coordinator/1.0.2/org.osgi.service.coordinator-1.0.2.jar)

## Compatible Implementations

* Eclipse Equinox Coordinator 1.3.500
  * [org.eclipse.platform:org.eclipse.equinox.coordinator:1.3.500](https://search.maven.org/remotecontent?filepath=org/eclipse/platform/org.eclipse.equinox.coordinator/1.3.500/org.eclipse.equinox.coordinator-1.3.500.jar)


# Ballots

## Plan Review

This Specification's Plan Review was covered by the [Compendium Release 8 Release Plan Review](https://github.com/osgi/osgi/wiki/Release-Plan:-Compendium-R8#release-plan-review-ballot).

## Release Review

The Specification Committee Ballot is to be called.