# 全体
- チャネルの容量がemtpy=受け取り手が受け取るまでブロックされるチャネル
- byte配列の容量について以下を読む限り最大値はint.
    
    [[The Go Programming Language Specification](https://go.dev/ref/spec#Length_and_capacity)](https://go.dev/ref/spec#Length_and_capacity)

# ex00
## ft_cat
- permissionについて
    
    ファイルをopenする前に権限があるのか確認したかったが出来なかった.
    Stat(filename).FileInfo.Mode()から権限のビット列はわかる(0777とか)が, 
    ft_catを実行しているユーザーにとってどのビット列なら(0400 or 0040 or 0004)読み取り権限があるかを知る由がわからず断念.

# module03
[[はじめに｜Deep Dive into The Go's Web Server](https://zenn.dev/hsaki/books/golang-httpserver-internal/viewer)](https://zenn.dev/hsaki/books/golang-httpserver-internal/viewer)

- gophereわかりやすい, テンプレートやミドルウェアとかもある
    
    [[10. HTTPサーバとクライアント - 10.2. レスポンスとリクエスト - Gopher道場 -](https://www.youtube.com/watch?v=LbupZ_6OWYc&list=PL9MOSAifWs3whvWOsObk3uCBXtVAhD2A7&index=33)](https://www.youtube.com/watch?v=LbupZ_6OWYc&list=PL9MOSAifWs3whvWOsObk3uCBXtVAhD2A7&index=33)
    
- note
    - httpハンドラ, ServeHTTPを実装するインターフェース
    - http.Handle, httpハンドラをdefaultservemuxに登録
    - http.HandleFunc, 引数で受け取った関数をServeHTTPメソッドを持ったHandlerFuncでキャストして(ハンドラにして)defaultservemuxに登録
    - http.ServeMux
        - 自身もハンドラを実装する
        - 複数のハンドラをまとめる
        - パスによってハンドラを切り替える
    - http.ListenAndServe
        - 基本はハンドラが一個だけど, nilが指定されればDefaultServeMuxを使う
        - ホスト:ポートで, ホストを省略するとlocalhost
    - ハンドラでパッケージ変数参照は危険
    httpがgoroutine使っている
- 正月の検証について
    
    time型はafterなど使って比較できる
    →parse()で日付のみの時間を作って比較, 現在日付はformatで一旦取得してそこから生成
    
    layoutでのパースはまだ中身がよくわかってない
    01-01にするとendの日付が03-01とかの逆になってしまった
    01-02にするとうまくパースしてくれた
    理解が薄い, あんま正式な感じじゃないかも
    
    - 他に思ったやり方
        
        ```go
        //日付以外が0のtimeオブジェクトを作る
        now := time.Date(0000, t.month(), t.day(), 00, 00, 00, 0, time.UTC)
        ```
        
    
    [[Checking if current time is in a given interval, GOLANG](https://stackoverflow.com/questions/55093676/checking-if-current-time-is-in-a-given-interval-golang)](https://stackoverflow.com/questions/55093676/checking-if-current-time-is-in-a-given-interval-golang)
    
    [[逆引きGolang (日付と時刻)](https://ashitani.jp/golangtips/tips_time.html)](https://ashitani.jp/golangtips/tips_time.html)
    
- webseverでの変数の共有
    - 一番おすすめはstruct作って, レシーバーで共有
    
    [[Sharing Values with Go Handlers](https://drstearns.github.io/tutorials/gohandlerctx/)](https://drstearns.github.io/tutorials/gohandlerctx/)
    
- ステータスコードはデフォルトで200
    
    [[How to set HTTP status code in response in Go (Golang) - Welcome To Golang By Example](https://golangbyexample.com/set-http-status-code-golang/)](https://golangbyexample.com/set-http-status-code-golang/)