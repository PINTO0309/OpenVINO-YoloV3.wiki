## 【2019.01.13 Under construction】 Offload Retry bazel 0.17.2 ~~0.21.0~~

```bash
$ sudo apt-get install python3-dev python3-pip libc-ares-dev
$ sudo -H pip3 install -U --user pip six numpy wheel mock
$ sudo -H pip3 install -U --user keras_applications==1.0.6 --no-deps
$ sudo -H pip3 install -U --user keras_preprocessing==1.0.5 --no-deps
```

##$ cd ~  
##$ sudo apt-get install pkg-config zip g++ zlib1g-dev unzip python  
##$ wget https://github.com/bazelbuild/bazel/releases/download/0.21.0/bazel-0.21.0-installer-linux-x86_64.sh  
##$ sudo chmod +x bazel-0.21.0-installer-linux-x86_64.sh  
##$ ./bazel-0.21.0-installer-linux-x86_64.sh --user  
##$ nano ~/.bashrc  
##export PATH="$PATH:$HOME/bin"  
##$ source ~/.bashrc  

```
$ cd ~
$ mkdir work;cd work
$ git clone -b v1.12.0 https://github.com/tensorflow/tensorflow.git
$ cd tensorflow
$ git checkout -b v1.12.0
$ ./configure

Please specify the location of python. [Default is /usr/bin/python]: /usr/bin/python3


Found possible Python library paths:
  /home/xxxx/git/tensorflow/models/research/object_detection
  /opt/intel//computer_vision_sdk_2018.5.445/python/python3.5
  /usr/local/lib
  /home/xxxx/git/caffe-jacinto/python
  .
  /opt/movidius/caffe/python
  /home/xxxx/git/tensorflow/models/research
  /opt/intel//computer_vision_sdk_2018.5.445/deployment_tools/model_optimizer
  /opt/intel//computer_vision_sdk_2018.5.445/python/python3.5/ubuntu16
  /usr/lib/python3/dist-packages
  /usr/local/lib/python3.5/dist-packages
Please input the desired Python library path to use.
Default is [/home/xxxx/git/tensorflow/models/research/object_detection] /usr/local/lib/python3.5/dist-packages
Do you wish to build TensorFlow with Apache Ignite support? [Y/n]: 
Apache Ignite support will be enabled for TensorFlow.

Do you wish to build TensorFlow with XLA JIT support? [Y/n]: 
XLA JIT support will be enabled for TensorFlow.

Do you wish to build TensorFlow with OpenCL SYCL support? [y/N]: 
No OpenCL SYCL support will be enabled for TensorFlow.

Do you wish to build TensorFlow with ROCm support? [y/N]: 
No ROCm support will be enabled for TensorFlow.

Do you wish to build TensorFlow with CUDA support? [y/N]: 
No CUDA support will be enabled for TensorFlow.

Do you wish to download a fresh release of clang? (Experimental) [y/N]: 
Clang will not be downloaded.

Do you wish to build TensorFlow with MPI support? [y/N]: 
No MPI support will be enabled for TensorFlow.

Please specify optimization flags to use during compilation when bazel option "--config=opt" is specified [Default is -march=native]: 


Would you like to interactively configure ./WORKSPACE for Android builds? [y/N]: 
Not configuring the WORKSPACE for Android builds.

Preconfigured Bazel build configs. You can use any of the below by adding "--config=<>" to your build command. See tools/bazel.rc for more details.
	--config=mkl         	# Build with MKL support.
	--config=monolithic  	# Config for mostly static monolithic build.
	--config=gdr         	# Build with GDR support.
	--config=verbs       	# Build with libverbs support.
	--config=ngraph      	# Build with Intel nGraph support.
Configuration finished

$ sudo /var/lib/dpkg/info/ca-certificates-java.postinst configure
$ sudo rm -rf /home/<username>/.cache/bazel/_bazel_<username>
#$ nano tools/bazel.rc
#build --define=grpc_no_ares=true #<--- Before
#build --define=grpc_no_ares=false #<--- After

$ bazel build \
--incompatible_remove_native_http_archive=false \
--incompatible_package_name_is_a_function=false \
--config=opt \
--define=grpc_no_ares=true \
//tensorflow/tools/pip_package:build_pip_package

$ ./bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_pkg

$ sudo pip3 uninstall tensorflow-gpu tensorflow
$ sudo -H pip3 install /tmp/tensorflow_pkg/tensorflow-1.12.0-cp35-cp35m-linux_x86_64.whl
$ export TF_ROOT_DIR=/home/<username>/work/tensorflow
$ nano ~/.bashrc
source /opt/intel/computer_vision_sdk/bin/setupvars.sh #<--- Add

$ source ~/.bashrc

$ sudo nano /opt/intel/computer_vision_sdk/deployment_tools/model_optimizer/tf_call_ie_layer/build.sh

#bazel build --config=monolithic //tensorflow/cc/inference_engine_layer:libtensorflow_call_layer.so
bazel build --incompatible_remove_native_http_archive=false //tensorflow/cc/inference_engine_layer:libtensorflow_call_layer.so

### bazel 0.17.2
$ sudo -E /opt/intel/computer_vision_sdk/deployment_tools/model_optimizer/tf_call_ie_layer/build.sh
```