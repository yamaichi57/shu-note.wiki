mac electron環境構築 
nodeblewインストール
node.jsインストール
typescriptインストール

##nodeblewインストール
*nodeblewはnodeのバージョン管理ツール
<pre>
$ curl -L git.io/nodebrew | perl - setup
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     0    0     0    0     0      0      0 --:--:--  0:00:01 --:--:--     0
  0     0    0     0    0     0      0      0 --:--:--  0:00:02 --:--:--     0
100 24340  100 24340    0     0   7404      0  0:00:03  0:00:03 --:--:--  7404
Fetching nodebrew...
Installed nodebrew in $HOME/.nodebrew

========================================
Export a path to nodebrew:

export PATH=$HOME/.nodebrew/current/bin:$PATH
========================================
</pre>
vi ~/.bashrcへ追記
<pre>
export PATH=$PATH:$HOME/.nodebrew/current/bin
</pre>
<pre>
$ source ~/.bashrc
</pre>

##nodeのインストール
<pre>
nodeのversion確認
https://nodejs.org/en/blog/release/でLTSの最新Versionを確認しとく。
LTSは、長期サポート
追記:「nodebrew install-binary latest」だけで良いみたい。
$ nodebrew ls-remote
$ nodebrew install-binary v6.9.1
Fetching: https://nodejs.org/dist/v6.9.1/node-v6.9.1-darwin-x64.tar.gz
######################################################################## 100.0%
Installed successfully

$ nodebrew ls
v6.9.1
current: none

$ nodebrew use v6.9.1
use v6.9.1
$ node -v
v6.9.1
$ npm -v
3.10.8

</pre>

##typescriptインストール
<pre>
$ npm info typescript
 
{ name: 'typescript',
  description: 'TypeScript is a language for application scale JavaScript development',
  'dist-tags': 
   { latest: '2.0.3',
     next: '2.1.0-dev.20161023',
     beta: '2.0.0',
     rc: '2.0.2',
     insiders: '2.0.6-insiders.20161017' },
</pre>

<pre>
$ npm install -g typescript@2.0.3
/Users/shu/.nodebrew/node/v6.9.1/bin/tsserver -> /Users/shu/.nodebrew/node/v6.9.1/lib/node_modules/typescript/bin/tsserver
/Users/shu/.nodebrew/node/v6.9.1/bin/tsc -> /Users/shu/.nodebrew/node/v6.9.1/lib/node_modules/typescript/bin/tsc
/Users/shu/.nodebrew/node/v6.9.1/lib
└── typescript@2.0.3 
</pre>

確認
<pre>
$ tsc --version
Version 2.0.3
</pre>


##IDE
https://code.visualstudio.com/docs/?dv=osx
###ショートカット
code format => shift + alt + f
## デバック実行で動かない時、再起動してみる(当初、nodeのパスが見つからないというエラーになった)
再起動でダメなら、~/.bashrc または ~/.bash_profileに下記のようにフルパスで記載する必要があるかも!?(その際は、再起動忘れずに。)
export PATH=$PATH:/Users/xxx/.nodebrew/current/bin

###デバック実行
tasks.jsonというファイルを作成する
<pre>
(command + shift + p)
</pre>
設定については、argsをtsファイルにする必要あり!?
####コンパイル
<pre>
command + shift + b
</pre>
####実行
デバック実行マーク

##Electronとの連携開発
<pre>
$ electron --debug ./
VS Codeの起動
Attachを選択して起動する
</pre>
