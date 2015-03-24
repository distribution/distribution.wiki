### Schedule

***
| Date | Item |
|--------|----|
| 03/22/2015 | Code Freeze; first Release Candidate |
| 04/07/2015 | Release |

### Tracking

***
* [Docker/1.6 Label](https://github.com/docker/distribution/issues?q=label%3ADocker%2F1.6+)
* [Docker/1.6 Waffle Board](https://waffle.io/docker/distribution?label=docker%2F1.6)
* [Docker/Sprint Waffle Board](https://waffle.io/docker/distribution?label=sprint)

### Release Goals

***

+ [ ] registry 2.0 is officially released and is replacing python-registry officially [#186](https://github.com/docker/distribution/issues/186)
+ [x] tarsum is removed in favor of sha256 [#252](https://github.com/docker/distribution/issues/252)
+ [x] support for image manifest digests [#46](https://github.com/docker/distribution/issues/46)

__Dependencies:__
+ [x] docker-engine communicates with the hub using v2 [#253](https://github.com/docker/distribution/issues/253)
+ [x] the hub is upgraded to registry 2.0 [#203](https://github.com/docker/distribution/issues/203)

#### Sprint Goals

***
**Sprint 13** -- _Mar 23 - Apr 6_ 

[Docker/Sprint Waffle Board](https://waffle.io/docker/distribution?label=sprint)

* quality quality quality: fix bugs, fix bugs, enhance output, test and performance
  * [ enhancements ](https://github.com/docker/distribution/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3Asprint+label%3Aenhancement)
  * [ refactor ](https://github.com/docker/distribution/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Asprint+label%3Arefactor)
  * [ bugs ](https://github.com/docker/distribution/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Asprint+label%3Abug)
* [Release Documentation](https://github.com/docker/distribution/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3Asprint+label%3Adocumentation)
* be available for unexpected bug reports, meta requests for help, birthday triage

***