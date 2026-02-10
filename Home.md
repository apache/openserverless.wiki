# Welcome to the openserverless wiki!

# Current

```
curl -sL n7s.co/get-ops | bash
powershell -e" irm n7s.co/get-ops-exe | iex"
```

installs ops binary



# Goal for the release

```
git clone https://github.com/apache/openserverless --recurse-submodules
cd openserverless
task build # build ops and images
./ops setup mini
```



That's it

TODO LIST for Release

- [ ] fix openserverless-cli to embed the task (avoiding it download tasks from internet)
- [ ] rebuild the runtimes locally (done by Bruno) on Docker
- [ ] rebuild invoker and controller locally (done by FranzTT) Docker
- [ ] export images
- [ ] a build script to compile everything

