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

To read an offset and find where it is pointing to, first, reverse the order of the bytes: `016C` (the reason you read them in reverse is because they are written in "little endian", as opposed to "big endian" - little endian is less convenient for humans to read, but is easier for computers). Take the first three characters, `016`, and add a `0` to the end: `0160`. This is the "row" - look for the row that ends in `0160`. The final character, `C`, is the column (all the columns start with a `0`). So, what do we find at the intersection of the `0160` row and the `C` column?

<img width="669" height="85" alt="Row and Column" src="https://github.com/user-attachments/assets/3844c190-0d6a-4b60-874b-c2d6acb8a7f1" />

We find the first character of the `Tornado-G◄` gummi part - this is the 39th gummi part in the file. If we start over at the beginning, we'll see `00` `00` - the very first character of the file, which is the beginning of `Cure-G`. The next is `07` `00` - first row, seventh column, which is for `Curaga-G`. The third is `10` `00` - second row, first column, corresponding to `Life-G`. And you just need to do it in reverse to go from a particular string to its offset - `Thundaga-G`'s first character is in the `0230` row and `5` column. Wherever its offset is, it should read `35` `02`. Turns out it's the fifth pair in the eighth row, or the 61st offset overall.

<img width="428" height="81" alt="Reverse Lookup" src="https://github.com/user-attachments/assets/fc478da5-1884-4a0e-a823-e6857bb9e6da" />

## Neat. So what?

Offsets are picky. They point to an exact location in a file and don't automatically update themselves if that file changes.

Let's change `Cure-G` to `Ace-G`. Since it's shorter, we can get rid of that last byte, right? We don't need it. No problem.

<img width="670" height="84" alt="Removed Byte" src="https://github.com/user-attachments/assets/10f5e21c-2772-466f-8b6c-ae7a3fa8e56e" />

Actually, big problem. Sure, the engine will read `Ace-G` just fine, but notice how `Curaga-G` isn't at `07` `00` any more - it's at `06` `00`. If we make this change but don't change the offsets, then when the engine goes to read this file for `Curaga-G`, it will still start at offset `07` `00` and continue on to the next end-of-line character... and end up with `uraga-G`. And then it will read `ife-G`. And `ull-Life-G`. For the entire file, after the first string, everything will be off by one character.

What this means is that, wherever possible, we want to keep the original file the same size as before. If the old string was the same length, you're good! Nothing will be moved around. If it was shorter, like when we changed `Cure-G` to `Ace-G`, we need to pad the space we just opened up. Usually, padding with end-of-line characters is just fine.

<img width="666" height="83" alt="Padded" src="https://github.com/user-attachments/assets/22b13bce-7b39-487a-85ad-70adc8630862" />

This is another difference between text files with offsets and files without them - adding extraneous end-of-line characters to a file without offsets will screw it up very badly, but adding extras to a file with offsets won't. In the case of the image above, that second end-of-line character will never be read. To read the first string, it will start at the first character and stop at the first end-of-line character, which is the sixth. To read the next string, it will start at the eighth - completely skipping the seventh.

## Sounds complicated. Why did Square bother with these "offsets" at all?

As alluded to earlier, it can be a minor form of optimization. For the cost of _maybe_ an extra kilobyte per text file, you can potentially reduce how long the engine takes to parse a text file. Not exactly the most impactful thing ever, but as long as you can, you might as well. And this is where the availability of tools comes in so handy - dedicated text editors for this kind of thing can automatically calculate and recalculate the offsets in the blink of an eye when saving the file.

Unfortunately, we don't have whatever tool was used by the developers and localizers to manipulate the text in the game, so we either have to make our own (which the community has actually done for KH2FM and BBSFM, hence why those are EASY) or tiptoe around these measures while hex editing, which is... a pain, but what can you do but deal with it?

## But what if I am changing the string to something longer?

Ah, yes. That's the big one. With a same size string, we don't have to do anything. With a smaller string, we can pad the extra length. But with a longer one, we need the extra room, and that means adding additional characters, and that means shifting the file away from the offsets that were made for it. Which would inherently mess up every offset after it.

There are a few things you can do:

