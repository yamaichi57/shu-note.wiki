mac electron環境構築 
nodeblewインストール
node.js構築
typescriptインストール

□ nodeblewインストール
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

nodeのインストール
<pre>
nodeのversion確認
https://nodejs.org/en/blog/release/でLTSの最新Versionを確認しとく。
LTSは、長期サポート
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