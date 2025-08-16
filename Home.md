#### Resources
* [go-dev](https://go.dev/)
  * [Playground](https://go.dev/play/)
* go [repo](https://cs.opensource.google/go/go)
* gin [framework](https://pkg.go.dev/github.com/gin-gonic/gin#section-readme)
* go-sqlite3 [framework](https://pkg.go.dev/github.com/mattn/go-sqlite3)
* [jwt](https://github.com/golang-jwt/jwt)

```
go mod init example.com/projectName
```

Core
* switch if else [statements](https://github.com/idaho-guy/go-learn/commit/1c443582d19e0f32042dd4500df1df4345a654c0)
* error [handling](https://github.com/idaho-guy/go-learn/commit/4c3f4e93ee85433086dc9937ec0354a867543a34) 
* create package and make public [methods](https://github.com/idaho-guy/go-learn/commit/60a260cfcdd0fc0e828af2fe8e67148e7356b316)
* [pointers](https://github.com/idaho-guy/go-learn/commit/829148dbc66cf3efec3ced0b6295a26a0e0fa8fd) and [more](https://github.com/idaho-guy/go-learn/commit/6af04056db399d96cdccba42f85b2d31bac17790)
  * write over value in [memory](https://github.com/idaho-guy/go-learn/commit/17bd2f873a17eea44803aa0070b7d3dd4e982c9c)
* [struct](https://github.com/idaho-guy/go-learn/commit/e3f623816a7bb407b478f99280e70e8f21d990ce)
  * pass pointer to [struct](https://github.com/idaho-guy/go-learn/commit/17bd2f873a17eea44803aa0070b7d3dd4e982c9c)
  * add method to [struct](https://github.com/idaho-guy/go-learn/commit/6e7afaf4b71908b42a1129555f73c282d535c390)
  * add method with pointer to [struct](https://github.com/idaho-guy/go-learn/commit/90fbc74154b0c517d63d4a23addfa52806e2bdf1) so no copy is made and content is changed
  * validate struct on [creation](https://github.com/idaho-guy/go-learn/commit/ad24a8b7b3cc14a2fc1da5ae618dcb3541e98574)
  * "inheritance" with [struct](https://github.com/idaho-guy/go-learn/commit/4c3c971330f38fd8b79b4daf67097d12d3244d05); [anonymous]
(https://github.com/idaho-guy/go-learn/commit/5e0c778d271812c918299272f7c2c99ff5810b31)
  * [Note](https://github.com/idaho-guy/go-learn/commit/57a41ccfc752cc82badbc1f8e58a6f5e2d21aeef) struct
  * [Todo](https://github.com/idaho-guy/go-learn/commit/167728223b9ed157334dfc389e46b168a2dec448) struct
  * use common [interface](https://github.com/idaho-guy/go-learn/commit/5b449c25d7c2ea897a6a59a482bf3ad8008a479d) for Note and Todo
  * [embed](https://github.com/idaho-guy/go-learn/commit/c0ed7542b5872a3f00ca255e74bcf56f52664f9b) an interface in another
* "inherit" from string and add [method](https://github.com/idaho-guy/go-learn/commit/c3fb552775a09d8d15c09336b657a247eeb04fae)
* use [bufio](https://github.com/idaho-guy/go-learn/commit/9ac4793af372adea4925fc0c4d8eabcb9c46bafc) to read long strings
* for json marshalling fields need to be [public](https://github.com/idaho-guy/go-learn/commit/e7fb07766d95f460693128a8bf4801dbfcaeb530) OR use struct [tags](https://github.com/idaho-guy/go-learn/commit/ddb87ad52e6a70e9a7f4089e99c73831b597b617)
* func that can take any [argument](https://github.com/idaho-guy/go-learn/commit/4b1f14308f7475e1ae72dfc93b82272c6b83fa89) type
* determine [type](https://github.com/idaho-guy/go-learn/commit/471e7476a05ef996a1863b77a84d42a7fc73d34e) of object
* demonstrate [casting](https://github.com/idaho-guy/go-learn/commit/97993c70e75aa0c40b6dafc4851b551f153535cb)
* [generics](https://github.com/idaho-guy/go-learn/commit/6feb0706320e6d6c4c460e7a2bf078edf9cb729d)
* Collections
  * arrays
    * [creation](https://github.com/idaho-guy/go-learn/commit/19cd4d0354c99f874f078055bfcec11a14a99e0f)
    * slice [examples](https://github.com/idaho-guy/go-learn/commit/f0eff900e299180a1d148695748d120228afc359)
    * changing slice changes original [array](https://github.com/idaho-guy/go-learn/commit/7db9989b959c3dc47cd0f719073e69a9cae20b67)
    * len and cap [functions](https://github.com/idaho-guy/go-learn/commit/ab484597c4f019a9b4cc6d656e468a3c0afeded2)
    * [exercises](https://github.com/idaho-guy/go-learn/commit/3aca32b26bb82fbc582f3ef0c00defd1d5a96211)
    * add array to array using [... syntax](https://github.com/idaho-guy/go-learn/commit/b73da0888212c68c6dfd1752f070b067063d69ee)
    * use [make](https://github.com/idaho-guy/go-learn/commit/fba4c848a16b9889a2b9137c388320552788aff1)
  * maps
    * [create](https://github.com/idaho-guy/go-learn/commit/8905af7bfbbc3fef331a67f4f22b94197999dc3a) update and delete
    * use [make](https://github.com/idaho-guy/go-learn/commit/c16ad2e5aaa5681b201124342e70b0b81b698aca)
* use [alias](https://github.com/idaho-guy/go-learn/commit/fcc7c1f8a6a7443f031879554c4f0417ca451bc1) to simplify code
* for [loops](https://github.com/idaho-guy/go-learn/commit/2b41905052d1a690d4bb72bd0920410d4f5a82d6); infinite [loop](https://github.com/idaho-guy/go-learn/blob/main/go-basics/bank/bank.go#L21) - no while loop in go