1. Recalculate every offset starting from the string you expanded. This can be extremely tedious, time-consuming and error-prone (make a mistake, and you'll only know if you see that specific string in-game and can tell that it is messed up). Obviously, not ideal.
2. Cannibalize a nearby unused string. If there's a string immediately after the one that needs to be expanded that isn't in use, you can have your new longer string spill over into it - it's unused, so what's the harm in screwing it up? However, this requires there to actually be a dummy string in a convenient location for you, which is obviously not always going to be the case. However, in Re:Chain of Memories, its text files tend to pad each string to the next multiple of `04` hex rather than having them be perfectly packed in, lending to some useful empty space all throughout the file that can be used up by longer strings.
3. Place the new, longer string at the end of the file. See, while the handy program that auto-calculates the assets will put all the strings in the same order as the offsets that point to them, that's technically not required. The offsets can point anywhere, so just put the new string where there's effectively unlimited extra space! As a bonus, the space that the original, smaller string occupied is now effectively a dummy string - leading to more opportunities to utilize method #2 above!

Let's try out method #3. Let's change `Warp-G` (offset `D3` `01`) to `Teleport-G`, which is four characters longer. It's in the middle of the file, so plenty of strings after it with offsets to change, and no dummy strings in sight.

<img width="843" height="80" alt="Warp-G" src="https://github.com/user-attachments/assets/2afb8e36-0219-4703-9f44-17eb79bbbf04" />

Go to the bottom of the file. You'll notice a `CD` at the very end, which shows up in KH-ASCII as a `Á`. I'm not entirely sure why, but Kingdom Hearts text files have a tendency to pad themselves to the next full line by adding a bunch of `CD` bytes. There's only one in this file, but there can be as many as fifteen in others. I guess they had to choose _something_ to be the padding. Regardless, we'll need some extra room. `Teleport-G` is ten characters, and we'll also need an end-of-line character, so that's eleven total. We might as well just add an entire new line. Right-click the last byte and insert `10` more characters (remember, in hex, `10` is sixteen).

<img width="679" height="136" alt="Insert Line" src="https://github.com/user-attachments/assets/bc0e1d95-cdf4-4533-87f4-d5edafdb8fe0" />
<img width="670" height="105" alt="New Line" src="https://github.com/user-attachments/assets/905ca2d4-a868-44ef-aa18-e48174177f0d" />

We can now start placing our new longer string where the padding started originally. Change the `00` at the end of the now-second-to-last-line to the KH-ASCII code for `T`, which is `3E`.

<img width="670" height="105" alt="T" src="https://github.com/user-attachments/assets/55a93f76-c854-4d94-b802-9df94bc5db48" />

Continue on and add in the rest of the new name.

<img width="668" height="106" alt="Teleport-G" src="https://github.com/user-attachments/assets/0d3a9160-cbc1-4c23-b4b0-8e5efa329341" />

Since `00` is the default value for inserted bytes and also happens to be KH-ASCII's end-of-line character, we're technically done. But we might as well stick with their standard for padding and fill the space with `CD` bytes. I mean, why not? Just make sure to leave that first `00` around.

<img width="672" height="105" alt="Teleport-G Finished" src="https://github.com/user-attachments/assets/6773be06-2440-4213-997f-a17d5eb120e4" />

Now our altered text file is complete, but we need to point the offset to the new location. `Warp-G` was at row `01D0` and column `3` (also known as location `01D3`). So let's go to the offset file and try to find the pair `D3 01`.

<img width="424" height="81" alt="Warp-G Offset" src="https://github.com/user-attachments/assets/a74c70a2-ab65-404b-b12f-153978f38391" />

There it is. The first character of our new `Teleport-G` string is at row `12C0` and column `F`, or location `12CF`. So we need to change this offset to `CF` `12`.

<img width="425" height="81" alt="Teleport-G Offset" src="https://github.com/user-attachments/assets/8ef86171-7561-4465-a2fc-33ec2ea33ab4" />

Save both files into a new location, and you've got the altered files you need for a mod pack! You can now continue on to actually putting the mod together for installation and distribution.

Packaging Altered Files into a Mod File (Legacy) --UNDER CONSTRUCTION--

## Some Notes about Other Legacy Games

This guide mostly focuses on Kingdom Hearts Final Mix, but as far as I am aware, all of the other legacy Kingdom Hearts games exclusively use text files with offsets, and they all put those offsets at the start of the same file rather than in a separate one. Additionally, some of them might not reverse the order of the bytes for their offsets, they might have more information than just the byte pair for each offset (for example, some have offsets that are made up of eight bytes, with the additional six bytes which contain information other than just the location of each string's start point), and those files tend to use 16-bit Shift-JIS, where each character uses two bytes instead of one even if the vast majority of characters don't need that second byte. I plan on documenting more detailed information about each of the legacy games' text formats here at some point in the future (or, at least, the ones that don't have community text editors - the ones that do are KH2FM and BBSFM, so that would be Re:Chain and DDD).