# 2: Find the file that contains the text you wish to change.

Open the `data` folder that was created during the file extraction process. You should see a folder for each of the games whose data you extracted - `kh1` contains the KH1FM data. Open it.

There is a lot of text in the Kingdom Hearts games - while I had to deal with a lot of it, there was a lot I never needed to touch. As such, depending on what you'd like to change, you might need to seek it out within the games' filesystem for yourself. At some point, I'm planning on making a guide that details what files handle which text, and where they are in the filesystem. But let's go with a simple example for now: let's change the name of a synthesis item.

## UK_Word.bin

A great deal of critical game text is found in `remastered/btltbl.bin/UK_Word.bin`, including the names of synthesis items. You may notice that there are a number of other language files in this directory - the files that start with `JP` are for the Japanese text, `SP` is Spanish, `FR` is French, etc. So why are there `UK` and `US` files? Honestly, I don't know. As far as I know, the `US` files aren't used at all, as the English localization exclusively uses the `UK` files. A holdover from a planned separate US and UK English localization that never came to be, perhaps?

# 3. Change the text within the file.

Either way, we'll need a way to open and edit this file. Internally at Square Enix when Kingdom Hearts was originally being developed and localized, there was almost certainly a dedicated Kingdom Hearts text editing tool. However, this tool is likely sitting on a Square Enix server somewhere, only accessible to employees and contractors. While there's technically nothing stopping the modding community from making their own by reverse-engineering the text file format, no such thing has actually been made for KH1FM, which means we have no choice but to resort to \**sigh*\* hex editing.

## Hex Editing

Hex editing a file is kind of like editing a picture in Microsoft Paint. You get no help, no fancy tools, no guardrails against messing up. You are looking at every byte that comprises the file, in order, with no explanation. This is the main reason why I classify KH1FM as being MEDIUM to DIFFICULT - you can't avoid hex editing in this game. `UK_Word.bin` in particular is on the MEDIUM side - we'll go over some that cross over into DIFFICULT territory later.

