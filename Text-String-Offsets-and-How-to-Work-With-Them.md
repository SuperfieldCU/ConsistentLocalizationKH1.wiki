# Offsets

If you read [Character Encodings and KH-ASCII](https://github.com/SuperfieldCU/ConsistentLocalizationKH1/wiki/Character-Encodings-and-KH%E2%80%90ASCII), then you should understand how to open a file in a hex editor, what you are looking at when you do, and how to change the file by altering individual bytes. If you are exclusively changing text to a different string that is the same length or shorter, or in certain KHFM files, then that's all you really need to know.

Unfortunately, there's an additional wrinkle to the majority of the legacy Kingdom Hearts games' text files that will make modding their text much more difficult: offsets.

## What's an Offset?

In [[Modding Text in Kingdom Hearts Final Mix]], I detailed how to alter the file `remastered/btltbl.bin/UK_Word.bin` by using a hex editor that can display KH-ASCII, the proprietary character encoding used exclusively in the original Kingdom Hearts. As part of that guide, we changed the term `Mystery Goo` to `Serenity Stone`, which among other things, involved adding three additional bytes to make room for the new string. In this particular file, that's perfectly fine.

`UK_Word.bin`, along with many KHFM text files, has no offsets. This means that the game engine, upon loading the text file, starts at the beginning of the file, and begins reading the code. Once it reaches an "end-of-line" character, which is hex code `00` and represented in the `khascii.tbl` file I provided with the `|` character, it knows that it has reached the end of the first string. It then starts at the next byte after that and reads until it reaches another end-of-line, and now it has the second string. Repeat until the file has been completely parsed. Because this is the way the engine reads the file, you can easily add additional characters in the middle of a file and everything is fine - it just means that the system will read additional characters before it reaches the next end-of-line (but you have to be very careful to not add in extra end-of-line characters, as this will throw off everything).

This works fine, but there's a limitation - the file has to be read start-to-finish. The only way for the engine to know what the, say, 39th string of the file is is by reading the first 38 - even if the 39th was the only one it wanted. Modern computers are so fast that this isn't really a problem, and the system usually places the strings into memory once read anyway, but still, it's not entirely efficient.

This is where offsets come in. The offsets for a text file are essentially an address book for the strings - they can tell the engine exactly where in the file a particular string begins. So, rather than reading all of the first 39 strings in a file, the engine can jump straight to the 39th offset entry (which it can do because the offsets themselves are the same size while the strings aren't necessarily), jump to the location it points to, and read the 39th string without needing to worry about the others. In Kingdom Hearts Final Mix, the offsets for a text file are usually found in a separate file in the same directory, usually with a similar filename but with the letters `ofc` in the name. An example of this would be `exchange/UK_gumi_mes_data.bin`, whose offsets are found in `exchange/UK_gumi_mes_ofs.bin`. For all of the other legacy games, the offsets are in the same file as the text itself, usually at the beginning.

## How to Read Offsets

Let's look at that `exchange/UK_gumi_mes_data.bin` file and its offsets in `exchange/UK_gumi_mes_ofs.bin`. Open `exchange/UK_gumi_mes_data.bin` in ImHex and get the KH-ASCII view active, just like was detailed in [[Modding Text in Kingdom Hearts Final Mix]].

<img width="788" height="431" alt="Gummi Names" src="https://github.com/user-attachments/assets/fe4257f0-a661-4cbb-a6e7-d4091e0e7d5a" />

As you can see, this file contains the names of the gummi parts. On a side note, you may notice that not all of the columns line up. That's because KH-ASCII includes custom symbols that most computers and systems don't really have an equivalent for, like the symbols for the different shapes of gummi blocks. So single bytes in the text files that represent these symbols are represented in `khascii.tbl` with multi-character expressions like `(cube)`.

In another window, open the `exchange/UK_gumi_mes_ofs.bin` file. Since the bytes in this file are offsets and not text, the KH-ASCII view will just show up as gibberish, so ignore it.

<img width="917" height="414" alt="Gummi Offsets" src="https://github.com/user-attachments/assets/ede5a8f8-16ae-4720-ab56-cd1e53acb2d2" />

Each offset is a two-byte pair that points directly to the first character of each string. Let's jump straight to the thirty-ninth pair - `6C` `01`.

<img width="422" height="129" alt="Offset" src="https://github.com/user-attachments/assets/dd3df605-a774-433b-afee-c385f516d5f4" />

To read an offset and find where it is pointing to, first, reverse the order of the bytes: `016C`. Take the first three characters, `016`, and add a `0` to the end: `0160`. This is the "row" - look for the row that ends in `0160`. The final character, `C`, is the column (all the columns start with a `0`). So, what do we find at the intersection of the `0160` row and the `C` column?

<img width="669" height="85" alt="Row and Column" src="https://github.com/user-attachments/assets/3844c190-0d6a-4b60-874b-c2d6acb8a7f1" />

We find the first character of the `Tornado-G◄` gummi part - this is the 39th gummi part in the file. If we start over at the beginning, we'll see `00` `00` - the very first character of the file, which is the beginning of `Cure-G`. The next is `07` `00` - first row, seventh column, which is for `Curaga-G`. The third is `10` `00` - second row, first column, corresponding to `Life-G`. And you just need to do it in reverse to go from a particular string to its offset - `Thundaga-G`'s first character is in the `0230` row and `5` column. Wherever its offset is, it should read `35` `02`. Turns out it's the fifth pair in the eighth row, or the 61st offset overall.

<img width="428" height="81" alt="Reverse Lookup" src="https://github.com/user-attachments/assets/fc478da5-1884-4a0e-a823-e6857bb9e6da" />

## Neat. So what?

Offsets are picky. They point to an exact location in a file and don't automatically update themselves if that file changes.

Let's change `Cure-G` to `Ace-G`. Since it's shorter, we can get rid of that last byte, right? We don't need it. No problem.

<img width="670" height="84" alt="Removed Byte" src="https://github.com/user-attachments/assets/10f5e21c-2772-466f-8b6c-ae7a3fa8e56e" />

Actually, big problem. Sure, the engine will read `Ace-G` just fine, but notice how `Curaga-G` isn't at `07` `00` any more - it's at `06` `00`. If we make this change but don't change the offsets, then when the engine goes to read this file for `Curaga-G`, it will still start at offset `07` `00` and continue on to the next end-of-line character... and end up with `uraga-G`. And then it will read `ife-G`. And `ull-Life-G`. For the entire file, everything will be off by one character.

What this means is that, wherever possible, we want to keep the original file the same size as before. If the old string was the same length, you're good! Nothing will be moved around. If it was shorter, like when we changed `Cure-G` to `Ace-G`, we need to pad the space we just opened up.