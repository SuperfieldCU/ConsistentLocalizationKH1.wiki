# 2: Find the file that contains the text you wish to change.

Open the `data` folder that was created during the file extraction process. You should see a folder for each of the games whose data you extracted - `kh1` contains the KH1FM data. Open it.

There is a lot of text in the Kingdom Hearts games - while I had to deal with a lot of it, there was a lot I never needed to touch. As such, depending on what you'd like to change, you might need to seek it out within the games' filesystem for yourself. At some point, I'm planning on making a guide that details what files handle which text, and where they are in the filesystem. But let's go with a simple example for now: let's change the name of a synthesis item.

## UK_Word.bin

A great deal of critical game text is found in `remastered/btltbl.bin/UK_Word.bin`, including the names of synthesis items. You may notice that there are a number of other language files in this directory - the files that start with `JP` are for the Japanese text, `SP` is Spanish, `FR` is French, etc. So why are there `UK` and `US` files? Honestly, I don't know. As far as I know, the `US` files aren't used at all, as the English localization exclusively uses the `UK` files. A holdover from a planned separate US and UK English localization that never came to be, perhaps?

# 3. Change the text within the file.

Either way, we'll need a way to open and edit this file. Internally at Square Enix when Kingdom Hearts was originally being developed and localized, there was almost certainly a dedicated Kingdom Hearts text editing tool. However, this tool is likely sitting on a Square Enix server somewhere, only accessible to employees and contractors. While there's technically nothing stopping the modding community from making their own by reverse-engineering the text file format, no such thing has actually been made for KH1FM, which means we have no choice but to resort to \**sigh*\* hex editing.

## Hex Editing

Hex editing a file is kind of like editing a picture in Microsoft Paint. You get no help, no fancy tools, no guardrails against messing up. You are looking at every byte that comprises the file, in order, with no explanation. This is the main reason why I classify KH1FM as being MEDIUM to DIFFICULT - you can't avoid hex editing in this game. `UK_Word.bin` in particular is on the MEDIUM side - we'll go over some that cross over into DIFFICULT territory later.

To hex edit, you will need a hex editor. While several web-based hex editors exist, I recommend getting a desktop application such as [HxD](https://mh-nexus.de/en/hxd/), and for the rest of this guide, I will assume that you are using HxD. Whatever you choose, open `UK_Word.bin` in your hex editor.

When you do, you will see something like this.

<img width="624" height="450" alt="UK_Word.bin in HxD" src="https://github.com/user-attachments/assets/74c4e762-056d-4241-9339-619a53fb0698" />

The section on the right under `Decoded text` is the "visible" contents of the file. If you opened the file in Notepad, this is what you would see. The section to the left, with the alternating columns of black and grey pairs of characters, is the corresponding hex code for each character. Before we can go further, we have to understand character encodings.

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

Okay, okay, okay. You hopefully understand what a character encoding is by now and what exactly you are looking at when you open up a file in a hex editor. But do I really need to understand such detailed, fundamental concepts? I just want to change some text around!

Here's the thing. For most of the legacy Kingdom Hearts games, the character encoding used by the internal files that handle text is Shift-JIS - the standard Japanese character encoding. Shift-JIS is very similar to ASCII (with some exceptions, such as having the yen symbol on `5C` instead of a backslash), but it also includes the basic katakana characters in the 128-255 (or rather, `80`-`FF`) section that ASCII left unused. And this makes sense! If you're making a video game, why make up your own character encoding when you can just use the same one that's in use across your entire country and which the computers you're making the game with already use?

By the time of Kingdom Hearts II and Re:Chain of Memories, it seems as though Square Enix agreed with this idea. But, for whatever reason, for the original Kingdom Hearts, Square Enix (although I suppose it was still Squaresoft at the time) decided that they would make up their own character encoding specifically for the game.

Allow me to introduce you to what some have decided to call KH-ASCII.

## KH-ASCII

| Decimal | Hex | Character |
| --- | --- | --- |
| 0 | `00` | (end of line character) |
| 1 | `01` | (space) |
| 2 | `02` | (linefeed character) |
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
| 109 | `6D` | ... |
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

Whatever the reason, this is what they decided to go for. And that's inconvenient for us modders, because we don't have whatever tools they've got behind closed doors at Square Enix. Most hex editors allow you to change around the character encoding that the editor uses to display the plaintext with, but I have yet to discover a hex editor that supports custom character encodings (if you DO know how to coax HxD or something similar to display KH-ASCII somehow, I'd love to know!). This can make actually editing files like `UK_Word.bin` pretty difficult.

