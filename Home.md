**Welcome to the qresp wiki!**

To release a new version of qresp please adhere to the following steps

a) Create a new branch and send a merge request after development

b) Create a new tag and release as qresp-<version no>. For e.g qresp-1.0, qresp-1.1 etc

c) Upload to Pypi
  
  * Update version number in setup.py

  * `python3 setup.py sdist bdist_wheel`
 
  * `twine upload dist/*`

d) Upload to Dockerhub
   * `docker commit -m "comments" -a "NAME" qresp_container_web_1 qrespcontainer/qresp:<version no>`
   
   * `docker login`
   
   * `docker push qrespcontainer/qresp`

e) Upload to zenodo the tar file 


 
 
