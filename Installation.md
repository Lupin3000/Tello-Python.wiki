# macOS

**user**

```shell
# clone repository
$ git clone https://github.com/Lupin3000/Tello-Python.git

# change into cloned root directory
$ cd Tello-Python/

# create Python virtualenv (optional but recommended)
$ python3 -m venv venv

# activate Python virtualenv
$ source venv/bin/activate

# update pip (optional)
(venv) $ pip3 install -U pip

# install required dependencies
(venv) $ pip3 install -r macos-requirements.txt

# show packages (optional)
(venv) $ pip3 freeze
```

# Debian 12

**root**

```shell
# update packages (optional)
$ apt update && apt upgrade -y

# install required packages
$ apt install -y apt install python3-venv python3-pip libgl1

# provide user permissions to /dev/input/*
$ usermod -aG input [USERNAME]
```

**user**

```shell
# clone repository
$ git clone https://github.com/Lupin3000/Tello-Python.git

# change into cloned root directory
$ cd Tello-Python/

# create Python virtualenv (optional but recommended)
$ python3 -m venv venv

# activate Python virtualenv
$ source venv/bin/activate

# update pip (optional)
(venv) $ pip3 install -U pip

# install required dependencies
(venv) $ pip3 install -r linux-requirements.txt

# show packages (optional)
(venv) $ pip3 freeze
```

# unihiker

**root**

```shell
# update packages (optional)
$ apt update && apt upgrade -y

# install required packages
$ apt install -y apt install python3-venv

# clone repository
$ git clone https://github.com/Lupin3000/Tello-Python.git

# change into cloned root directory
$ cd Tello-Python/

# create Python virtualenv (optional but recommended)
$ python3 -m venv venv

# activate Python virtualenv
$ source venv/bin/activate

# update pip (optional)
(venv) $ pip3 install -U pip

# install required dependencies
(venv) $ pip3 install -r unihiker-requirements.txt

# show packages (optional)
(venv) $ pip3 freeze
```
