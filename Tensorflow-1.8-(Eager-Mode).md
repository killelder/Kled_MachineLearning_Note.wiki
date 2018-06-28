這是目前我使用到的tensorflow的版本，這裡添加了一個叫做Eager mode，可以不用透過sess.run()就能得到值，這對debug來說確實是一大好處。
只需要在程式最一開始的地方加上<br />
`try:`<br />
&nbsp&nbsp&nbsp&nbsp`tf.enable_eager_execution()`<br />
`except:`<br />
&nbsp&nbsp&nbsp&nbsp`pass`<br />

(寫到這裡有點後悔用medium來寫, 覺得格式有點不符合程式需求, 應該使用git來寫)