- [ ]byteはbyte型のスライス(動的配列)
- byte型とは, uint8型の別名=1byteの符号なし整数
- [ ]byteはstringと相互変換可能
- stringは読み取り専用の[ ]byteに構文サポートを追加したもの
- stringはimmutableなので追加・削除はメモリの取り直し, [ ]byteはmutableなのでメモリを取り直さずデータの書き直し, つまり処理の速さが変わる
- ファイル操作のパッケージではよく使われる, ファイルは文字列の量が多く編集もよくするからかな？

```
 bb := []byte{'h', 'e', 'l', 'l', 'o', 127, 126}
 ss := string(bb)
 fmt.Println(ss)
//127は無視される

```