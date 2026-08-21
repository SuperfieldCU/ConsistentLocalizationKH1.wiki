## Character Encoding

You've probably heard that computer code is nothing more than a giant sequence of 0's and 1's. This is true, and sequences of 0's and 1's are the only language that computers truly, fundamentally "understand". But we humans don't really think of information in this way, so we need a way to represent all those 0's and 1's differently.

Each individual 0 or 1 is known as a "bit", while a sequence of eight bits in a row is known as a "byte". Computer storage space is usually expressed in bytes - a kilobyte is exactly 1024 bytes, a megabyte is exactly 1024 kilobytes, etc. A byte, made up of eight bits, each with two possible values, can have one of 256 unique values. You can convert each of those values, or "binary numbers", into a "normal" or "decimal" number - `00000000` is 0, `00000001` is 1, `00000010` is 2, `00000011` is 3, and so on. Usually, a single byte represents a single character - for example, we could say that `01001011` (which is binary for 75) represents the `K` character.

The English language has 26 letters in it. Even if we double that for upper and lower case, include the numbers 0-9, and include a smattering of punctuation and special characters, that only comes out to around 80-90 characters - well within the 256 unique values a single byte can have. But we'd have to decide what byte values correspond to which character. And that's what a character encoding is - a mapping of binary computer numbers to human language characters.

<img width="960" height="639" alt="ASCII" src="https://github.com/user-attachments/assets/9175f1a3-deee-4912-88c6-2d772ba102ba" />

This is one of the earliest character encodings, known as ASCII. Most character encodings use ASCII as a base to work off of - as you can see, ASCII only uses half of the available 256 unique values (0-127, but nothing from 128-255 - since the lowest number a byte represents is 0, not 1, the highest number is 255). This one doesn't include the binary representation of each letter - just the decimal equivalent of it. Of course, as time went on, we found that 256 unique values wasn't enough - English isn't the only language in the world, and other languages use a lot more than 26 upper- and lower-case letters. We developed other ways of representing characters using bytes, oftentimes using two or three bytes for each character instead of one (two bytes working together can have 65,536 unique values between them, while three bytes have over 16.7 million!).

You'll also notice another value in that chart - a "hex" number. Although they also have letters? What is that all about? And does it have anything to do with that "hex editor" I had you install earlier? Well, as it turns out, people thought that it was a little cumbersome to view raw bytes as individual sequences of eight 0's or 1's. So they figured out a better way - a pair of hexadecimal digits. Hexadecimal digits work just like the regular 0-9 decimal digits you're used to, except instead of ten unique characters to represent numbers, it uses sixteen. After 0-9, we use the letters A-F. A is ten, B is eleven, C is twelve, D is thirteen, E is fourteen, and F is fifteen. Then, you add another digit and start over, so `10` in hexadecimal is actually sixteen. As it turns out, two characters that can each have one of 16 values put together have 256 possible values, same as eight 0's and 1's. So that `01001011` from earlier that is the number 75 can be expressed in hexadecimal as `4B`.

Which brings us back to the contents of `UK_Word.bin` as viewed in the hex editor. The central section of alternating black and grey columns are the hexadecimal representations of each byte in the file. The first byte is `2B`, which is the hexadecimal number for forty-three, which corresponds to the plus sign, which you can see in the plaintext representation of the file in the right section. The next byte is `58`, which is actually eighty-eight, which is X, followed by another `58`. And so on and so forth.

But wait... if the right section is the plaintext, the actual characters read by the game engine to put text up on the screen, why is it random gibberish? Why am I not seeing English words? Well, you actually are... sort of.

## Oh, Square.

Okay, okay, okay. You hopefully understand what a character encoding is by now and what exactly you are looking at when you open up a file in a hex editor. But what does this matter to Kingdom Hearts?

Here's the thing. For most of the legacy Kingdom Hearts games, the character encoding used by the internal files that handle text is Shift-JIS - the standard Japanese character encoding. Shift-JIS is very similar to ASCII (with some exceptions, such as having the yen symbol on `5C` instead of a backslash), but it also includes the basic katakana characters in the 128-255 (or rather, `80`-`FF`) section that ASCII left unused. And this makes sense! If you're making a video game, why make up your own character encoding when you can just use the same one that's in use across your entire country and which the computers you're making the game with already use?

