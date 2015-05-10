# Windows

### とりあえずインストールするソフトウェア
* Microsoft Security Essentials
* Lhaplus
* clover
* desktops

### cygwinのインストール 
* インストール場所は、~/Desktop/cygwin/cygwin64
* localは、~/Desktop/cygwin/local
* ついでに、KaoriYaのgvim、putty、teraterm なども~/Desktop/cygwin/に置いとく

パッケージは、Defaultのものと、以下などをチェックしてインストール 

* Develop
 * gccのコンパイラ各種(c, c++, objectiv-c など)
 * git
 * make
 * ctags
* Editor
 * vim
 * vim-common
* Net
 * bind-utils 
 * curl
 * openssl
 * wget
* Python
 * python
 * python-crypto
* Tcl
 * expect
* Utils
 * tmux

### homeディレクトリの変更
``` bash
$ mkpasswd -l [-d] > /etc/passwd

$ vim /etc/passwd
# ユーザのホームディレクトリが、/home/<username> となっているので、
# /cygdrive/c/Users/<username> に書き変えて保存する
```

### mittyの設定
* Looksから、半透明に設定
* Textから、フォントを設定（MSゴシックとか）

### git の設定
``` bash
$ git config --global user.name "syunkitada"
$ git config --global user.email "syun.kitada@gmail.com"
# $ git config --global core.autocrlf false
``` bash

### sshの鍵作成
``` bash
$ ssh-keygen -t rsa -b 5096 -C "hoge@piyo.com"
```
作成した公開鍵(.ssh/id_rsa.pub)は、git_hubや、sshで利用するサーバのホームに置いておく。
    
git-hubに公開鍵を登録したら、接続テストしてみる。

``` bash
$ ssh -T git@github.com
```
gitでsshを利用する場合、環境変数GIT_SSHにputtyのplink.exeのパスをセットしておくとエージェント認証できる。  
（.bashrcに書いておこう、またputtyからも接続テストしておく）
``` bash
$ export GIT_SSH=plinkパス
```
エージェント認証用に、秘密鍵からputtyのpagent用の秘密鍵(id_rsa.ppk)を作成しておく。  
また、以下のようなショートカットを作成しておくと便利です。
``` bash
pagent.exe C:\Users\<username>\.ssh\id_rsa.ppk
```
    
### 設定ファイルの配置
``` bash
$ git clone git@github.com:syunkitada/home.git
$ cd home
$ ./setup_win_clone_neobundle.sh
```

エクスプローラからsetup_win.bat を管理者権限で実行する。  
（setup_win.batは、各種設定ファイルのシンボリックリンクをユーザディレクトリに配置する）
 
.bashrc内で、plinkのパスを適宜変更します。

### vimの設定
コンソールからvimを立ち上げると、neobundleがプラグインをインストールします。

この時点だと、vimshellがvimからは使えるが、gvimからは使えない。（vimprocのコンパイル環境が異なるため）  
なので、gvimがあるフォルダのplugins/vimproc/autoload/vimproc_win64.dll を.vim/bundle/vimproc/autoload/にコピーする必要がある。  
また、cygwin64/bin のパスを通しておくことで、gvimのvimshellからコマンドが実行できるようになる。

### pythonの設定
1. [setuptools](https://pypi.python.org/pypi/setuptools) のインストール
    * [ez_setup.py](https://bootstrap.pypa.io/ez_setup.py) をダウンロードして、"$ python ez_setup.py" を実行
2. pipとその他パッケージのインストール
   ``` bash
   $ easy_install pip
  
   $ pip install flake8
   $ pip install fabric
   ```

### xampp環境
* xamppインストール
* xampp/php, xampp/perl/bin をWindowsのPATHに追加
* php.confのopenssl 有効にしたり