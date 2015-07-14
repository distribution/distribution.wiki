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
_Relates to ROADMAP.md goal: "Replace the existing push and pull code in the docker engine with the distribution package"_

To get the distribution related code split out of the engine, distribution will need a full client implementation which is capable of registry discovery and configuration through namespace as well as provide the necessary interface implementations for the engine. 

* [ ] WIP **P1** Distribution interface refactor [#193](https://github.com/docker/distribution/issues/193), [#354](https://github.com/docker/distribution/issues/354)


#### Notable Registry v2.1 Features
_Relates to ROADMAP.md goal: "Unlock new distribution models"_ 

* [ ] **P1** Support for pull-through cached mirroring [#19](https://github.com/docker/distribution/issues/19)
* [ ] **P1** Implement soft deletes of manifests and blobs through the Registry HTTP API  [#461](https://github.com/docker/distribution/issues/461)
* [ ] **P1** Add repository catalog API to Registry HTTP JSON API [#441](https://github.com/docker/distribution/issues/441), [#382](https://github.com/docker/distribution/issues/382), [#653](https://github.com/docker/distribution/issues/653)

### Sprint Goals

***
#### Sprint 20 
_(13 Jul 2015 - 24 Jul 2015)_



### Tracking

***
* [Distribution/1.8 Waffle Board](https://waffle.io/docker/distribution?label=Docker%2F1.8)