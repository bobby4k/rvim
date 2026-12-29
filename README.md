# Thanks to Bram Moolenaar that we have this remarkable editor, Vim.
-
-
-
-


# rvim - RapidVim
A rapidly available version of vim configuration

## 简单说明情况
一个基于系统自带vim，快速可用的配置。
- 使用Vim 8+ packages
    - 无需ctags、lua、python、nodejs支持
- 默认安装插件
    - 目录树 preservim/nerdtree
    - 代码注释 preservim/nerdcommenter
    - 老年人代码补全 neocomplcache
        - 仅Insert模式下显示补全弹框
        - 默认只保留当前 buffer 补全源，其他补全源已禁用
- 默认开启
    - 语法高亮 `syntax enable`
    - 代码补全(内置) `set omnifunc=syntaxcomplete#Complete`
- 显示相对行号
    - 在Insert模式关闭

### 已修复问题
- Vim 9 下编辑 vim 配置文件时 neocomplcache 的 `set_dictionary_helper` 错误
    - 原因：旧版 `vital` 用脚本数量推算脚本 ID，Vim 9 的 `import autoload` 占位项会导致 ID 错位
    - 修复：`pack/vendor/start/neocomplcache/autoload/vital/_13055f8.vim` 改用 `getscriptinfo()` 获取真实脚本 ID
    - **注意：每次更新或替换 neocomplcache 模块后，都需要重新应用此修复。**


### 必要快捷键:
-  `<leader>`键 空格<space>
-  `jj`绑定 `<esc>`
-  Ct 开启/关闭 nerdtree目录树窗口
    -  Cww 切换窗口
-  `<leader>/` 自动切换注释
    - `<leader>cc` 添加注释
    - `<leader>cu` 取消注释
-  自动补全（仅当前 buffer 内的单词，输入时自动弹出）
    - `Ctrl-x Ctrl-u` 手动触发 neocomplcache 补全
    - `Ctrl-n` / `Ctrl-p` 切换候选
-  格式化与缩进
    - 向左右缩进 shift + > （或者 Shift + < ）
    - 对齐缩进 v模式,方向键 ←→↑↓ 选择, 等号键=, 对齐第一行
    - gg=G 自动格式化整个文件
-  多文件/buffer切换
    - `:ls` 列出当前打开文件
    - `:b3` 切换第三个文件
        - `<leader>1-9` 绑定
        - `<leader>h/l` 向前/后切换buffer
    - `:bd3` 关闭第三个文件
- `:qa` 退出所有(:quitall的缩写)
    - `<leader>qq` 绑定 `:qa`
    - `<leader>qa` 绑定 `:qa!`

## 安装
- 方式1: git clone
```jsx
    cd ~ ; mv .vimrc .vimrc_bak ; mv .vim/  .vim_bak
    git clone --recursive git@github.com:bobby4k/rvim.git .vim
    ln -sf .vim/.vimrc .vimrc

    # 更新
    cd ~/.vim
    git pull
    git submodule update --init --recursive
```

- 方式2: tar xvf
   - 下载安装包
       - [github rvim_0.1.tar.gz](https://github.com/bobby4k/rvim/releases/download/v0.1/rvim_0.1.tar.gz)
       - [gitee rvim_0.1.tar.gz](https://gitee.com/bobby4k/rvim/releases/download/v0.1/rvim_0.1.tar.gz)
```jsx
    cd ~ ; mv .vimrc .vimrc_bak ; mv .vim/  .vim_bak
    tar xvf rvim_0.1.tar.gz
    ln -sf .vim/.vimrc .vimrc
```

## 语言字典补全（dictionary_complete）

当前默认只保留 buffer 自动补全，`dictionary_complete` 处于禁用状态。如需按语言加载字典文件，可按以下步骤启用：

### 配置步骤

1. 准备字典目录，字典文件格式为每行一个单词：

```shell
mkdir -p ~/.vim/dict
```

2. 将对应语言的字典文件放入 `~/.vim/dict/`，例如 `python.dict`、`javascript.dict`、`c.dict`。

3. 修改 `.vimrc`，从 `g:neocomplcache_disabled_sources_list` 中移除 `dictionary_complete`，并配置 filetype 与字典文件的映射：

```vim
" 只保留 buffer + 语言字典补全
let g:neocomplcache_disabled_sources_list = {
      \ '_': ['filename_complete',
      \       'filename_include', 'include_complete',
      \       'member_complete', 'omni_complete',
      \       'syntax_complete', 'tags_complete', 'vim_complete'],
      \ }

" 一个 filetype 对应一个字典文件，多个文件用逗号分隔
let g:neocomplcache_dictionary_filetype_lists = {
      \ 'default': '',
      \ 'python': $HOME . '/.vim/dict/python.dict',
      \ 'javascript': $HOME . '/.vim/dict/javascript.dict',
      \ 'c': $HOME . '/.vim/dict/c.dict',
      \ }
```

4. 重新打开 Vim；如字典未生效，可手动刷新缓存：

```vim
:NeoComplCacheCachingDictionary
```

补全菜单中语言字典候选会显示 `[D]` 标记；如果某个 filetype 未配置字典，会回退使用 Vim 的 `'dictionary'` 选项。

### 推荐字典项目

- [skywind3000/vim-dict](https://github.com/skywind3000/vim-dict)
- [asins/vim-dict](https://github.com/asins/vim-dict)
- [pocke/dicts](https://github.com/pocke/dicts)（neocomplete 字典格式，兼容 neocomplcache）
- [jayli/vim-dictionary](https://github.com/jayli/vim-dictionary)
- [rkulla/pydiction](https://github.com/rkulla/pydiction)（Python 字典）
- [guileen/vim-node-dict](https://github.com/guileen/vim-node-dict)（Node.js 字典）
- [cooldaemon/myhome javascript.dict](https://github.com/cooldaemon/myhome/blob/master/.vim/dict/javascript.dict)（JavaScript 字典示例）

## 缘由：
- 自从习惯wsl+vscode+docker，极少用vim，多年前顺手的vimrc也已丢失，遂重新配置一个快速可用的版本;
- 关于插件管理：debian自带vim不支持python，且非ide环境，仅几个插件即可，vim8的packages足矣;



