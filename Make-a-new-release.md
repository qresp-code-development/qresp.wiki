# Make a new release 

To release a new version of Qresp please adhere to the following steps

- Checkout a new branch called `vX.Y.Z` from develop
- Update CHANGELOG.md
- Update the version number in the files
  - [`backend/setup.py`](https://github.com/qresp-code-development/qresp/blob/8dc28ecb282769ce47833d66cbe2804d55465810/backend/setup.py#L5)
  - [`frontend/package.json`](https://github.com/qresp-code-development/qresp/blob/8dc28ecb282769ce47833d66cbe2804d55465810/frontend/package.json#L3)
- Send a pull request `vX.Y.Z` -> `develop`
- Send a pull request `develop` -> `master`
- Create a new tag `vX.Y.Z`
```bash 
$ git tag v1.0.0 commit-hash
$ git push --tags
```
- Create a new release on GitHub editing the notes so that they match CHANGELOG.md
<!--
- Upload the new release to [Pypi](https://pypi.org/)
```bash 
$ cd web
$ python3 setup.py sdist bdist_wheel
$ twine upload dist/*
```
- Upload the new release to [Dockerhub](https://hub.docker.com/)
```bash 
$ cd ..
$ docker-compose build
$ docker-compose up -d
$ docker ps -a
$ docker commit -m "comments" -a "AUTHOR NAMES" qresp_container_web_1 qrespcontainers/qresp:X.Y.Z
$ docker commit -m "comments" -a "AUTHOR NAMES" qresp_container_web_1 qrespcontainers/qresp:latest
$ docker login
$ docker push qrespcontainers/qresp
```
-->
- (Optionally) upload the new tar file of the new release to [Zenodo](https://zenodo.org/)
- Update the documentation `qresp.org` 
   - (if applicable) update version number in `http://qresp.org/CurationExploration.html`
   - (if applicable) update version number in `http://qresp.org/Download.html`