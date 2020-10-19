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
　　
　　　　　　　　　　　　　　　　

　　　　　　　　　　　　　　　　　　　　　　　　
　　

　〇文字列⇔数値の変換

　　●文字列→数値の変換

　　　型キャストでは文字列(string)から数値に変換できないので**Parseメソッド**を呼び出す。

　

　　　Console.WriteLine(Int32.Parse("108"));

　　　→string型からint型へ変換

　　　結果:108(int型)

　　

　　　Console.WriteLine(Single.Parse("0.1413"));

　　　→string型からfloat型へ変換

　　　結果:0.1413(float型)

　

　　　Console.WriteLine(Int3.Parse("FF",System.Globalization.NumberStyles.HexNumber));

　　　→string型から16進数ｄのint型へ変換

　　　結果:255(int型)

　　　16進数の変換では第2引数にSystem.Globalization.NumberStyles.HexNumberを明示的に指定しなければならない。

　　　数字文字列は「0xFF」ではなく、単に「FF」としなければならない。

　　

　　　Console.WriteLine(Double.Parse("0.653e2"));

　　　→string型から指数表現のdouble型へ変換

　　　結果:65.3(int型)

　

　　　Console.WriteLine(Convert.ToInt32("1010",2));

　　　→string型から2進数int型へ変換

　　　結果:10(int型)

　　　2進数の変換にはParseメソッドは使えないので、**Convert.ToInt32**メソッドを利用する。

　　　ToInt32メソッドには「数値」「進数」を渡す。

　　　変換先の型に応じてToInt32メソッドはToInt16(short型)、ToInt64(long型)などに置き換える。


　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　

　　●数値→文字列の変換

　　　数値を文字列に変換するには、数値型の**ToStringメソッド**を使う。

　　　int i = 13;

　　　double d = 1.23;

　　　Console.WriteLine(i.ToString());

　　　結果:13(string型)

　　　Console.WriteLine(d.ToString());

　　　結果:1.23(string型)

　　　Console.WriteLine(Convert.ToString());

　　　結果:d(string型)

　　　ただし、数値のn進数文字列を収得したい場合は、**Convert.ToString**メソッドを使う。