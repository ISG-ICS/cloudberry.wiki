# [Cloudberry's Homepage](http://cloudberry.ics.uci.edu/)

The Cloudberry's homepage contains administrative contents such as documentations and publications. Any developers are welcome to change it if necessary.

1. On your local master, make changes to related assets that are located in the `/docs` folder. 
    * `quick-start.md` is for the [QUICK START](http://cloudberry.ics.uci.edu/quick-start/) page
    * `documentation.md` is for the [DOCUMENTATION](http://cloudberry.ics.uci.edu/documentation/) page
    * `pubs.md` is for the [PUBS](http://cloudberry.ics.uci.edu/pubs/) page


2. You can preview the updated homepage in your localhost by running `run.sh` in the same folder. This step assumes you have installed [Docker](https://www.docker.com/community-edition). 
    * `run.sh` will create a docker container to serve the homepage. If you can't close the container in [Kitematic](https://kitematic.com/) after you are done, use the `docker stop` command to stop it.

3. Submit a PR after you are done.