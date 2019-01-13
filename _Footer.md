## Offload Retry 2019.01.13 bazel 0.21.0

```bash
$ sudo apt install python3-dev python3-pip
$ sudo -H pip3 install -U --user pip six numpy wheel mock
$ sudo -H pip3 install -U --user keras_applications==1.0.6 --no-deps
$ sudo -H pip3 install -U --user keras_preprocessing==1.0.5 --no-deps

$ cd ~
$ mkdir work;cd work
$ git clone -b v1.12.0 https://github.com/tensorflow/tensorflow.git
$ cd tensorflow
$ git checkout -b v1.12.0
$ ./configure
```