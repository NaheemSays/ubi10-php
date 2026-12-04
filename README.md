# Customised PHP container

Based on Red Hat's UBI10 packages, additional packages are added to provide a more complete container for deployment of Drupal apps.

Currently based on the [ubi10 php 8.3 container](https://catalog.redhat.com/en/software/containers/ubi10/php-83).

## Current modifications from upstream UBI package:

Create dockerfile to customise UBI10 image to:
- disable all enabled repositories
- enable ubi10 repositories
- install EPEL repository from rpm
- Install Centos Stream repositories from rpm
- dnf update epel* and centos* to make sure latest version of repository files are installed.
- install the following packages:
    - jq
    - composer
    - ImageMagick-libs
    - ImageMagick
    - mariadb-client-utils
    - Python and dependencies
    - Weasyprint

See Dockerfile for full list.
