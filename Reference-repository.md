## Conversion failed

**https://github.com/khanh1412/tiny-yolo-tensorflow.git**

**Preprocessing**
```bash
sudo -H pip3 install sh
./scripts/get_coco.sh

create_graph.py

        height = 416
        width = 416
        anchor1 = ((344,319), (135,169), (81,82))
        anchor2 = ((37,58), (23,27), (10,14))
        classes = 80
        batch_size = 1
        image_depth = 3

datahandler.py

images_path = os.path.join(data_path, "images/train2014")
labels_path = os.path.join(data_path, "labels")

make create
make train
```

**Execute slimpb.py**
```bash
$ python3 slimpb.py
```

**Execute freeze_graph**
```bash
$ python3 freeze_graph.py \
--input_graph=train_graph/tiny-yolo-final.ckpt.pbtxt \
--input_checkpoint=train_graph/tiny-yolo-final.ckpt \
--output_graph=train_graph/tiny-yolo-final.pb \
--output_node_names=YOLO/output1,YOLO/output2 \
--input_binary=False
```

**Result of summarize_graph**
```bash
xxxx@ubuntu:~/git/tensorflow$ bazel-bin/tensorflow/tools/graph_transforms/summarize_graph \
--in_graph=/home/b920405/git/tiny-yolo-tensorflow/train_graph/tiny-yolo-final.pb
Found 1 possible inputs: (name=YOLO/input, type=float(1), shape=[1,416,416,3]) 
No variables spotted.
Found 2 possible outputs: (name=YOLO/output1, op=Identity) (name=YOLO/output2, op=Identity) 
Found 8854556 (8.85M) const parameters, 0 (0) variable parameters, and 0 control_edges
Op types used: 209 Const, 63 Identity, 54 Mul, 40 Add, 30 StridedSlice, 24 Sigmoid, \
22 Mean, 14 RealDiv, 13 Sub, 13 Conv2D, 11 Maximum, 11 Rsqrt, 11 SquaredDifference, \
11 StopGradient, 6 MaxPool, 6 Exp, 3 ConcatV2, 2 Floor, 2 RandomUniform, 2 Split, \
1 Fill, 1 Placeholder, 1 Conv2DBackpropInput
To use with tensorflow/tools/benchmark:benchmark_model try these arguments:
bazel run tensorflow/tools/benchmark:benchmark_model -- \
--graph=~/git/tiny-yolo-tensorflow/train_graph/tiny-yolo-final.pb \
--show_flops \
--input_layer=YOLO/input \
--input_layer_type=float \
--input_layer_shape=1,416,416,3 \
--output_layer=YOLO/output1,YOLO/output2
```

**coversion error.**
```bash
[ ERROR ]  List of operations that cannot be converted to IE IR:
[ ERROR ]      Exp (6)
[ ERROR ]          YOLO/Exp
[ ERROR ]          YOLO/Exp_1
[ ERROR ]          YOLO/Exp_2
[ ERROR ]          YOLO/Exp_3
[ ERROR ]          YOLO/Exp_4
[ ERROR ]          YOLO/Exp_5
[ ERROR ]      Floor (2)
[ ERROR ]          YOLO/conv_14/drop/Floor
[ ERROR ]          YOLO/conv_18/drop/Floor
[ ERROR ]      RandomUniform (2)
[ ERROR ]          YOLO/conv_14/drop/random_uniform/RandomUniform
[ ERROR ]          YOLO/conv_18/drop/random_uniform/RandomUniform
[ ERROR ]  Part of the nodes was not translated to IE. Stopped. 
```

## Conversion success (1)

