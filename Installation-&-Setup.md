## Installation


### Easy Install

`pip install Datasnakes-Scripts`

### Development Mode Installation
1. `git clone http://github.com/datasnakes/Datasnakes-Scripts`
2. `cd Datasnakes-Scripts`
3. `pip install -e .`

### Using a virtual environment

In development but working.  To test you'll want to create a virtual environment so that cleanup is easy.
Using _virtualenv_ with python3 insures that _python_ invokes py3.5 and _python3_ invokes py36.  Invoke python36.

```bash
$ mkdir project-directory
$ cd project-directory
$ virtualenv datasnakes-env --python=python3
$ source datasnakes-env
$ pip3 install Datasnakes-Scripts

```