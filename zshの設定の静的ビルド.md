## install


## usage

```
$ zrc install
$ zrc update
$ zrc build
$ zrc watch
```

## manager

```yaml
bin:
functions: 
```

```
.zstart
.zend

.zshrc
.zshenv
```

```
> "pyenv"
```


## plugin

```
pyenv.zshrc
pyenv.zprofile
bin
functions
```

---

* jinja2 マクロの開発: http://jinja.pocoo.org/docs/2.9/templates/#macros
  * includes
* plugin type
  * local
  * git
  * root_dir
* 依存関係管理
  * プラグイン側と呼び出し側両方で管理可能
* シェルの種類によって条件分岐
* 自動ビルド
* install
* update
* jinja2の設定