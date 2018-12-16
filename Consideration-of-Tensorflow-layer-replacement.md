# tf.exp
**Computes exponential of x element-wise.  
y = e ^ x  
e ≒ 2.7**
```python
tf.exp(
    x,
    name=None
)
```
# tf.fill (Not supported by OpenVINO)
**Output tensor has shape [2, 3]**  
```python
tf.fill([2, 3], 2.7) ==> [[2.7, 2.7, 2.7],
                          [2.7, 2.7, 2.7]]
```
# tf.tile
```python
import tensorflow as tf

x = tf.constant([[1,0],[0,1]])
with tf.Session() as sess:   
    print(x.eval())

[[1 0]
 [0 1]]

y = tf.tile(x, [2,1])
with tf.Session() as sess:   
    print(y.eval())

[[1 0]
 [0 1]
 [1 0]
 [0 1]]

y = tf.tile(x, [1,2])
with tf.Session() as sess:   
    print(y.eval())

[[1 0 1 0]
 [0 1 0 1]]

y = tf.tile(x, [2,2])
with tf.Session() as sess:   
    print(y.eval())

[[1 0 1 0]
 [0 1 0 1]
 [1 0 1 0]
 [0 1 0 1]]
```
# tf.pow
**Computes the power of one value to another.  
Given a tensor x and a tensor y, this operation computes `x ^ y` for corresponding elements in x and y.**  
```python
x = tf.constant([[2, 2], [3, 3]])
y = tf.constant([[8, 16], [2, 3]])
tf.pow(x, y)  # [[256, 65536], [9, 27]]
```