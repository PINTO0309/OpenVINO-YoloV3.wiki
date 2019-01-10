**https://github.com/khanh1412/tiny-yolo-tensorflow.git**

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