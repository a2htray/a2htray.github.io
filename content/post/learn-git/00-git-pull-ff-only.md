+++
date = '2026-12-04T16:16:19+08:00'
draft = false
title = 'Git 使用小知识：git pull --ff-only 选项'
categories = ['生产力工具', 'Git']
tags = ['Git']
toc = true
+++

![](/imgs/learn-git/cover0.png)

今天在用 AI 时，仔细看了下它执行 git 命令，看到有一个 `--ff-only` 选项，平时自己敲的时候都是直接 `git pull`，没有注意到这个选项，所以在这里做一个记录。

## --ff-only 选项

`ff` 是 fast-forward 的缩写，所以 `git pull --ff-only` 表示**只允许快进（fast-forward）合并，不能自动创建新的合并提交；如果不能快进，直接失败退出，不做任何合并。**

**与直接 `git pull` 的区别**

- `git pull`
    - 能快进就快进
    - 不能快进时，会自动生成一个 **merge 提交**
    - 缺点：会多出很多合并提交，git graph 会变复杂
- `git pull --ff-only`
    - 远端分支历史是本地分支的直接后继，快进更新，操作成功
    - 本地和远端分叉、无法快进，pull 直接报错终止，不会自动合并

两者的执行流程如下：

![](/imgs/learn-git/20261204-1.png)

## 开发中使用

在日常开发中，存在多个分支，不同分支合并的场景略有不同，Gitflow 并没有强制要求说使用 `--ff-only` 选项，所以应结合实际合并场景来判断是否使用 `--ff-only` 选项。

![](/imgs/learn-git/20261204-2.png)

## 小结

* `--ff-only` 选项只能在本地分支是远端分支的直接后继时使用，否则会报错
* `git pull` 选项在合并时会自动生成一个 merge 提交，而 `--ff-only` 选项不会
* `release`、`hotfix` 分支合并时，建议使用 `--ff-only` 选项，保证 git graph 简洁
