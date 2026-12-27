---
title: KoeNote
date: '2026-12-27'
description: 会議やメモを録音して、PCの中だけで文字にするWindowsアプリ。専用GPUのないPCでも動き、無料で使える。
template: pages/project.html
slug: koenote
taxonomies:
  tags:
    - developer-tools
extra:
  entry_type: project
  project: true
  status: usable
  github_url: https://github.com/iwabuchi404/koe-note
  cover_image: /uploads/2026/12/koenote-main.png
  stack: Electron / React / TypeScript / speech.cpp
---

## これは何か

KoeNoteは、録音と文字起こしのためのWindowsアプリです。文字起こしはPCの中で行い、録音した音声や文章を外部のサーバーに自動で送ることはありません。

最初に音声認識モデルをダウンロードすれば、あとはオフラインでも使えます。無料で、ソースコードはMITで公開しています。

![KoeNoteの画面](/uploads/2026/12/koenote-main.png)

- Microsoft Store: [KoeNoteを入手（無料）](https://apps.microsoft.com/detail/9pjnqcb1fgnd?cid=blog)
- 紹介ページ: [iwabuchi404.github.io/koe-note-lp](https://iwabuchi404.github.io/koe-note-lp/?utm_source=blog)

## 作った動機

専用のGPUがないミニPCや普通のノートPCで、手軽にローカルで動かせる文字起こしアプリが欲しくて作り始めました。Google MeetやDiscordなどをつなぎながら使いたかったので、通話アプリと同時に長時間動かせる軽さも必要でした。

最初はWhisperで作りましたが、精度と軽さに納得できず、しばらく開発が止まっていました。新しい日本語モデルに替えて作り直した経緯は[記事](/log/2026-12-27-koenote/)に書いています。

## 特徴

### 録音しながら文字になる

マイク、PCの音声、その両方の3通りで録音できます。「両方」で録音すると、「自分」と「相手」に分けて表示します。すでにある音声ファイルを取り込んで、文字にすることもできます。

### 話者を分ける

録音した会話を解析して、発言ごとに話者を表示します。名前も変更できます。v1.0.4で追加した機能で、最初に専用モデルのダウンロードが必要です。

### モデルを選べる

既定は、軽くて日本語に特化したKanariaです。負荷と精度の違う3つから選べて、詳細設定ではほかのモデルにも切り替えられます。

### ノートに残して、AIに渡す

大事な発言を選んでノートに引用し、「決定」「疑問」「重要」の印やメモを付けられます。ノートと会話は、AIに渡せる文章にまとめてコピーできます。AIに自動で送ることはなく、貼り付けるかどうかは自分で決められます。

## 対応環境

| 項目 | 内容 |
|---|---|
| OS | Windows 10 / 11（64ビット） |
| メモリ | 8GB以上を推奨 |
| 専用GPU | 不要 |
| 空き容量 | 約1GB〜（選ぶモデルによって変わる） |

## スタック

| 項目 | 採用技術 |
|---|---|
| アプリ | Electron / React / TypeScript |
| 文字起こし | speech.cpp |
| 録音 | AudioWorklet / lamejs（MP3） |

## 今の状態

v1.0.4を公開しています。Microsoft Storeへの反映は、審査の都合で遅れることがあります。インストール不要のexe版は[GitHub Releases](https://github.com/iwabuchi404/koe-note/releases)にあります。
