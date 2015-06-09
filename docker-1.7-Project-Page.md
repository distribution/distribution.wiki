### Schedule

***
* 05/26/2015 - Code Freeze
* 06/16/2015 - Release

### Release Goals

***

#### Separation of engine code [#447](https://github.com/docker/distribution/issues/447)
To get the distribution related code split out of the engine, distribution will need a full client implementation which is capable of registry discovery and configuration through namespace as well as provide the necessary interface implementations for the engine.

* [X] **P1** Registry client using distribution interface [#387](https://github.com/docker/distribution/issues/387)
* [ ] F **P1** Docker engine code refactor to use distribution client; [ see WIP](https://github.com/dmcgowan/docker/tree/use-distribution-api)

* [X] **P2** Namespace Specification [#303](https://github.com/docker/distribution/issues/303)
* [X] **P2** Distribution client package (provides interface on top of registry client and namespace)


#### Mirroring 
The registry should be able to operate as a pull-through mirroring cache. This means that if a pull operation cannot proceed locally due to missing content, the registry should be able to defer the request to an upstream registry.
* [X] **P1** Add mirror support to Engine [#84](https://github.com/docker/distribution/issues/84)
* [X] **P1** Registry v2 Mirror Proposal [#459](https://github.com/docker/distribution/issues/459)
* [ ] **P1** Support for pull-through cached mirroring [#19](https://github.com/docker/distribution/issues/19)

#### Registry 2.0 API

* [ ] WIP **P2** Implement soft deletes of manifests and blobs through the Registry HTTP API  [#461](https://github.com/docker/distribution/issues/461)

### Sprint Goals

***

#### Sprint 17 
_(26 May 2015 - 5 Jun 2015)_

1. **Separation of Engine Code** 
  * Devise interfaces
  * Preliminary work on separation of v2 code
  * Evaluate v1 code future
  * Agree on the concepts of [#193](https://github.com/docker/distribution/issues/193)
2. **Mirroring** 
  * Mirror Proposal [#459](https://github.com/docker/distribution/issues/459)

#### Sprint 18 
_(8 Jun 2015 - 19 Jun 2015)_

1. **Mirroring implementation**
  * https://github.com/docker/distribution/pull/610

2. **Separation of engine code continued**
 * v1 deprecation plan
 * engine refactor discussion with engine team
 * container format brainstorming
 * manifest evolutions

### Tracking

***
* [Docker/1.7 Milestone](https://github.com/docker/distribution/labels/docker%2F1.7)
* [Docker/1.7 Waffle Board](https://waffle.io/docker/distribution?label=Docker%2F1.7)