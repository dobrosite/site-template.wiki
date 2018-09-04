# Системные требования

* [Операционная система, совместимая с POSIX](https://en.wikipedia.org/wiki/POSIX#POSIX-oriented_operating_systems)
* [Git](https://git-scm.com/)
* [GNU Make](https://www.gnu.org/software/make/)

Также в большинстве случаев понадобятся:

* [Docker](https://docs.docker.com/install/) и [docker-compose](https://docs.docker.com/compose/overview/)
* [Composer](https://getcomposer.org/) (не требуется при использовании Docker)
* [npm](https://www.npmjs.com/get-npm) (не требуется при использовании Docker)

## Ubuntu

**Обратите внимание, что ниже надо подставить [последнюю версию](https://github.com/docker/compose/releases) docker-compose!**

    sudo apt-get update && sudo apt-get install -y curl git make
    sudo curl -o /usr/local/bin/docker-compose -L "https://github.com/docker/compose/releases/download/1.22.0/docker-compose-$(uname -s)-$(uname -m)"
    sudo chmod +x /usr/local/bin/docker-compose
