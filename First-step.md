# Web作りに参加したい人のガイド

## 沼LabのWebの作り方～！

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

