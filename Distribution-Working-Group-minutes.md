# 8/12

## New Members
Rob Dolin, Microsoft

## Minutes

### Cross Repository Mount
RH engineers assessing Docker client code

Possible concerns about contention on the sources files during parallel builds

Proposal expected soon

Not blocked or stalled on anything :cake:

### Multiarch

Ultimate goal for new Manifest format is to be totally generic and for MulitArch manifests to be implemented in terms thereof.  Stephen to take over generic content manifest PR (#66)

#### Label creep 

Solomon concerned about label creep.  Suggestions around standard set of labels (a la ATOM/RSS) with freeform labels allowed with a prefix, and possibly being promoted to 'official' ones and have

Solomon suggested embedding proposed manifest within old manifest then deprecate old
Current manifest treated as a tag which references images.  New clients de-reference to get new version.

#### Other stuff

UX proposal for fat manifest building needed - Herschel [sp?] to provide.

Notary will need to be happy with the registry rewriting content as in 1.9 registry will not necessarily be a trusted entity.

Total break of Manifest backward compatibility in Docker 2.0 would solve a lot of problems :smirk_cat:  Hyrbid formats come with a log of baggage, history and cruft.



