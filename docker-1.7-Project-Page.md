### Schedule

***
| Date | Item |
|--------|----|
| 05/26/2015 | Code Freeze; first Release Candidate |
| 06/16/2015 | Release |


### Release Goals

***

#### separation of engine code #447

* [ ] Namespace Specification #303
* [ ] Namespace package and tool #344
* [ ] Distribution interface refactor #193
* [ ] Registry client using distribution interface #387
* [ ] Distribution client package (provides interface on top of registry client and namespace)
* [ ] Docker engine code refactor to use distribution client (see https://github.com/dmcgowan/docker/tree/use-distribution-api for WIP)
* [ ] Docker V1 fallback code integrated with distribution client
* **P2** engine blob store 
* **P2** new manifest format

#### mirroring
* **P1** mirroring [#19](https://github.com/docker/distribution/issues/19)

#### Security

* **P3** TLS usage review/rehaul in the engine (enforce TLS 1.2, fix token fetch code) 

### Sprint Goals

***
#### Sprint 14 
_(13 Apr 2015 - 24 Apr 2015)_

* Distribution interface refactoring plan [#354](https://github.com/docker/distribution/issues/354)
* Mirroring [#19](https://github.com/docker/distribution/issues/19)
* Separation of Engine Code:
  * _Registry Client Design and Implementation Plan for the Engine_
* Documentation: landing page

#### Sprint 15 
_(27 Apr 2015 - 8 May 2015)_

1. **Separation of Engine Code** [#185](https://github.com/docker/distribution/issues/185)
  * Devise interfaces [#354](https://github.com/docker/distribution/issues/354)
  * Agree on the concepts of [#193](https://github.com/docker/distribution/issues/193)
2. **Mirroring** [#19](https://github.com/docker/distribution/issues/19)
  * Registry v2 Mirror Proposal [#459](https://github.com/docker/distribution/issues/459)
  


### Tracking

***
* [Docker/1.7 Milestone](https://github.com/docker/distribution/labels/docker%2F1.7)
* [Docker/1.7 Waffle Board](https://waffle.io/docker/distribution?label=Docker%2F1.7)