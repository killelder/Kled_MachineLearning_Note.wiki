這是目前我使用到的tensorflow的版本，這裡添加了一個叫做Eager mode，<br />
可以不用透過sess.run()就能得到值，這對debug來說確實是一大好處。<br />
只需要在程式最一開始的地方加上<br />

`try:`<br />
&emsp;&emsp;`tf.enable_eager_execution()`<br />
`except:`<br />
&emsp;&emsp;`pass`<br />
class MySimpleLayer(tf.keras.layers.Layer):
  def __init__(self, output_units):
    self.output_units = output_units

  def build(self, input):
    # The build method gets called the first time your layer is used.
    # Creating variables on build() allows you to make their shape depend
    # on the input shape and hence remove the need for the user to specify
    # full shapes. It is possible to create variables during __init__() if
    # you already know their full shapes.
    self.kernel = self.add_variable(
      "kernel", [input.shape[-1], self.output_units])

  def call(self, input):
    # Override call() instead of __call__ so we can perform some bookkeeping.
    return tf.matmul(input, self.kernel)