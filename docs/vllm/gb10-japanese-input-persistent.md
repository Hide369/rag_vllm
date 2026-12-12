# GB10 で日本語入力が英語に戻らないようにする

GB10（DGX Spark）にキーボードを直接つないで使っていると、日本語入力ができるように
なっても、**再起動したときや操作している最中に英語入力へ戻ってしまう**。この文書は、
それを止めるための設定手順である。

> **この文書の位置づけ**
> DGX OS 7（Ubuntu 24.04 ベース・`aarch64`・GNOME）を前提にした手順である。
> **GB10 の実機ではまだ試していない**（2026-12-12 時点）。わかっている症状は次の
> 3つだけである。
>
> - キーボードを GB10 に直接つないでいる（SSH や RDP ではない）
> - 再起動すると英語に戻る
> - 画面ロックなどがなくても、操作している最中に英語に戻る
>
> 「英語に戻る」が具体的にどの状態なのかは、まだ確かめられていない。そこで、
> 考えられる原因をまとめて潰せる構成を[3節](#3-設定手順)に置いた。
> まず[1節](#1-英語に戻ったときの状態を見分ける)で、戻ったときの状態を
> 見分けられるようにしておくこと。

IME をまだ入れていない場合や、フォントとロケールの設定は
[../gb10-japanese-input.md](../gb10-japanese-input.md) を見る。ブラウザーだけで
打てない場合は local_llm 側の
[gb10-japanese-input-browser.md](https://github.com/Hide369/local-llm-rag/blob/master/docs/gb10-japanese-input-browser.md)
を見る。

## 目次

- [0. 結論：この構成にする](#0-結論この構成にする)
- [1. 英語に戻ったときの状態を見分ける](#1-英語に戻ったときの状態を見分ける)
- [2. いまの状態を記録する](#2-いまの状態を記録する)
- [3. 設定手順](#3-設定手順)
- [4. 確かめる](#4-確かめる)
- [5. それでも操作中に戻るとき：戻った瞬間を記録する](#5-それでも操作中に戻るとき戻った瞬間を記録する)
- [6. 画面の表示言語が英語に戻る場合](#6-画面の表示言語が英語に戻る場合)
- [7. 元に戻す](#7-元に戻す)
- [8. トラブルシュート](#8-トラブルシュート)
- [出典](#出典)

## 0. 結論：この構成にする

「英語に戻る」経路は4つ考えられる。それぞれを次の設定でふさぐ。

|英語に戻る経路|ふさぐ設定|手順|
|---|---|---|
|IME（入力メソッド）の仕組みが ibus と fcitx5 の2つ動いていて、後から起動した方が入力を奪う|ibus-mozc の1つに絞り、fcitx5 を外す|[3.1](#31-ime-を-ibus-mozc-の1つに絞る)・[3.2](#32-環境変数の残りを消す)|
|入力ソースに「英語（キーボード）」と「日本語 (Mozc)」の2つがあり、`Super`+`Space` などで英語の方へ切り替わる|入力ソースを **Mozc の1つだけ** にする|[3.3](#33-入力ソースを-mozc-の1つだけにする)|
|Mozc は既定で、**ウィンドウや入力欄が新しく開かれるたびに直接入力（英字、`A`）から始まる**。そのため、ウィンドウを移ったりタブを開いたりすると英語に戻ったように見える|`active_on_launch: True` にして、ひらがな（`あ`）から始まるようにする|[3.4](#34-mozc-の設定ファイルを直す)|
|`半角/全角` キーは押すたびに日本語と英語が入れ替わるため、いまどちらなのか分からなくなる|日本語にするキーと英語にするキーを別々に割り当てる|[3.5](#35-日本語にするキーと英語にするキーを分ける)|

再起動で戻る原因は、直したときに手で行った操作（`ibus restart` や端末での
`export` など）が、その場限りで保存されていないことにある。この文書の設定はどれも、
ホームディレクトリのファイルか dconf（GNOME の設定の保存先）に保存されるので、
再起動しても消えない。

**操作中に戻る**症状に最も当てはまるのは3つ目の経路（Mozc が新しい入力欄では英字から
始まる）である。キーボードを直接つないでいて、画面ロックもなく戻るのであれば、
まずここを疑う。

## 1. 英語に戻ったときの状態を見分ける

英語に戻ったときに次の2か所を見る。どちらの状態かによって、効く手順が変わる。

**画面右上の入力ソース表示**：クリックするとメニューが開く。

|見え方|状態|効く手順|
|---|---|---|
|入力ソースは「日本語 (Mozc)」のままで、Mozc の入力モードが「直接入力」（表示が `A`）になっている|**① Mozc の中で英字モードに戻っている**|3.4・3.5|
|入力ソースが「英語 (US)」や「日本語」（Mozc の付かないキーボード配列）に変わっている|**② 入力ソースが切り替わっている**|3.3|
|入力ソースの表示がない、または Mozc を選んでもかなが出ない|**③ IME が動いていない、または取り合いになっている**|3.1・3.2|
|メニューやボタンの文字が英語になっている|**④ 表示言語の問題**（入力とは別の問題）|6節|

**端末**：GB10 のデスクトップで端末を開いて実行する。

```bash
ibus engine            # mozc-jp なら ① か「打てている」。xkb:... なら ②
pgrep -a 'ibus-daemon|fcitx5'   # 何も出なければ ③。両方出たら取り合い（③）
```

## 2. いまの状態を記録する

設定を変える前に、いまの状態をファイルに残しておく。GB10 のデスクトップで端末を
開いて実行する（SSH 越しでは、デスクトップとは違う環境変数が見えてしまう）。
このコマンドは状態を読むだけで、何も変更しない。

```bash
{
echo "== session";   echo "$XDG_SESSION_TYPE / $XDG_CURRENT_DESKTOP"
echo "== locale";    locale | head -3; localectl status | head -3
echo "== im-config"; im-config -m; cat ~/.xinputrc 2>/dev/null
echo "== IME procs"; pgrep -a 'ibus|fcitx'
echo "== engine";    ibus engine 2>&1
echo "== packages";  dpkg -l | grep -E 'mozc|ibus|fcitx5' | awk '{print $2, $3}'
echo "== sources";   gsettings get org.gnome.desktop.input-sources sources
                     gsettings get org.gnome.desktop.input-sources mru-sources
                     gsettings get org.gnome.desktop.input-sources per-window
echo "== mozc conf"; ls -d ~/.mozc 2>/dev/null; cat ~/.config/mozc/ibus_config.textproto ~/.mozc/ibus_config.textproto 2>/dev/null
echo "== env";       systemctl --user show-environment | grep -E 'IM_MODULE|XMODIFIERS|LANG'
                     grep -sE 'IM_MODULE|XMODIFIERS' /etc/environment ~/.config/environment.d/*.conf ~/.profile ~/.bashrc
echo "== autostart"; ls /etc/xdg/autostart ~/.config/autostart 2>/dev/null | grep -Ei 'ibus|fcitx|im-launch'
echo "== system dconf"; grep -rs 'input-sources' /etc/dconf/db/ /usr/share/glib-2.0/schemas/*.override
echo "== journal";   journalctl --user -b --no-pager | grep -iE 'ibus|mozc|fcitx' | tail -20
} 2>&1 | tee ~/ime-before-$(date +%m%d-%H%M).txt
```

`== system dconf` に何か出た場合は、OS 側で入力ソースの既定値が決められている。
利用者の設定が上書きされていないかを[8節](#8-トラブルシュート)で確かめる。

## 3. 設定手順

3.1 から 3.6 を順に行う。手順の途中で再ログインはしなくてよい。最後の 3.6 で
まとめて再起動する。

### 3.1 IME を ibus-mozc の1つに絞る

GNOME は ibus を前提に作られている。fcitx5 が入っていると、ログインした後で
どちらが入力を握るかが毎回変わりうる。

```bash
sudo apt update
sudo apt install -y ibus-mozc mozc-utils-gui
im-config -n ibus
cat ~/.xinputrc          # run_im ibus の行があること

# fcitx5 が入っていれば外す（入っていなければ apt は何もしない）
PKGS=$(dpkg-query -W -f='${Status} ${Package}\n' 'fcitx5*' 2>/dev/null | awk '/ installed /{print $NF}')
echo "外すもの: ${PKGS:-なし}"
[ -n "$PKGS" ] && sudo apt remove -y $PKGS
ls ~/.config/autostart 2>/dev/null | grep -i fcitx && rm -i ~/.config/autostart/*fcitx*
```

`mozc-utils-gui` は Mozc の設定画面（3.5で使う）を入れるパッケージである。

### 3.2 環境変数の残りを消す

fcitx5 用に足した環境変数が残っていると、ibus に絞った後も、アプリが動いていない
fcitx を探しに行ってしまう。GNOME と ibus の組み合わせでは、IM 関係の環境変数は
**どこにも書かない**のが正しい。

```bash
# /etc/environment（root 権限が要る。先に控えを取る）
sudo cp /etc/environment /etc/environment.bak
sudo sed -i -E '/^(GTK_IM_MODULE|QT_IM_MODULE|XMODIFIERS)=/d' /etc/environment

# 利用者側。2節の == env に出たファイルだけを開いて、該当する行を消す
grep -nE 'IM_MODULE|XMODIFIERS' ~/.profile ~/.bashrc ~/.config/environment.d/*.conf 2>/dev/null
```

`~/.profile` や `~/.bashrc` の該当行は、`nano ~/.bashrc` のように開いて手で消す。
`sed` でまとめて消すと、関係のない行まで巻き込むことがあるからである。

### 3.3 入力ソースを Mozc の1つだけにする

入力ソースが2つあると、`Super`+`Space` を押したときやウィンドウを移ったときに、
英語キーボードの方へ切り替わることがある。Mozc の1つだけにすると、英語と日本語の
切り替えは Mozc の中の `A` と `あ` だけになり、見るべき所が1か所で済む。
英字は Mozc の `A`（直接入力）でそのまま打てる。

```bash
gsettings set org.gnome.desktop.input-sources sources "[('ibus', 'mozc-jp')]"
gsettings reset org.gnome.desktop.input-sources mru-sources
gsettings set org.gnome.desktop.input-sources per-window false
gsettings get org.gnome.desktop.input-sources sources   # [('ibus', 'mozc-jp')] であること
```

`per-window false` は、入力ソースをウィンドウごとに覚える機能を切る設定である
（既定でも false）。

英語キーボードの入力ソースも残しておきたい場合は、
`"[('ibus', 'mozc-jp'), ('xkb', 'jp')]"` のように **Mozc を先頭に** 置く。
ただし、この場合は ② の経路が残る。

### 3.4 Mozc の設定ファイルを直す

直すのは2点である。

- `active_on_launch: True`：新しく開いた入力欄を、ひらがな（`あ`）から始めさせる。
  既定値は `False` で、新しい入力欄はそのたびに英字（`A`）から始まる。
  Mozc 2.26.4317 以降で使える。
- `layout`：キーボード配列を、日本語配列なら `"jp"`、英語配列なら `"us"` に固定する。
  既定値 `"default"` のままだと、入力ソースが Mozc 1つだけになったときに、どの配列を
  使うかが他の設定次第になる。

設定ファイルの場所は、`~/.mozc` フォルダがあればそちらが優先され、
`~/.mozc/ibus_config.textproto` になる。なければ `~/.config/mozc/ibus_config.textproto`
である。

```bash
dpkg -l ibus-mozc | awk '/^ii/{print $3}'   # 2.26.4317 以降であること

F=~/.config/mozc/ibus_config.textproto
[ -d ~/.mozc ] && F=~/.mozc/ibus_config.textproto
echo "$F"; ls -l "$F"
```

**ファイルがある場合**は、控えを取ってから2点だけを書き換える。

```bash
cp "$F" "$F.bak"
# 起動時をひらがなにする（行がなければ末尾に足す）
grep -q '^active_on_launch' "$F" \
  && sed -i -E 's/^active_on_launch:.*/active_on_launch: True/' "$F" \
  || echo 'active_on_launch: True' >> "$F"
# 配列を固定する。英語配列のキーボードなら "jp" を "us" にする
sed -i -E 's/^([[:space:]]*layout[[:space:]]*:[[:space:]]*)"default"/\1"jp"/' "$F"
grep -nE 'active_on_launch|layout :' "$F"
```

**ファイルがない場合**は、次の内容で作る。`active_on_launch` の1行だけのファイルは
版によって読み込みに失敗したという報告があるので、Mozc の既定のファイルと同じ形で
`engines` の節も一緒に書く。

```bash
mkdir -p "$(dirname "$F")"
cat > "$F" <<'EOF'
# docs/vllm/gb10-japanese-input-persistent.md の 3.4 で作成
engines {
  name : "mozc-jp"
  longname : "Mozc"
  layout : "jp"          # 英語配列のキーボードなら "us"
  layout_variant : ""
  layout_option : ""
  rank : 80
}
active_on_launch: True
EOF
```

書き換えたら、ibus に読み直させる。

```bash
ibus write-cache; ibus restart
```

### 3.5 日本語にするキーと英語にするキーを分ける

`半角/全角` は押すたびに日本語と英語が入れ替わる。そのため、いまどちらの状態なのかを
覚えておく必要があり、気づかないうちに英語のまま打ってしまうことが起きやすい。
日本語にするキーと英語にするキーを別々にしておけば、迷ったときに「日本語にするキー」を
押すだけで確実に日本語になる。

Mozc の設定画面を開く。

```bash
/usr/lib/mozc/mozc_tool --mode=config_dialog
```

「一般」タブ →「キー設定」の「編集...」を開き、「編集」→「エントリーを追加」で次の行を
足して保存する。

**日本語配列のキーボードの場合**

|モード|入力キー|コマンド|
|---|---|---|
|直接入力|`Henkan`（変換）|IME を有効化|
|入力文字なし|`Muhenkan`（無変換）|IME を無効化|

同じモード・同じキーの行が既にある場合は、行を足すのではなく、その行のコマンドを
書き換える（同じキーに2つの行があると、どちらが効くか分からなくなる）。
`半角/全角` はそのまま残しておいてよい（入れ替えとして引き続き使える）。

**英語配列のキーボードの場合**：`変換`・`無変換` キーがない。代わりに、
入れ替えのキーとして `Ctrl`+`Space` を割り当てる。

|モード|入力キー|コマンド|
|---|---|---|
|直接入力|`Ctrl Space`|IME を有効化|
|入力文字なし|`Ctrl Space`|IME を無効化|

`Ctrl`+`Space` は VS Code の入力補完と同じキーなので、IME が先に受け取ってしまう。
VS Code で補完を多く使う場合は、補完のキーを VS Code 側で変える。

画面上の項目名は、Mozc の版によって少し違うことがある。キー設定は
`~/.config/mozc/config1.db`（`~/.mozc` があればそちら）に保存されるので、再起動しても
消えない。

### 3.6 再起動して反映させる

```bash
sudo reboot
```

im-config での選択と環境変数は、ログインするときにしか読み込まれない。

## 4. 確かめる

設定が残ることを確かめるために、**手で何も起動せずに**次を行う。

1. 再起動してログインする。端末を開く前に、ドックからテキストエディターとブラウザーを
   起動する。
2. それぞれの入力欄で、何も押さずに「にほんご」と打ち、変換候補が出ることを見る
   （3.4 によって、最初からひらがなで始まる）。
3. 英語にするキー（無変換、または `Ctrl`+`Space`）で英字を打ち、日本語にするキー
   （変換、または `Ctrl`+`Space`）で日本語に戻ることを見る。
4. ウィンドウを10回ほど行き来し、ブラウザーで新しいタブを何枚か開いて、そのたびに
   打てることを見る。**以前に英語へ戻ったのと同じくらいの時間**、普段どおりに使う。
5. もう一度再起動して、1〜3を繰り返す。
6. 端末で2節のコマンドをもう一度実行し、`ime-after-...txt` として残しておく
   （`ime-before` を `ime-after` に替える）。次に壊れたときに比べる材料になる。

**再起動を2回またいでも、操作中に戻らないことを確かめるまでは「直った」と
みなさないこと。**

## 5. それでも操作中に戻るとき：戻った瞬間を記録する

3節の設定をした後も戻る場合は、何がいつ変わったのかを記録して、原因を絞り込む。
端末を2つ開き、それぞれで次を実行したまま、普段どおりに使う。英語に戻ったら、
その時刻を控える。

**端末1：入力ソースと ibus の変化**（変化があったときだけ1行出る）

```bash
while sleep 2; do
  printf '%s engine=%s ibus-pid=%s fcitx=%s\n' "$(date +%T)" "$(ibus engine 2>&1)" \
    "$(pgrep -x ibus-daemon | tr '\n' ' ')" "$(pgrep -x fcitx5 | tr '\n' ' ')"
done | uniq -f1 | tee ~/ime-watch-$(date +%m%d-%H%M).log
```

**端末2：GNOME の入力ソース設定の書き換え**

```bash
dconf watch /org/gnome/desktop/input-sources/
```

戻った時刻に何が起きていたかによって、原因を切り分ける。

|戻った時刻に起きていたこと|原因|対処|
|---|---|---|
|端末1の `engine=` が `mozc-jp` 以外になった|入力ソースが切り替わった（②）|端末2に同じ時刻の書き換えがあるか見る。あれば、何かが設定を書き換えている（8節）|
|端末1の `ibus-pid=` が変わった|ibus が落ちて、起動し直した|`journalctl --user -b \| grep -iE 'ibus\|mozc'` でその時刻のエラーを見る|
|端末1の `fcitx=` に番号が出た|fcitx5 が起動して入力を奪った|3.1 をやり直す。`ls /etc/xdg/autostart ~/.config/autostart` で fcitx の自動起動を探す|
|どれも変わっていないのに `A` になった|Mozc の中で英字モードになった（①）|新しい入力欄に移ったときなら 3.4 が効いていない（`grep active_on_launch` で確かめ、`ibus write-cache; ibus restart`）。キーを押した覚えがあるなら 3.5|

## 6. 画面の表示言語が英語に戻る場合

メニューやボタンの文字が英語に戻るのは、入力ではなく表示言語の問題である。

```bash
sudo apt install -y language-pack-ja language-pack-gnome-ja
sudo localectl set-locale LANG=ja_JP.UTF-8
```

そのうえで「設定 → システム → 地域と言語 → 言語」で日本語を選び、再起動する。
利用者ごとの表示言語は `/var/lib/AccountsService/users/<ユーザー名>` の `Language=` に
保存される。再起動で戻る場合は、ここの値を見る。

```bash
sudo cat /var/lib/AccountsService/users/$USER
```

表示を英語のままにしても、日本語の入力と表示には影響しない。表示言語を変えるのは、
英語の画面で困る場合だけでよい。

## 7. 元に戻す

```bash
# 入力ソースを既定に戻す
gsettings reset org.gnome.desktop.input-sources sources
# Mozc の設定ファイルを控えに戻す（3.4 で作った場合は消す）
F=~/.config/mozc/ibus_config.textproto; [ -d ~/.mozc ] && F=~/.mozc/ibus_config.textproto
[ -f "$F.bak" ] && mv "$F.bak" "$F" || rm -i "$F"
ibus write-cache; ibus restart
# /etc/environment を控えに戻す
sudo mv /etc/environment.bak /etc/environment
```

3.5 のキー設定は、Mozc の設定画面で追加した行を消す。

## 8. トラブルシュート

|症状|原因|対処|
|---|---|---|
|3.3 の `gsettings set` をしても、再起動すると元に戻る|OS 側の dconf の設定で固定されている、またはログインするときに何かが書き換えている|`grep -rs input-sources /etc/dconf/db/` で固定（`locks`）がないか見る。`grep -rs 'input-sources' ~/.profile ~/.bashrc ~/.config/autostart` で書き換えているスクリプトを探す|
|ログインした直後だけ打てず、`ibus restart` すると打てる|ibus の自動起動が効いていない、または fcitx5 と取り合っている|`cat ~/.xinputrc` が `run_im ibus` か見る。`pgrep -a fcitx5` で何か出たら 3.1|
|3.4 を直したのに、新しいウィンドウが `A` で始まる|設定ファイルの場所が違う、Mozc が古い、または読み直していない|`~/.mozc` があればそちらが使われる。`dpkg -l ibus-mozc` で版を見て、`ibus write-cache; ibus restart`|
|3.4 の後で記号の位置がずれる（`@` や `"` の位置が違う）|`layout` の値がキーボードと合っていない|日本語配列なら `"jp"`、英語配列なら `"us"` にして、`ibus write-cache; ibus restart`|
|3.3 の後で、ロック画面のパスワードの記号が打てない|入力ソースが Mozc だけなので、Mozc の `layout` の配列が使われていると考えられる（未確認）|3.4 の `layout` をキーボードに合わせる。直らなければ 3.3 の2つ目の書き方で、Mozc の後ろにキーボード配列を足す|
|3.5 のキー設定の画面が開かない|`mozc-utils-gui` が入っていない|`sudo apt install mozc-utils-gui`|
|エディターでは戻らないのに、ブラウザーでだけ英字になる|ブラウザーが IME につながっていない|local_llm の [gb10-japanese-input-browser.md](https://github.com/Hide369/local-llm-rag/blob/master/docs/gb10-japanese-input-browser.md)|

## 出典

- [google/mozc — docs/configurations.md](https://github.com/google/mozc/blob/master/docs/configurations.md)
  （`ibus_config.textproto` の場所と `~/.mozc` が優先されること、`active_on_launch` の意味と
  既定値 `False` と対応する版（2.26.4317 以降）、`layout`、変更後に
  `ibus write-cache; ibus restart` すること）
- [Launchpad #1810380 — Activate mozc on launch even for IBus>=1.5.0](https://bugs.launchpad.net/bugs/1810380)
  （IBus 1.5 以降では、Mozc が直接入力から始まることの経緯）
- [ArchWiki — Mozc](https://wiki.archlinux.org/title/Mozc)（`~/.mozc` と `~/.config/mozc` の両方があるときの扱い）
- 関連：[../gb10-japanese-input.md](../gb10-japanese-input.md)（IME・フォント・ロケールの導入）