Fortunately, there's a community tool that can help.

## KH String Mapper

The KH String Mapper is a tool made by Crazycatz00 that can automatically convert hexadecimal bytes to KH-ASCII and back. It used to be hosted online, but has to be downloaded as an offline HTML file. You can download this tool [here](https://crazycatz00.x10host.com/kh/) by clicking on "Legacy Tools" under "Kingdom Hearts 1". The String Mapper is the `string_mapping.html` file, NOT `kh_text_editor.html`.

You'll also note that a more complete version of the KH-ASCII table is found underneath the text boxes.

When using the String Mapper, it's very important that you always have the `Use mapping for game version:` dropdown set to `KH1 US EVT`. This is the version of KH-ASCII that I detailed above and which seems to be the one that is actually used in most text files. I'm not entirely sure which, if any, files are meant to be used with the other mapping options, but I don't think I ever needed to use them. And yes, I know we are using Final Mix here, but the Final Mix mappings aren't compatible with the text files I've come across.

Once you have the mapping set, you'll note that there are two text boxes. The top is for plaintext, the bottom is for the hex code. Copy the hex code (not the plaintext!) for `UK_Word.bin` from HxD into the second box, and you should see some familiar text populate the top box.

<img width="872" height="328" alt="String Mapper" src="https://github.com/user-attachments/assets/a359905a-5ed3-4980-bbd8-adf611acd334" />

There we go! Real Kingdom Hearts text! But what's up with all of those `{eol}` things between each word?

Basically, the game engine reads the `UK_Word.bin` file one text string at a time. It starts at the beginning to determine what the first string is, and it reads until it hits an "end of line character". That's the `{eol}`, which is how the String Mapper represents the `00` byte. This indicates the end of a string and the start of the next string. So the first string is `Attack`, the second is `Magic`, and so on. Due to this, it is VERY important that you are extremely careful about the `{eol}` characters! Take one out or insert a new one, and you can throw off the entire rest of the file.

So now let's do what we came here to do: alter a synthesis item name.

Scroll through the plaintext until you find the entry for `Mystery Goo`. This has always been a weird outlier in the synthesis item names. Let's make it fit a bit better and rename it to `Serenity Stone`.

<img width="629" height="291" alt="Mystery Goo" src="https://github.com/user-attachments/assets/76e88e15-b81a-4d46-bd6e-210ba6015e9f" />

Above is the name of Mystery Goo in the file, as well as the hex values that correspond to it. All we need to do is alter the name in the plaintext, and the hex code will automatically change to match.

Warning: It is **EXTREMELY** important that you never attempt to copy the plaintext out of the String Mapper, alter it in another text editor, and then attempt to copy it back in. As annoying or suboptimal as it can be, do all of your text editing directly in the top box of the String Mapper. Other text editors don't have a concept of things like the "tent icon" or the nuances of the extended font characters, and when presented with such things, either freak out, replace them with question marks or leave them out entirely. Even the String Mapper itself has its limitations, oftentimes representing a single character with a multi-character expression (such as `{eol}`, which is five characters, for the one-byte end-of-line character).

<img width="637" height="288" alt="Serenity Stone" src="https://github.com/user-attachments/assets/533435e0-b4c7-4754-bdc4-a9a3e3ad9d45" />

Now the hex code in the lower box is that of the original file, but with the name of "Mystery Goo" changed to "Serenity Stone". Create a new file in HxD, copy the hex code from the bottom box, paste it into the hex section of the new file, and save this file in a new folder somewhere outside of the `data` folder - let's call this folder `GooBGone`, which will be the name of the mod.

We've now got an altered game text file for our mod! If only it was this easy for all of the text files. --OFFSET FILE EXPLANATION UNDER CONSTRUCTION--

From here on, the process is more or less the same for most of the legacy games.

Packaging Altered Files into a Mod File (Legacy) --UNDER CONSTRUCTION--