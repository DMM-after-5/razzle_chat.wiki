# hamlとは
- rubyのテンプレートエンジンの１種
- デフォルトのerbやslimもテンプレートエンジン

# haml導入のメリット
- Viewを完結に記述でき、開発効率をあげることができる
- インデントの整った綺麗なコードになる

# haml導入方法

```Gemfile
# hamlを利用できるようにするGem
gem 'haml-rails'

# 既存のerb（application.html.erbなど）をhamlに変換したい場合、以下のGemも導入する
gem 'erb2haml'
```

```sh:ターミナル
bundle install

# erb2hamlで変換する場合は以下を実行

# erbファイルを残して変換
$ rake haml:convert_erbs

# erbを削除して変換
$ rake haml:replace_erbs
```


# hamlの記述

以下の記事参照

https://pikawaka.com/rails/haml