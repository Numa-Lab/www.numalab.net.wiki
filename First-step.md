# Web作りに参加したい人のガイド

## Step. 1 [必須]
 - 沼LabのDiscordサーバーに入っていること！ （Discordは13歳未満の方は利用できないよ～）
```css
Q. Discordサーバーリンクを教えてください～
A. 自力で探してください！！！

Q. 13歳未満の人なんですけど...
A. 13歳以上になるまで利用しないでください。13歳未満の人がサーバーにいた場合、容赦なくBANさせていただきます。
```


<br><br>


13歳以上の人は「Step. 2」へ！！


<br><br>

## Step. 2 沼LabのWebの作り方～！

1.  サイトをForkする

      - ↓ にクリックしてリポジトリのコピーをする

          https://github.com/Numa-Lab/www.numalab.net/fork

2. ローカルでテストする
      - ローカルで↓のどおり、Rubyを入れてbundle installする

          https://docs.github.com/ja/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll

      - コマンドでローカル鯖を立ち上げる → ブラウザでプレビューを見る

          コマンド: 
          ```sh
          bundle exec jekyll serve
          ```

          プレビュー: 
          ```url
          http://localhost:4000/
          ```

3. HTMLやmarkdownなどのコードを編集し、`[2]`で立ち上げたローカル鯖のプレビューで変更を確認する

4. ↓ の手順でプルリクエストを作成する

     https://futureys.tokyo/lets-create-pull-request-on-github/

5 かめすたが承認すれば変更がサーバーに反映される～

      やった～！！

