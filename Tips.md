## 機能の追加時に行うプロセス
* １　ルーティングを追加
* ２　コントローラーにアクションを追加
* ３　ビューを追加

## 削除機能追加のプロセス
* １　ルーティングの追加
* ２　ビューに追加（削除ボタンetc..）
* ３　コントローラーにdestroyアクションを追加
* ４　削除後のビューを作成

## 編集機能の追加（詳細）
### 1. ルーティングの編集
> `get 'posts/:id/edit' => 'posts#edit', as: 'edit_post'`
as 以下で名前付きroutesで簡略化

### 2. ControllerからViewへ編集済みデータを渡す
> `def edit
    @post = Post.find(params[:id]
 end`

### 3. Viewを作成、編集
> `<%= form_for(@post)do |f| %>`
でform_forを利用すると、インスタンス変数を利用するだけで、モデルの値を入れてくれる

### 4.編集内容をデータベースへ保存する
> _controllerを開いて、その中に、updateアクションを追加する
その後、ルーティングを開いて、
 `patch 'post/:id' => 'posts#update',as: 'update_post'`
更新の時は、patchを使用する。url編集後なので、postしたツイートの詳細ページ、そして、posts_controllerのなかにあるupdateアクションへ。
それを as　で後述し、update_postへと名前付きroutesへと変更。
その後、controllerをまた開いて、さっきのupdateの続き。

> __　`def update 
 　　 @post = Post.find(params[:id])
  　　post.update(post_params)
 　　 redirect_to post_path(post.id)
　　end`

この説明は、まずpostしてあるツイートの詳細を持ってきて、2行目でupdateする、カッコのなかは、post_params これはここには記述していないが、フォームを作成した時（createメソッドを使用時）に定義したストロングパラメーターだ。


***
これを少々、説明していく。
フォームを作成時のデータ送信の際に、非常にセキュリティが薄くなる問題がある（かなり大雑把だが。）それを防ぐシステムがストロングパラメーターである。
記述はこのような感じだ。
`private
def post_params
 params.require(:post).permit(:title,:body)
end`
 このような感じである。一つ目のカッコ内はモデル名、二つ目のカッコ内には、カラム名を記述する。
これを書いた後は、それらの内容を編集、作成等を行う際には、メソッドの引数として記述する、そんな感じだ。
***

その後の　redirect_to は次の画面がどこにいくかを示しています。ここでは、post_path(:id)と　名前付きroutesで示したpostに（:id）と今開いているツイートのIDを引っ張ってきてる。

### 5.ツイートの詳細ページに編集ボタンを追加
> `<%= link_to"編集",edit_post_path(@post.id)%>`
これで完成。



