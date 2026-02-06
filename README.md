# Self Hosting Scripts

A collection of docker-compose.yml files for self hosting various applications.

## Structure
The core idea is to place `Traefik` in front of all applications, so that they can be accessed via subdomains. Each application gets its own directory with a `docker-compose.yml` file and a `README.md` file with instructions on how to set it up. This repository collects single file docker-compose.yml projects for various applications as well as a Traefik config and small dashboard service. 

## Usage


## List of applications:
- [Simle Screenshare](https://github.com/fritz3n/Screenshare)
    - A simple and self-hosted screen sharing application made by `fritz3n`. It allows you to share your screen with others without the need for any third-party services. Requires a git clone and replacing the original docker-compose.yml with the one provided in this repository.
    