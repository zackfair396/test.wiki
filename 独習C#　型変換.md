C#は型を厳密に区別するので原則的に変換はできない。　　
　　　　　
　　　　　　　　　　　　　　　　　　　　　　　　
　　　　　　　　　
　　　　

　〇暗黙的な変換

　　数値型は例外的に値範囲の狭い型から広い型には無条件で変換できる。

　　これを**暗黙的変換**または**拡大変換**という。


　　　`変換元　→　変換可能な型`

　　　`・sbyte → short,int,long,float,double,decimal`

　　　`・byte → short,ushort,int,uint,long,ulong,float,double,decimal`

　　　`・short → int,long,float,double,decimal`

　　　`・ushort → int,uint,long,ulong,float,double,decimal`

　　　`・int → long,float,double,decimal`

　　　`・uint → long,ulong,float,double,decimal`

　　　`・long → float,double,decimal`

　　　`・char → ushort,inat,uint,long,ulong,float,double,decimal`

　　　`・float → decimal`

　　　`・ulong → float,double,decimal`

　　整数型から浮動小数点型への変換では、情報落ち(桁落ち)が発生することがある。

　　拡大変換といえども整数型と浮動小数点型では保証できる精度が異なるので注意が必要。
　　
　　　　　


　　　　　　　　　　　　　　　　　　　　　　　　　

　〇明示的な変換(キャスト)

　　広い型から狭い型への代入(縮小変換)は内容に関わらずエラーになる。

　　(例)　int i = 13;

　　　　　byte b = i; 

　　　　　//結果:エラー(型'int'を'byte'に暗黙的に変換できません)

　

　　例ではintの値がbyteの範囲に収まっているのに代入ができない。

　　これは例がたまたまbyteの範囲に収まっているだけで保証がないから。

　　しかし、**型キャスト**(**キャスト**)構文を利用して、明示的に変換の意思を表明したときに限り、縮小変換を認めている。

　　これを**明示的変換**という。




　　

　　構文　****型キャスト****

　　****(データ型)変数****


　　　


　　(例)　int i = 13;

　　　　　byte b = (byte)i;

　　　　　//結果：13となりエラーは解消される。


キャストを使う場合は情報落ちに気を付ける
　　　●2の補数
　　　　・すべてのビットがゼロで0を表す
　　　　・最上位のビットが0のときに正数を表す
　　　　・最上位のビットが1のときに負数を表す
　　　　　(残りのビットを反転させて1を加えたものが絶対値)
