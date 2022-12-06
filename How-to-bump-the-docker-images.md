The docker images used to carry out the Github Actions workflows are built and deployed from the [``eos/docker.io``](https://github.com/eos/docker.io/) repository.

To update the images, proceed as follows:

  1. Modify the existing ``Dockerfile`` for each image locally, and check that the build process succeeds locally, too.

  2. Push to the ``master`` branch on ``eos/docker.io``. This triggers the workflow and build and deploys the images to Dockerhub. The new images will be tagged with the SHA1 id of the commit for which the workflow runs.

  3. Update the workflow file by replacing the previous tag with a new one. An example can be viewed here:
https://github.com/eos/eos/compare/21026e5bf9a8058f9eebfc1832903e853fc3f18e%5E...21026e5bf9a8058f9eebfc1832903e853fc3f18e

