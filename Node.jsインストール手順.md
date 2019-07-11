# 手順

[QiitaのMacにNode.jsをインストール
](https://qiita.com/kyosuke5_20/items/c5f68fc9d89b84c0df09)を参照に進めます

参照リンク先にないエラーが出る場合は適宜エラーログを確認し、エラーログの指示通りに操作を行ってください。

インストールするNode.jsのversionは`10.16.0(LTS)`です。

```
$ nodebrew install-binary {version}
```

この部分は以下の通り`v10.16.0`を指定してください

```
$ nodebrew install-binary v10.16.0
```

この部分も上記同様のversionを指定してください

```
$ nodebrew use {version}
```

上記コマンドはこうなります。
```
$ nodebrew use v10.16.0
```

最終的に

```
$ node -v
```

コマンドを打って`v10.16.0`が表示されれば、インストール成功です。