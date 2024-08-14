{%- set release_url = repo_url + '/releases/download/v' + version %}
{%- set package = 'duplocloud_client-' + version + '.tar.gz' %}
PIP PyPi: 
[duplocloud-client](https://pypi.org/project/duplocloud-client/{{ version }}/)
```sh
pip install duplocloud-client=={{ version }}
```

PIP Sdist:
The dowload below named `{{ package }}` is the sdist of the package. 
```sh
pip install {{ release_url }}/{{ package }}
```

PIP From Source:  
Install directly from the version tag on GitHub. 
```sh
pip install git+{{ repo_url }}.git@v{{ version }}
```

Dockerhub:  
[duplocloud/duploctl:v{{ version }}](https://hub.docker.com/r/duplocloud/duploctl)
```sh
docker pull duplocloud/duploctl:v{{ version }}
```

Install CLI to Path Linux:
```sh
curl -s -L {{ release_url }}/duploctl-{{ version }}-linux-amd64.tar.gz | tar xvz - -C /usr/local/bin
```

Homebrew single binary:
```sh
brew install duplocloud/tap/duploctl
```

Homebrew with PIP:
```sh
brew install duplocloud/tap/duploctl --with-pip
```
