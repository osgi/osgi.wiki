# Meeting notes from Karlsruhe

## Build updates

Discussing how the build should work for us

### Versioning

There are four relevant versions:

* API
* Specification
* TCK 
* Impl

**N.B. Self implemented API (e.g. Promises, Converter) use the API version for the impl)**

Decisions: 
1. The API and specification specifications *must always* be the same and change as follows:
  * Major version - Never changes. Breaking changes are a new specification (see Jakarta Servlet, Jakarta Rest...) with the next major version number.
  * Minor version - Changes whenever the API changes, or when the specification adds a new feature.
  * Micro version - Clarifying Java Doc/Specification that makes *no* change to expected behaviour, bug fixes for self-implemented API
2. The TCK implementation *must* share the same Major/Minor version as the API and specification. Micro updates occur to fix bugs in the TCK which aren't specification changes.
3. The implementation version is totally independent of the specification and determined by the implementor. 

Note that the above decisions require that the TCK can be released independently, and that the API/spec must always be released together. Frequently the three parts will need to be released together (for example a new minor version).


### Artifact naming

The TCK should use a different group id from the API.

API -> `org.osgi`

TCK -> `org.osgi.tck`


### Testing the tests

We have *one* implementation running against the TCK as part of the build. This proves that the tests can run and pass. It is not intended to mark that implementation as preferred or better, just to test the tests.

Every implementation is recommended to run the TCK as part of their own testing.

### Overall build

The individual specifications must be *independently* releasable, however the overall specification published externally must include all chapters. This is because each chapter may link to other chapters.

### Deployment

1. Artifacts *must* end up in Maven Central
2. Sources must use the normal Maven artifact layout (sources in `sources` classifier, not OSGI-OPT)


### Release process

Micro changes do not require approval from the steering committee (although lazy consensus is recommended)
All other releases require approval from the steering committee.


## OSGi Technology

All OSGi technology projects are now under https://github.com/eclipse-osgi-technology/

### Namespacing for future projects

All group ids must be of the form `org.eclipse.osgi-technology.*`

* Compendium Specification implementations use `service.xxx` where the `xxx` is the specification slug
* Framework implementation(s) use `framework.xxx`
* Tooling use `tools.*`

Examples: `org.eclipse.osgi-technology.service.jakartars`, `org.eclipse.osgi-technology.service.featurelauncher`

Artifact ids *should* be short and meaningful

For example: `parent`, `server`, `jetty.connector`

Symbolic names *should be* `${groupId}.${artifactId}` but *must be* `${groupId}.*`

Jar names *must be* `<symbolic name><version...>.jar` according to the "normal" maven naming rules for GAV. This can be achieved by setting the project final name.

Package names *should be* `org.eclipse.osgitech.xxx` where `xxx` matches the group id discriminator, or sub-packages of this.

For example: `org.eclipse.osgitech.service.jakartars.jetty` `org.eclipse.osgitech.service.featurelauncher.launcher`

### OSGi Test

This should be "given" to the specification project. It's a hard dependency of all the TCKs and we wish to avoid a dependency from `org.osgi` on `org.eclipse.osgi-technology`. The OSGi Test project will still be managed as an externally available resource.

### Jakarta REST

This project has been moved already.

Move the `groupId` to `org.eclipse.osgi-technology.service.jakartars`. Set up the relocation in Maven as in

<img src="https://github.com/user-attachments/assets/fcd747ba-fc9f-4571-bd16-b416ecf80ad4" width="400"/>


## Specification status


| Title | Spec | TCK | Impl |
|-------|------|-----|------|
| Jakarta Persistence | DIM | DIM | DIM |
| Transaction Control | ? | ? | ? |
| Typed Events | Kentyou 95% | Aicas ? | Kentyou 95% |
| Feature Launcher | Kentyou 95% | DIM ? | Kentyou 70% |
| XML Web Services | Christoph Läubrich ? | Kentyou 0% | Stefan Bischof ? |
| Web Sockets |  Christoph Läubrich ? | ? | Stefan Bischof ? |
| Resource Enforcement |  |  |  |