By the time of Kingdom Hearts II and Re:Chain of Memories, it seems as though Square Enix agreed with this idea. But, for whatever reason, for the original Kingdom Hearts, Square Enix (although I suppose it was still Squaresoft at the time) decided that they would make up their own character encoding specifically for the game.

Allow me to introduce you to what some have decided to call KH-ASCII.

## KH-ASCII

| Decimal | Hex | Character |
| --- | --- | --- |
| 0 | `00` | (end of line character) |
| 1 | `01` | (space) |
| 2 | `02` | (linefeed character) |
| 8 | '08' | (color indicator) |
| 9 | `09` | (extended font character) |
| 32 | `20` | — (long dash) |
| 33-42 | `21`-`2A` | 0-9 |
| 43-68 | `2B`-`44` | A-Z |
| 69-94 | `45`-`5E` | a-z |
| 95 | `5F` | ! |
| 96 | `60` | ? |
| 97 | `61` | & |
| 98 | `62` | % |
| 99 | `63` | + |
| 100 | `64` | - (short dash) |
| 101 | `65` | (unknown) |
| 102 | `66` | / |
| 103 | `67` | * |
| 104 | `68` | . |
| 105 | `69` | , |
| 106 | `6A` | ・ |
| 107 | `6B` | : |
| 108 | `6C` | ; |
| 109 | `6D` | … |
| 110 | `6E` | - (different short dash) |
| 111 | `6F` | ー (different long dash) |
| 112 | `70` | ~ |
| 113 | `71` | ' |
| 114 | `72` | " |
| 115 | `73` | (unknown) |
| 116 | `74` | ( |
| 117 | `75` | ) |
| 118 | `76` | [ |
| 119 | `77` | ] |
| 120 | `78` | < |
| 121 | `79` | > |
| 122 | `7A` | ★ |
| 123 | `7B` | ☆ |
| 124 | `7C` | ↑ |
| 125 | `7D` | ↓ |
| 126 | `7E` | → |
| 127 | `7F` | ← |
| 128 | `80` | ● |
| 129 | `81` | ■ |
| 130 | `82` | (potion icon) |
| 131 | `83` | (tent icon) |
| 132 | `84` | (circular gem icon) |
| 133 | `85` | (ability icon) |
| 134 | `86` | (key icon) |
| 135 | `87` | (staff icon) |
| 136 | `88` | (shield icon) |
| 137 | `89` | (ring icon) |
| 138 | `8A` | (hat icon) |
| 139 | `8B` | (mickey icon) |
| 140 | `8C` | ○ |
| 141 | `8D` | × |
| 142 | `8E` | △ |
| 143 | `8F` | □ |
| 144 | `90` | ▲ |
| 145 | `91` | ▼ |
| 146 | `92` | ► |
| 147 | `93` | ◄ |
| 148 | `94` | (cube icon) |
| 149 | `95` | (slope icon) |
| 150 | `96` | (pyramid icon) |
| 151 | `97` | (cylinder icon) |
| 152 | `98` | (pie icon) |
| 153 | `99` | (rounded corner icon) |
| 154 | `9A` | (cone icon) |
| 155 | `9B` | (dome icon) |
| 156 | `9C` | (scan forward icon) |
| 157 | `9D` | (scan around icon) |
| 169 | `A9` | ® |

This is not an exhaustive list of the character encoding, there are others that I either don't understand or didn't feel the need to cover in an English guide (for example, the letters with accents start around `C8` and end at `F8`).

They also came up with a clever little solution for setting the color in text. If the text parsing solution sees a `08`, then it doesn't interpret the next three bytes as characters. Rather, those are taken as the RGB values for the color of the remaining text. Each byte has 256 possible values, which is (not coincidentally) the same number of possible values each component of an RGB value can have. So `08` `00` `FF` `00` would set all of the remaining text green (at least until another `08` value is reached and a new color is set).

There's an additional wrinkle to this table, as well. You see `09`, the "extended font character"? Extended font characters are actually an indicator that a particular character is a two byte character instead of one. When the engine hits a byte of value `09`, it doesn't interpret it as a single character and move on. Rather, it then looks at the character after it and uses a completely different table to determine which character the pair represents. In this case, it's used for controller buttons.

