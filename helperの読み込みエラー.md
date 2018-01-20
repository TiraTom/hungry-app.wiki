app/helpers/xxx_helper.rb内で作成したメソッドをxxx_controller.rbで読み込もうと思ったらmethod not found的なエラーが出た！<br>
⇒app/controllers/xxx_controller.rb内において、ヘルパーとの結び付けを記してあげる必要がある
```
class XxxController < ApplicationController
  include XxxHelper
  def .....  
```


参考サイト：<https://qiita.com/rjge/items/562545fd5d2a9e7aa35e>