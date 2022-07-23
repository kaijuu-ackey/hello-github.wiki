git —version：git versionを表示するmkdir 〜：〜という名前のディレクトリを作る

rm 〜：〜と言う名前のファイルを削除する（ディレクトリを削除するにはrm -r 〜）

cd 〜：〜という名前のディレクトリに入る

git init：リポジトリを作る

git status：リポジトリの現状を確認する

touch 〜：〜という名前のファイルを作成する

git add 〜：歴史を記録する前の領域

git commit：歴史を記録する

git log：歴史を確認する

git diff：ファイルを変更したとき、差分を表示する

git reflog：戻り過ぎちゃったときに、特定の場所に戻る

echo 〜 > …：…という名前のファイルの中に〜って文を入れる

cat 〜：〜ってファイルの中身を見られる

git branch：今あるブランチを表示する

git checkout 〜：〜というブランチに切り替える

git merge 〜：〜というブランチをマージできる

git log —oneline —decorate：ポインタがどこのコミットを指しているか表示する

git branch -d 〜：〜というブランチを削除する

git checkout -b 〜：〜というブランチを作成&切り替える

git remote add リモート名 [git@github.com](mailto:git@github.com):ユーザ名/——.git：リモートリポジトリを登録できる

git remote -v：リモートリポジトリが登録済みかどうかを確認する

git push リモート名 ブランチ名：リモートリポジトリに反映する

☆このとき「[git@github.com](mailto:git@github.com): Permission denied (publickey). fatal: Could not read from remote repository. Please make sure you have the correct access rights and the repository exists.」って表示が出たら、sshキーをgithubのsettingセクションで入れてやり直せばいける

git clone リポジトリURL：リモートリポジトリを複製してローカルに取り込む

☆Githubのなかの特定のgitの「code」という部分にURLがあるので、コピーして使う

git pull リモート名 ブランチ名：リモートリポジトリの最新データを取り込む

git remote rm リポジトリ名：リモートリポジトリを削除する