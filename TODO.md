# TODO

GET LRRR-CONTROL-2 OFF THE DAMN DESK and give it a better name dammit

Finish porting
- [x] port keel into helmrelease
- [x] port cpng into helmrelease
- [x] port reloader into helmrelease
- [x] port tailscale into helmrelease

Deploy existing apps
- [x] deploy smallsites with flux
- [x] deploy pkdn with flux
- [ ] deploy vmsave with flux

Migrate back from nimbus/lrrr-docker
- [ ] deploy traefik
- [ ] deploy jellyfin with flux onto hypnotoad
- [ ] maybe deploy rest of non-critical apps back into omicron. critical apps stay on lrrr-docker (for now) but probably won't be on omicron.

Upgrades
- [ ] Talos 1.10.4 -> 1.11.1
- [ ] Kubernetes 1.33.2 -> 1.34.1