**https://qiita.com/yoyoyo_/items/10d550b03b4b9c175d9c**  
**https://github.com/qqwweee/keras-yolo3.git**  
```bash
$ git clone https://github.com/qqwweee/keras-yolo3.git
$ cd keras-yolo3

$ wget https://pjreddie.com/media/files/yolov3.weights
$ wget https://pjreddie.com/media/files/yolov3-tiny.weights

$ python3 convert.py yolov3.cfg yolov3.weights model_data/yolo.h5
$ python3 convert.py yolov3-tiny.cfg yolov3-tiny.weights model_data/yolo-tiny.h5

$ python3 keras2tensorflow/keras_to_tensorflow.py \
--input_model="model_data/yolo.h5" \
--output_model="model_data/yolo.pb"
$ python3 keras2tensorflow/keras_to_tensorflow.py \
--input_model="model_data/yolo-tiny.h5" \
--output_model="model_data/yolo-tiny.pb"

$ cd ~/git/tensorflow
bazel-bin/tensorflow/tools/graph_transforms/summarize_graph --in_graph=/home/b920405/git/keras-yolo3/model_data/yolo-tiny.pb
```
```bash
$ bazel-bin/tensorflow/tools/graph_transforms/summarize_graph --in_graph=/home/b920405/git/keras-yolo3/model_data/yolo-tiny.pb
Found 1 possible inputs: (name=input_1, type=float(1), shape=[?,?,?,3]) 
No variables spotted.
Found 2 possible outputs: (name=conv2d_10/BiasAdd, op=BiasAdd) (name=conv2d_13/BiasAdd, op=BiasAdd) 
Found 8858751 (8.86M) const parameters, 0 (0) variable parameters, and 0 control_edges
Op types used: 75 Const, 59 Identity, 13 Conv2D, 12 Mul, 11 FusedBatchNorm, 11 Maximum, \
6 MaxPool, 2 BiasAdd, 1 ConcatV2, 1 Placeholder, 1 ResizeNearestNeighbor, 1 Shape, 1 StridedSlice
To use with tensorflow/tools/benchmark:benchmark_model try these arguments:
bazel run tensorflow/tools/benchmark:benchmark_model -- \
--graph=/home/b920405/git/keras-yolo3/model_data/yolo-tiny.pb \
--show_flops --input_layer=input_1 \
--input_layer_type=float \
--input_layer_shape=-1,-1,-1,3 \
--output_layer=conv2d_10/BiasAdd,conv2d_13/BiasAdd
```
```bash
$ sudo python3 /opt/intel/computer_vision_sdk/deployment_tools/model_optimizer/mo_tf.py \
--input_model model_data/yolo-tiny.pb \
--output_dir irmodels/tiny-YoloV3/FP16 \
--data_type FP16 \
--input_shape [1,416,416,3]
```
```bash
Model Optimizer arguments:
Common parameters:
	- Path to the Input Model: 	/home/b920405/git/keras-yolo3/model_data/yolo-tiny.pb
	- Path for generated IR: 	/home/b920405/git/keras-yolo3/irmodels/tiny-YoloV3/FP16
	- IR output name: 	yolo-tiny
	- Log level: 	ERROR
	- Batch: 	Not specified, inherited from the model
	- Input layers: 	Not specified, inherited from the model
	- Output layers: 	Not specified, inherited from the model
	- Input shapes: 	[1,416,416,3]
	- Mean values: 	Not specified
	- Scale values: 	Not specified
	- Scale factor: 	Not specified
	- Precision of IR: 	FP16
	- Enable fusing: 	True
	- Enable grouped convolutions fusing: 	True
	- Move mean values to preprocess section: 	False
	- Reverse input channels: 	False
TensorFlow specific parameters:
	- Input model in text protobuf format: 	False
	- Offload unsupported operations: 	False
	- Path to model dump for TensorBoard: 	None
	- List of shared libraries with TensorFlow custom layers implementation: 	None
	- Update the configuration file with input/output node names: 	None
	- Use configuration file used to generate the model with Object Detection API: 	None
	- Operations to offload: 	None
	- Patterns to offload: 	None
	- Use the config file: 	None
Model Optimizer version: 	1.5.12.49d067a0
/usr/local/lib/python3.5/dist-packages/h5py/__init__.py:34: FutureWarning: Conversion of the second argument of issubdtype from `float` to `np.floating` is deprecated. In future, it will be treated as `np.float64 == np.dtype(float).type`.
  from ._conv import register_converters as _register_converters

[ SUCCESS ] Generated IR model.
[ SUCCESS ] XML file: /home/b920405/git/keras-yolo3/irmodels/tiny-YoloV3/FP16/yolo-tiny.xml
[ SUCCESS ] BIN file: /home/b920405/git/keras-yolo3/irmodels/tiny-YoloV3/FP16/yolo-tiny.bin
[ SUCCESS ] Total execution time: 4.44 seconds. 
```
```python
##
## python3 openvino_modelload_test.py
##
import sys
import cv2
import numpy as np
from openvino.inference_engine import IENetwork, IEPlugin

model_xml="irmodels/tiny-YoloV3/FP16/yolo-tiny.xml"
model_bin="irmodels/tiny-YoloV3/FP16/yolo-tiny.bin"
net = IENetwork(model=model_xml, weights=model_bin)
plugin = IEPlugin(device="MYRIAD")
exec_net = plugin.load(network=net)
input_blob = next(iter(net.inputs))
#out_blob = next(iter(net.outputs))

print(input_blob)
print(net.outputs)

cap = cv2.VideoCapture(0)
cap.set(cv2.CAP_PROP_FPS, 30)
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 320)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 240)

ret, image = cap.read()

m_input_size = 416

prepimg = cv2.resize(image, (m_input_size, m_input_size))
prepimg = prepimg[np.newaxis, :, :, :]     # Batch size axis add
prepimg = prepimg.transpose((0, 3, 1, 2))  # NHWC to NCHW
outputs = exec_net.infer(inputs={input_blob: prepimg})

objects = []
for output in outputs.values():
    print(output.shape)
```
```bash
$ python3 openvino_modelload_test.py
input_1
{'conv2d_13/convolution': <openvino.inference_engine.ie_api.OutputInfo object at 0x7f958e470198>, 'conv2d_10/convolution': <openvino.inference_engine.ie_api.OutputInfo object at 0x7f958e470120>}
(1, 255, 26, 26)
(1, 255, 13, 13)
```

