#### ddc.vim (v0.0.1)用

##### init.vim(neovim)または.vimrc(vim8)に追加

_※ deinで管理していると仮定します_

```markdown
call dein#add('Shougo/ddc.vim')
call dein#add('vim-denops/denops.vim')
```

#### これで本体と依存ライブラリは、インストール完了しました。

_※ 次は、設定ファイルを読み込みます_

> cd $HOME

> git clone https://github.com/takkii/ddc_spring_load.git

_init.vim(neovim) または .vimrc(vim8)に追加_

> spring_load v0.0.1

```markdown
" ddc setting load.
if filereadable(expand('~/ddc_spring_load/autoload/around.vim'))
  source ~/ddc_spring_load/autoload/around.vim
endif
```

> spring_load v0.0.1.1

```markdown
" ddc setting load.
if filereadable(expand('~/ddc_spring_load/autoload/spring_load.vim'))
  source ~/ddc_spring_load/autoload/spring_load.vim
endif
```

現在の記録はこれまで。