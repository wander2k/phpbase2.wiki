The following instruction works on ubuntu16.04(via virtual box)

0. Preparation

a. Install docker
https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/

b. Pull source.
git pull https://github.com/wander2k/phpbase2.git

1. Build and start containers

# Go to {path_to_project}
bin/start.sh
bin/init_db_test.sh

2. Init php library and run Acceptance tests / Unit tests
bin/run_webapp_test.sh

Other tips
* {url} - docker machine's ip or url
  {port} - created automatically by docker. Use [docker-compose ps] to check it.
1. access webapp

http://{url}:{port}/src/MysqlConnSample.php

2. access phpMyAdmin

http://{url}:{port}

3. Can use VNC to access {url}
