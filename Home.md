How to release:

1. Install Prometheus builder utility "promu"

```bash
git clone https://github.com/prometheus/promu
cd promu && make
```

2. add ~/go/bin to your PATH
3. Clone our Prometheus fork
4. Create a Prometheus release - see https://github.com/lightbits-intel/prometheus/blob/main/RELEASE.md#1-prepare-your-release
4.1. Use git tag -a instead of git tag -s
4.2. Even better - add the alias to your ~/.gitconfig then just run git tag-release to create the tag
5. Build using `promu build` (make sure you build on the same arch as used in ECS)
6. Generate tarball using `promu tarball --prefix .tarballs`
7. Generate an access token from github settings -> developer tools -> Generate access token (select repo), export the token value in an environment variable GITHUB_TOKEN
8. Upload the release using promu release .tarballs
9. Go to the github project and click on the newly generated release, then  click the publish release button

