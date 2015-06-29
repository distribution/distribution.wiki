### Schedule

***
| Date | Registry  | Core Platform |
|------|-----------|---------------|
| 07/16/2015 | [v2.1 Release](https://github.com/docker/distribution/issues?utf8=%E2%9C%93&q=+milestone%3ARegistry%2F2.1+label%3Afeature+) |  |
| 07/21/2015 |  | 1.8 Code Freeze |
| 08/04/2015 | [v2.2 Release](https://github.com/docker/distribution/issues?utf8=%E2%9C%93&q=milestone%3ARegistry%2F2.2+label%3Afeature+) | 1.8 Release |

### Release Goals

***

#### Separation of engine code [#447](https://github.com/docker/distribution/issues/447)
To get the distribution related code split out of the engine, distribution will need a full client implementation which is capable of registry discovery and configuration through namespace as well as provide the necessary interface implementations for the engine.

* [ ] **P1** Docker engine code refactor to use distribution client; [ see WIP](https://github.com/dmcgowan/docker/tree/use-distribution-api)
* [ ] WIP **P2** Namespace package and tool [#344](https://github.com/docker/distribution/issues/344)
* [ ] WIP **P2** Distribution push/pull to blobstore interface
* [ ] WIP **P1** Distribution interface refactor [#193](https://github.com/docker/distribution/issues/193), [#354](https://github.com/docker/distribution/issues/354)
* [ ] **P3** Engine implementation of blobstore using existing graph
* [ ] **P3** New manifest format
* [ ] **P3** Docker V1 fallback code integrated with distribution client

#### Mirroring 
The registry should be able to operate as a pull-through mirroring cache. This means that if a pull operation cannot proceed locally due to missing content, the registry should be able to defer the request to an upstream registry.

* [ ] **P1** Support for pull-through cached mirroring [#19](https://github.com/docker/distribution/issues/19)

#### Registry 2.0 API

* [ ] **P1** Implement soft deletes of manifests and blobs through the Registry HTTP API  [#461](https://github.com/docker/distribution/issues/461)
* [ ] **P2** Add repository catalog API to Registry HTTP JSON API [#441](https://github.com/docker/distribution/issues/441), [#382](https://github.com/docker/distribution/issues/382), [#653](https://github.com/docker/distribution/issues/653)

#### Security

* [ ] **P3** TLS usage review/rehaul in the engine (enforce TLS 1.2, fix token fetch code) [#279](https://github.com/docker/distribution/issues/279)






***
* v2 natively
* peer-to-peer (aka docker-to-docker communication)
* namespaces


### Tracking

***
* [Distribution/1.8 Waffle Board](https://waffle.io/docker/distribution?label=Docker%2F1.8)