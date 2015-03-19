### Schedule

***
| Date | Item |
|--------|----|
| 03/22/2015 | Code Freeze; first Release Candidate |
| 04/07/2015 | Release |

### Tracking

***
* [Docker/1.6 Waffle Board](https://waffle.io/docker/distribution?label=Docker%2F1.6)

### Release Goals

***

- registry 2.0 is officially released and is replacing python-registry officially 
- tarsum is removed in favor of sha256 (#252)
- support for image manifest digests (#46)

Dependencies:
- docker-engine communicates with the hub using v2 (#253)
- the hub is upgraded to registry 2.0 (#203)

***