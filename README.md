# Shas Milim · מִלִּים בַּשַּׁ״ס

Learn the key Gemara words, list by list. Play it at
https://mordmaman.github.io/shas-milim/

Pull a volume off the shelf (this week's list, or several at once), then play:

- **Flashcards**: flip, look, remember
- **Test me**: 10, 20 or every word, with your mistakes to re-test
- **Match up**: pair meanings with words against the clock
- **Sprint**: 60 seconds, combo multiplier, −3 seconds for a wrong answer
- **Kushya Boss**: answer before the fuse burns; each level is tougher and faster

Also: Gemara → English, English → Gemara or mixed; nikud on/off (off is
harder, like a real daf); **My mix** for hand-picked words from the Word book;
**Tricky** collects the words you get wrong; ranks from Talmid to Gaon; a daily
streak that Shabbat never breaks. Progress is saved on your own device only.

## Adding or fixing words

Everything is in `index.html`. The first `<script>` block holds `LISTS`
(15 lists of `[word, meaning, note]`) and `GROUPS` (words too close in
meaning to be wrong answers for each other). Add a list to the end of `LISTS`,
add a volume for it to the shelf rows in `home()`, and bump `VERSION` in `sw.js`.
