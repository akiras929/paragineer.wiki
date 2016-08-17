##Mozart-Oz環境のインストール

###Windows
https://sourceforge.net/projects/mozart-oz/  
よりexeをダウンロードして実行  
（emacsも自動でインストールされます）

###Mac
emacsインストール

    # brew install emacs --with-cocoa
    # brew linkapps emacs
    Linking: /usr/local/opt/emacs/Emacs.app
    Linked 1 app to /Applications

ozシステムのインストール  
(MorzartをAppicationsにドラッグ＆ドロップ)

##第一章

###pascal

```oz
declare Pascal AddList ShiftLeft ShiftRight

fun {Pascal N}
   if N==1 then [1]
   else  
      {AddList {ShiftLeft {Pascal N-1}}
      {ShiftRight {Pascal N-1}}}
   end
end

fun {ShiftLeft L}
   case L of H|T then
   H|{ShiftLeft T}
   else [0] end
end

fun {ShiftRight L} 0|L end

fun {AddList L1 L2}
   case L1 of H1|T1 then
      case L2 of H2|T2 then
         H1+H2|{AddList T1 T2}
      end
   else nil end
end

{Browse {Pascal 20}}
```

###高階プログラミング

```oz
declare GenericPascal ShiftLeft ShiftRight OpList Add Xor

fun {GenericPascal Op N}
   if N==1 then [1]
   else L in
      L={GenericPascal Op N-1}
      {OpList Op {ShiftLeft L} {ShiftRight L}}
   end
end

fun {ShiftLeft L}
   case L of H|T then
      H|{ShiftLeft T}
   else [0] end
end

fun {ShiftRight L} 0|L end

fun {OpList Op L1 L2}
   case L1 of H1|T1 then
      case L2 of H2|T2 then
     {Op H1 H2}|{OpList Op T1 T2}
      end
   else nil end
end

fun {Add H1 H2}
   H1 + H2
end

fun {Xor X Y}
   if X==Y then 0 else 1 end  
end

{Browse {GenericPascal Xor 10}}
{Browse {GenericPascal Add 10}}
```

###thread

```oz
declare X in
   thread {Browse start} {Delay 1000} X=99 end
declare Y in
   thread {Browse start3} Y=1 end

{Browse start2}
{Browse Y}
{Browse X*Y}
```

###class

```oz
declare
fun {NewCounter}  C Bump Read in
   C={NewCell 0}
   fun {Bump}
      C:=@C+1
      @C
   end
   fun {Read}
      @C
   end
   counter(bump:Bump read:Read)
end

declare Ctr1={NewCounter}
{Browse {Ctr1.bump}}
````

###非決定性と時間
```oz
declare
C={NewCell 0}
thread
   C:=1
end
thread
   C:=2
end
{Browse @C}
```

###Lock
```oz
declare
C={NewCell 0}
L={NewLock}
thread
   lock L then I in
      I=@C
      C:=I+1
   end
end
thread
   lock L then J in
      J=@C
      C:=J+1
   end
end
{Delay 1}
{Browse @C}
```