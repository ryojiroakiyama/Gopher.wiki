- 参考資料
    
    [[Advanced Testing with Go](https://www.notion.so/Advanced-Testing-with-Go-022c4f5d2aa144a98c365cda00e9ec85)](https://www.notion.so/Advanced-Testing-with-Go-022c4f5d2aa144a98c365cda00e9ec85)
    
    [[Go Fridayこぼれ話：非公開（unexported）な機能を使ったテスト #golang](https://engineering.mercari.com/blog/entry/2018-08-08-080000/)](https://engineering.mercari.com/blog/entry/2018-08-08-080000/)
    
- test parallelについて
    - トップレベルのテスト関数(サブテストの親)がparallel()を呼び出しているなら一時停止,
    いないなら逐次実行
    - さらにサブテスト関数でparallel()を呼び出しているなら一時停止, 
    いないなら逐次実行
    - 一時停止しているサブテスト関数は, 親の関数が終了してから一斉並列実行
    - 一時停止しているトップレベルのテスト関数は, 逐次実行する関数がなくなれば一斉並列実行
    - なので、複数テストを全て一斉に並列実行したいなら, それぞれトップレベルでもサブテストでもparallel()を呼び出すべき
    - トップレベルの関数でparallel()を呼び出さず, サブテストでparallelを呼び出している場合, 
    先に親の関数が終了するので, 後処理はdefer()でなくt.Cleanup()メソッド使う
    
    [[Go言語でのテストの並列化 〜t.Parallel()メソッドを理解する〜](https://engineering.mercari.com/blog/entry/how_to_use_t_parallel/)](https://engineering.mercari.com/blog/entry/how_to_use_t_parallel/)