## 全体
- チャネルの容量がemtpy=受け取り手が受け取るまでブロックされるチャネル
- byte配列の容量について以下を読む限り最大値はint.
    
    [[The Go Programming Language Specification](https://go.dev/ref/spec#Length_and_capacity)](https://go.dev/ref/spec#Length_and_capacity)

## ex00
### ft_cat
- permissionについて
    
    ファイルをopenする前に権限があるのか確認したかったが出来なかった.
    Stat(filename).FileInfo.Mode()から権限のビット列はわかる(0777とか)が, 
    ft_catを実行しているユーザーにとってどのビット列なら(0400 or 0040 or 0004)読み取り権限があるかを知る由がわからず断念.