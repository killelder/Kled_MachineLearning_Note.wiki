這是目前我使用到的tensorflow的版本，這裡添加了一個叫做Eager mode，<br />
可以不用透過sess.run()就能得到值，這對debug來說確實是一大好處。<br />
只需要在程式最一開始的地方加上<br />
> try:
>     tf.enable_eager_execution()
> except:
>     pass
`try:`<br />
&emsp;&emsp;`tf.enable_eager_execution()`<br />
`except:`<br />
&emsp;&emsp;`pass`<br />