| Decimal | Hex | Character |
| --- | --- | --- |
| 0 | `00` | Square |
| 1 | `01` | Triangle |
| 2 | `02` | X |
| 3 | `03` | Circle |
| 4 | `04` | Analog Stick |
| 5 | `05` | D-Pad |
| 6 | `06` | L1 |
| 7 | `07` | L2 |
| 8 | `08` | R1 |
| 9 | `09` | R2 |

Let's say you had this sequence of bytes: `32` `49` `50` `50` `53` `01` `5B` `53` `56` `50` `48`. This spells out `Hello world`. In this string, the `01` represents a space. But let's put a `09` between the `53` and the `01`: `32` `49` `50` `50` `53` `09` `01` `5B` `53` `56` `50` `48`. Now, when the game reads this string, it will get the `Hello` but then see the `09` and think "okay, this is a two-byte character, need to refer to the other chart to figure out what it is". The next byte is `01`, so it will insert the Triangle button icon, then continue on to get the rest of the string (`world`). So it would be `Hello△world`, with no space. But what if we added another `09` byte between the first `09` and the `01` (`32` `49` `50` `50` `53` `09` `09` `01` `5B` `53` `56` `50` `48`)? In this case, it would once again read `Hello`, reach the first `09`, and shift to the other chart. The next byte after is another `09`, which on the alternate chart, is the R2 button. Then it reverts back to the original chart, continues on and sees `01`, reads a space like normal, and so on, resulting in: `HelloR2 world`.

This whole "extended font character" system is important, because there's actually multiple versions of KH-ASCII. For example, there's a Japanese version that manages to incorporate all of the kanji characters into alternate charts, and it puts the English characters on the main chart onto different byte values. Why did they have minor variations for different files and languages instead of one big KH-ASCII that has everything that every language or usage needs in one consistent one- to two-character mapping? I don't know, but I'm guessing the answer is probably "hindsight is 20/20" and "game development is hard".

Now, I can understand expanding on Shift-JIS to add in the special Kingdom Hearts characters (that's right, things like the gummi icons and potion symbol that accompany items are regular text characters - it's theoretically as easy to insert a random Mickey symbol into some piece of text as it is to put an extra letter there). But why did they feel the need to create an entire character encoding, especially one that doesn't start the numbers at hex `30` like pretty much every other character encoding since ASCII? Surely there was enough room in the `80`-`FF` block for the most commonly used custom character, and you could cannibalize the `00`-`2F` section of its rarely-used special characters for extended font indicators. Wouldn't this have just created unnecessary headaches during development in ensuring that the text was encoded properly inside and outside the game? Sure, they would've had tools that could handle this conversion so that the writers and localizers wouldn't have needed to understand the coding trickery they used, but at least try to promote compatibility and put the same characters in the same spots!

Whatever the reason, this is what they decided to go for. And that's inconvenient for us modders, because we don't have whatever tools they've got behind closed doors at Square Enix. Most hex editors allow you to change around the character encoding that the editor uses to display the plaintext with, but not all of them allow for a custom character encoding to be used. This is why I recommend ImHex, as it does have this ability. However, I didn't know this until I made this guide, years after I made the Consistent Localization mods! Back then, I used the [KH String Mapper](https://crazycatz00.x10host.com/kh/) tool by Crazycatz00, which had its own quirks, but worked well enough.

## Viewing Files in KH-ASCII

To get ImHex displaying KH-ASCII, copy the block of text at the bottom of this page, paste it into a blank file and save it as `khascii.tbl` (the file name can technically be anything, but it must have the `.tbl` file extension). In ImHex, open the KH1 text file you want to alter and select "File" -> "Import" -> "Custom Encoding File". Select "Browse" and choose the `khascii.tbl` file. This should add an additional block to the right of the ASCII table, and it should display readable plaintext.

<img width="765" height="559" alt="ImHex with KH-ASCII" src="https://github.com/user-attachments/assets/94aa41fa-282c-4ad7-82f3-9a17624350d4" />

```
00={eol}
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
A0=(cone)
A1=(dome)
A2=(scan forward)
A3=(scan around)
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

Return to [[Modding Text in Kingdom Hearts Final Mix]]