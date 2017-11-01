The image is in `parsplice-popper` in the experiment folder.

```
docker run --name parsplice-dev  -d -it -v `pwd`:/parsplice --entrypoint=/bin/bash registry.gitlab.com/mikesevilla3/parsplice:nanoparticle-nospawn
docker exec -it parsplice-dev /bin/bash
mkdir -p /parsplice/build && cd /parsplice/build && ../tools/cmake.sh && make -j24
```