## Conversion success (2)
**https://github.com/jinyu121/DW2TF.git**

```bash
$ cd ~/DW2TF/data
$ python3 freeze_graph.py \
--input_graph=yolov3-tiny.pb \
--input_checkpoint=yolov3-tiny.ckpt \
--output_graph=frozen_yolov3-tiny.pb \
--output_node_names=yolov3-tiny/convolutional10/BiasAdd,yolov3-tiny/convolutional13/BiasAdd \
--input_binary=True
```
```bash
$ cd ~/DW2TF
$ sudo python3 /opt/intel/computer_vision_sdk/deployment_tools/model_optimizer/mo_tf.py \
--input_model data/frozen_yolov3-tiny.pb \
--output_dir irmodels/YoloV3/FP16 \
--data_type FP16 \
--batch 1 \
--input yolov3-tiny/net1 \
--output yolov3-tiny/convolutional10/BiasAdd,yolov3-tiny/convolutional13/BiasAdd
```
```bash
Model Optimizer arguments:
Common parameters:
	- Path to the Input Model: 	/home/b920405/git/DW2TF/data/frozen_yolov3-tiny.pb
	- Path for generated IR: 	/home/b920405/git/DW2TF/irmodels/YoloV3/FP16
	- IR output name: 	frozen_yolov3-tiny
	- Log level: 	ERROR
	- Batch: 	1
	- Input layers: 	yolov3-tiny/net1
	- Output layers: 	yolov3-tiny/convolutional10/BiasAdd,yolov3-tiny/convolutional13/BiasAdd
	- Input shapes: 	Not specified, inherited from the model
	- Mean values: 	Not specified
	- Scale values: 	Not specified
	- Scale factor: 	Not specified
	- Precision of IR: 	FP16
	- Enable fusing: 	True
	- Enable grouped convolutions fusing: 	True
	- Move mean values to preprocess section: 	False
	- Reverse input channels: 	False
TensorFlow specific parameters:
	- Input model in text protobuf format: 	False
	- Offload unsupported operations: 	False
	- Path to model dump for TensorBoard: 	None
	- List of shared libraries with TensorFlow custom layers implementation: 	None
	- Update the configuration file with input/output node names: 	None
	- Use configuration file used to generate the model with Object Detection API: 	None
	- Operations to offload: 	None
	- Patterns to offload: 	None
	- Use the config file: 	None
Model Optimizer version: 	1.5.12.49d067a0
/usr/local/lib/python3.5/dist-packages/h5py/__init__.py:34: FutureWarning: Conversion of the second argument of issubdtype from `float` to `np.floating` is deprecated. In future, it will be treated as `np.float64 == np.dtype(float).type`.
  from ._conv import register_converters as _register_converters
/opt/intel/computer_vision_sdk_2018.5.455/deployment_tools/model_optimizer/mo/middle/passes/fusing/decomposition.py:65: RuntimeWarning: invalid value encountered in sqrt
  scale = 1. / np.sqrt(variance.value + eps)

[ SUCCESS ] Generated IR model.
[ SUCCESS ] XML file: /home/b920405/git/DW2TF/irmodels/YoloV3/FP16/frozen_yolov3-tiny.xml
[ SUCCESS ] BIN file: /home/b920405/git/DW2TF/irmodels/YoloV3/FP16/frozen_yolov3-tiny.bin
[ SUCCESS ] Total execution time: 3.70 seconds. 
```
![10](https://github.com/PINTO0309/OpenVINO-YoloV3/blob/master/media/10.png)