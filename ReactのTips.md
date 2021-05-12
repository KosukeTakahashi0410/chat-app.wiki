## envの使い方
create-react-appをするとdotenvが依存ライブラリとして入っているっぽいので  
```
// 開発用
.env.development
// 本番用
.env.prodction
```
のファイルをroot配下に作成すること  
またこちらのファイルで定義する定数は  
```
REACT_APP
```
で始まること  
参考リンク：  
[create-react-appで環境変数を設定したり切り替えたりする方法](https://sumii.io/posts/create-react-app-env-setup/)  
[Reactの環境変数をdotenv-cliで切り替えてみた](https://dev.classmethod.jp/articles/react-dotenv-cli/)  