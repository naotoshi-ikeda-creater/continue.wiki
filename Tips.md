## 機能の追加時に行うプロセス
* １　ルーティングを追加
* ２　コントローラーにアクションを追加
* ３　ビューを追加

## 投稿機能の追加
### 1.controllerの作成
> `docker-compose run web rails g controller posts new`
フォームというのを作成していくのだが、form_forにはモデルが必要になってくる。だから、Postモデルに紐づいたインスタンス変数を記述する。インスタンス変数とは、簡単にいうとデータを入れる入れ物（変数）。それを、作成したcontrollerに記述していく。
`def new 
  @post = Post.new
  end`
Post.newで空のモデルができた。これを@postに格納してViewに投げる。

### 2.Viewの作成、編集
> `　<%= form_for(@post)do |f|%>`
viewを作成したら、それらのデータを送る送信先を記述しなければいけない。

### 3.ルーティングの編集
> `POST 'posts' => 'posts#create'`
とルーティングの追加。posts_controllerの中のcreateアクションにアクセスするという記述だ。
次に、controllerの記述をしていく。

### 4.controllerの編集
> まず、ストロングパラメーターの記述を行う（説明は後ほど）
`private
 def post_params
  params.require(:post).permit(:title,:body)
 end`

> ストロングパラメーターを記述したら、createアクションを追加していく。
`def create 
 post = Post.new(post_params)
 post.save
 redirect_to '/top'
 end`
まず、ストロングパラメーターで値を持ってきて、それを引数としてPost.new。その値をpostに代入して、それを、saveメソッドでDBに保存。
redirect_to で次の遷移を決めて、完了です。

     

## 閲覧画面の作成
### 1.ルーティングの編集
> `get 'posts' => 'posts#index`

### 2.controllerへのアクションの追加
> `def index
>      @post = Post.all
>  end`

### 3.View作成

### 4.ツイートの詳細へ
> １　ルーティングの編集
　`get 'post/:id' => 'post#show',as: 'post'`
　ツイートの詳細ページへの遷移は今後post_path(:id)となる。
> 2 controllerへのアクションの追加
　`def show 
     @tweet = Post.find(params[:id])
   end`
> 3 Viewを作成
　`<P><%=@post.titel%></p>`
　と記述する。
> 4 一覧ページのViewに編集ページへの遷移を記述する
　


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

> `def update 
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

## 削除機能の追加
### 1.ルーティングの追加
> `delete 'posts/:id' => 'posts#destroy, as: destroy_post'`
### 2.controllerにアクションを追加
> `def destroy 
   end`
### 3.deleteをviewに追加
> `<%=link_to'削除',destroy_post_path（@post.id）, method: :delete, data-confirm => '本当に削除しますか？' %>`
この説明をしていく。link_toの後に表示させたい文字を示し、その次にURL。これは、ルーティングで決めたdestroy_postに_pathをつけ、特定させている。その後にメソッドを示す。data-confirmで確認画面を表示させている。
### 4.controllerに戻り、削除ボタンを押したら、DBから消えるように設定する。
>`def destroy 
   post = Post.find(params[:id])
   post.destroy
   redirect_to post_path`　　これで完成


