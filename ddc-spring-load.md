### ddc.vim (v0.0.1)用、今後はその都度更新する予定。

### init.vim(neovim) / .vimrc(vim8)に追加

_※ deinで管理していると仮定します_

```markdown
call dein#add('Shougo/ddc.vim')
call dein#add('vim-denops/denops.vim')
```

#### インストールは完了しました。

_※ 次は、設定ファイルを読み込みます_

> cd $HOME

_※ ホームフォルダへクローン_

> git clone https://github.com/takkii/ddc_spring_load.git

_init.vim(neovim) / .vimrc(vim8)に追加_

```markdown
" ddc setting load.
if filereadable(expand('~/ddc_spring_load/autoload/around.vim'))
  source ~/ddc_spring_load/autoload/around.vim
endif
```

以上