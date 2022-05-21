- サイトを見ていると, io.copyを使った後のみsyncを使っている, writeとかは使わんの？
    
    [[Working with Files in Go](https://www.devdungeon.com/content/working-files-go)](https://www.devdungeon.com/content/working-files-go)
    
    [[An Introduction to File Handling in Go | Developer.com](https://www.developer.com/languages/intro-file-handling-golang/)](https://www.developer.com/languages/intro-file-handling-golang/)
    
- ファイル書き込みにおける2段階のバッファリング
    - internal buffers
        
        ランタイム/ライブラリ/言語によって作成されるバッファ.
        書き込みのたびにシステムコールを呼ぶのを抑えるもので, 
        速度向上を見込む.
        バッファが満たされるとシステムコールを使ってファイルへデータを書き込むことになる.
        printfのバッファ的な
        
    - operating system buffers
        
        OSの使用するバッファ.
        システムコールによって使われる.
        writeのバッファ的な
        
    
    internal buffersがos buffersにフラッシュされていれば, 他のプログラムがファイルの内容に
    アクセスした時に当プログラムの処理を反映させたものを扱える.
    os buffersがディスクにフラッシュされれば, メモリ上で扱っているデータをちゃんと保存できる(メモリ上のままコンピュータが落ちたりosがクラッシュしても大丈夫).
    
    [[What exactly is file.flush() doing?](https://stackoverflow.com/questions/7127075/what-exactly-is-file-flush-doing)](https://stackoverflow.com/questions/7127075/what-exactly-is-file-flush-doing)
    
- bufioのwriterとかはinternal buffersを持っているのでwrite後.Flushを呼ぶ必要あり.
- os.Fileへの書き込みは直接writeを読んでいるので.Flushはない.
(今の所)os.File.Closeで必ずしもos buffersがディスクへフラッシュされるとは限らないっぽい.
なので保存を保証したい場合はos.File.Sync(内部でfsync()を呼ぶ)を呼ぶ.
プログラム終了時にはosによって自動でファイルは閉じられディスクに書き込まれる.
sync=メモリとディスクの同期.

[[When to flush a file in Go?](https://stackoverflow.com/questions/10862375/when-to-flush-a-file-in-go)](https://stackoverflow.com/questions/10862375/when-to-flush-a-file-in-go)


# 結論
module02/ex01, 複数ゴルーチンでダウンロードしたファイルをプログラム内で再利用するのでsyncする必要ありと考えた