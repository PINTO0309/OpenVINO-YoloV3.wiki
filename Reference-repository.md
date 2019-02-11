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

**https://qiita.com/yoyoyo_/items/10d550b03b4b9c175d9c**  
**https://github.com/qqwweee/keras-yolo3.git**  
```bash
$ wget https://pjreddie.com/media/files/yolov3-tiny.weights
$ python3 convert.py yolov3-tiny.cfg yolov3-tiny.weights model_data/yolo-tiny.h5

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