To hex edit, you will need a hex editor. While several web-based hex editors exist, you are probably going to want a desktop one. Either way, the main feature you will really, really want for Kingdom Hearts Final Mix text modding is the ability to view files in a custom character encoding. One that fits the bill is [ImHex](https://imhex.werwolv.net/), and for the rest of this guide, I will assume that you are using it. Whatever you choose, open `UK_Word.bin` in your hex editor.

When you do, you will see something like this.

<img width="582" height="557" alt="ImHex" src="https://github.com/user-attachments/assets/f3a04c63-0b53-4925-9b48-79327453b3c5" />

The section on the right under `ASCII` is the "visible" contents of the file. If you opened the file in Notepad, this is what you would see. The section in the middle, with the pairs of characters, is the corresponding hex code for each character.

If you would like, a more detailed technical explanation of character encodings and the quirks of how Kingdom Hearts Final Mix uses them can be found [here](https://github.com/SuperfieldCU/ConsistentLocalizationKH1/wiki/Character-Encodings-and-KH%E2%80%90ASCII). But if you'd like to just get on with modding this file, we'll need to get the right section looking a little bit more readable, which means displaying the text in what some have come to call KH-ASCII.

## Viewing Hex Files in KH-ASCII

To get ImHex displaying KH-ASCII, copy the block of text below the following image, paste it into a blank file and save it as `khascii.tbl` (the file name can technically be anything, but it must have the `.tbl` file extension). In ImHex, select `File` -> `Import` -> `Custom Encoding File`. Select `Browse` and choose the `khascii.tbl` file. This should add an additional block to the right of the ASCII table, and it should display readable plaintext.

<img width="667" height="554" alt="ImHex with KH-ASCII" src="https://github.com/user-attachments/assets/851cea96-2633-4c86-a0bc-4e16c73d1cf2" />

```
00=|
01= 
02={lf}
08={clr}
09={ctrl}
20=—
21=0
22=1
23=2
24=3
25=4
26=5
27=6
28=7
29=8
2A=9
2B=A
2C=B
2D=C
2E=D
2F=E
30=F
31=G
32=H
33=I
34=J
35=K
36=L
37=M
38=N
39=O
3A=P
3B=Q
3C=R
3D=S
3E=T
3F=U
40=V
41=W
42=X
43=Y
44=Z
45=a
46=b
47=c
48=d
49=e
4A=f
4B=g
4C=h
4D=i
4E=j
4F=k
50=l
51=m
52=n
53=o
54=p
55=q
56=r
57=s
58=t
59=u
5A=v
5B=w
5C=x
5D=y
5E=z
5F=!
60=?
61=&
62=%
63=+
64=-
66=/
67=*
68=.
69=,
6A=・
6B=:
6C=;
6D=…
6E=-
6F=ー
70=~
71='
72="
74=(
75=)
76=[
77=]
78=<
79=>
7A=★
7B=☆
7C=↑
7D=↓
7E=→
7F=←
80=●
81=■
82=(potion)
83=(tent)
84=(gem)
85=(ability)
86=(key)
87=(staff)
88=(shield)
89=(ring)
8A=(hat)
8B=(mickey)
8C=○
8D=×
8E=△
8F=□
90=▲
91=▼
92=►
93=◄
94=(cube)
95=(slope)
96=(pyramid)
97=(cylinder)
98=(pie)
99=(round corner)
9A=(cone)
9B=(dome)
9C=(scan forward)
9D=(scan around)
A9=®
C4=(III)
C5=(VII)
C6=(VIII)
C7=(X)
C8=Œ
C9=œ
CA=¡
CB=¿
CC=À
CD=Á
CE=Â
CF=Ä
D0=Ç
D1=È
D2=É
D3=Ê
D4=Ë
D5=Ì
D6=Í
D7=Î
D8=Ï
D9=Ñ
DA=Ò
DB=Ó
DC=Ô
DD=Ö
DE=Ù
DF=Ú
E0=Û
E1=Ü
E2=ß
E3=à
E4=á
E5=â
E6=ä
E7=ç
E8=è
E9=é
EA=ê
EB=ë
EC=ì
ED=í
EE=î
EF=ï
F0=ñ
F1=ò
F2=ó
F3=ô
F4=ö
F5=ù
F6=ú
F7=û
F8=ü
F9=°
FA=┄
FB=》
FC=《
```

## Altering the Text File

So now let's do what we came here to do: alter a synthesis item name.

Scroll through the plaintext until you find the entry for `Mystery Goo`. This has always been a weird outlier in the synthesis item names. Let's make it fit a bit better and rename it to `Serenity Stone`.

<img width="669" height="157" alt="Mystery Goo" src="https://github.com/user-attachments/assets/d4159102-9c3a-4a3e-98b5-d05e35cf9f08" />

Here's where Mystery Goo is. All we need to do is alter the name. Unfortunately, while ImHex is good at _displaying_ alternate character encodings, it's not so good at letting you _edit_ in them. Yes, it would be nice to be able to simply type "Serenity Stone" over "Mystery Goo", but that's unfortunately not how it works. So we'll have to get a little more technical.

Notice how a character pair in the middle section is highlighted whenever you select a character in the KH-ASCII section. This is the underlying code for that character. So, `37` is the code for `M`. In fact, in that large code block higher on the page you copied earlier to make the `khascii.tbl` file, you'll see that there's a line that says `37=M`.

<img width="667" height="50" alt="Highlight M" src="https://github.com/user-attachments/assets/40741e82-23f0-4087-9d74-f9a4371577dd" />

Since we want to change this to `Serenity Stone`, we need to change that `M` to an `S`. Looking at the table, the code for `S` is `3D`. So, double-click the `37` at that location, type in `3D`, and the `M` will change to an `S`.

<img width="664" height="51" alt="Systery Goo" src="https://github.com/user-attachments/assets/413d7fa6-f4b4-4776-96fb-b033ae6e6f80" />

Repeat this for the rest of the letters until we get to the `|`, which marks the end of the text string.

<img width="664" height="51" alt="Serenity St" src="https://github.com/user-attachments/assets/fea1bc90-9f76-4a62-b4c2-9607810178d6" />

Looks like we have a problem. `Mystery Goo` is three letters shorter than `Serenity Stone`. We'll need to insert three more characters, or bytes, before the `|`. Right click on the `00` that corresponds to the `|` -> `Insert`. In the "Size" field, change it to 3, since we want to insert three more bytes, and click "Set".

<img width="664" height="175" alt="Insert" src="https://github.com/user-attachments/assets/1376938d-cf71-4b47-a4dd-e0abb9ad4b00" />

We now have the room we need. Alter the rest of the bytes.

<img width="664" height="50" alt="Serenity Stone" src="https://github.com/user-attachments/assets/640eae9a-9076-4395-a5ca-e93bdcc78548" />

The modification is complete. Go to `File` -> `Save As...` to save the altered file to a new folder outside of the `data` folder - let's call this folder `GooBGone`, which will be the name of the mod.

We've now got an altered game text file for our mod! If only it was this easy for all of the text files. If there is a file in the same directory as the one you are working on that has a very similar filename, except it contains the letters `ofs`, then that means that there are offsets associated with the text file you are working on... and that means that you have, at minimum, some additional things to be careful of and potentially additional work to do before your files are ready. Refer to [[Text String Offsets and How to Work With Them]] for more information.

From here on, the process is more or less the same for most of the legacy games.

Packaging Altered Files into a Mod File (Legacy) --UNDER CONSTRUCTION--