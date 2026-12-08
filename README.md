# Feng Shui Lottery Picker · Just for Fun

**风水彩票取号 · 娱乐选号器** — [中文说明](README.zh-CN.md)

Cast a Plum Blossom (Meihua Yishu) hexagram, add the Xiao Liu Ren palaces, the lunar mansion on duty that day and an optional Zi Wei Dou Shu birth chart, then line up every number they produce into a "number chain". Lottery numbers are drawn from that chain by fixed rules.

The whole tool is a single HTML file. No server, nothing to install. Open it in a browser and it works.

> **For entertainment and cultural interest only.** Lottery draws are random, and every ticket has exactly the same chance of winning. No hexagram, star or birth chart can predict a draw or improve your odds. Nothing here is betting advice. Play responsibly and within your means. Lottery play is prohibited for anyone under 18.

## Features

- **Five lotteries**: Double Color Ball / Shuangseqiu (6 red from 33 + 1 blue from 16), Super Lotto / Daletou (5 from 35 + 2 from 12), Welfare 3D, Pick 3 (Pailie San), Pick 5 (Pailie Wu)
- **Two ways to cast**:
  - By time: uses the chosen date and double-hour (shichen); the page fills in the current Beijing time on load
  - By numbers: think of two numbers and cast from them
- **Full hexagram reading**: line diagrams and names for the primary, nuclear and changed hexagrams, the Ti/Yong five-element relationship, and a one-line light-hearted reading
- **Xiao Liu Ren**: counts month → day → hour across the six palaces and takes the verse numbers of the final palace
- **Lunar mansion on duty**: the one of the 28 mansions that rules the chosen Gregorian date, with its traditional auspicious/inauspicious mark
- **Zi Wei Dou Shu (optional)**: enter a birth date and hour to plot all twelve palaces and fourteen major stars; the stars of the Life Palace feed the number chain
- **Two drawing modes**:
  - Fixed: the same input always gives the same numbers
  - Chance: the reading stays the same, but drawing starts at a random point in the chain, so numbers change each time
- 1 to 5 tickets at once; every number shows how it was derived from the chain; one-click copy

## How the numbers are made

Example: 8 December 2026 (lunar 10th month, day 30), Wei hour (13:00–15:00), cast by time, Fixed mode.

1. **Cast the hexagram**: year branch 7 + month 10 + day 30 = 47; 47 mod 8 = 7, so the upper trigram is Gen (Mountain). Add the hour 8 to get 55; 55 mod 8 = 7, so the lower trigram is also Gen; 55 mod 6 = 1, so the moving line is the first. Primary hexagram **Gen (Mountain over Mountain)**, nuclear hexagram Xie, changed hexagram Bi.
2. **The other readings**: Xiao Liu Ren lands on Chi Kou (verse numbers 4, 7, 10); the mansion on duty is the 27th, Yi (Wing); the Zi Wei Life Palace is in Chen.
3. **Build the number chain**: `771 · 46 · 73 · 4344710 · 27 · 78 · 5`
4. **Draw**: take adjacent pairs of digits as two-digit numbers, wrap anything out of range with a remainder, and skip repeats.

   ```
   7·7 → 77 → 11    7·1 → 71 → 05    1·4 → 14
   4·6 → 46 → 13    6·7 → 67 → 01    7·3 → 73 → 07
   Blue: 5·8 → 58 → 10
   ```

   Ticket 1, Double Color Ball: red `01 05 07 11 13 14`, blue `10`

The front zone (red balls, Super Lotto front) reads the chain from the start forwards; the back zone (blue ball, Super Lotto back) reads from the end backwards. 3D, Pick 3 and Pick 5 take single digits in order.

## What is traditional and what is ours

| Part | Basis |
|---|---|
| Plum Blossom casting, nuclear and changed hexagrams, Ti/Yong relationship | Traditional |
| Xiao Liu Ren (month → day → hour) | Traditional |
| Lunar mansion on duty | Traditional: the 28 mansions rotate one per day in a 28-day cycle aligned with the seven-day week |
| Zi Wei Life Palace (start at Yin for month 1, count forward to the month, back to the hour) | Traditional |
| Zi Wei chart (palace stems by Five Tigers, element bureau by Nayin, Zi Wei placed by birth day, fourteen major stars) | Traditional, used when the birth-chart option is on |
| The "major star" when the birth chart is off | A simplified mapping, not a real chart |
| Rules for drawing numbers from the chain | Designed for this project; no classical text uses feng shui or fate calculation to pick lottery numbers |
| Filling in when the chain has too few distinct numbers | Designed for this project; repeatable, but not a traditional method |

The mansion rotation is anchored on Tuesday 8 December 2026 = Yi (Wing), checked against published almanacs.

## How to use

**Open it directly**: download `index.html` and double-click it.

**Publish on GitHub Pages for a public link**:

1. Create a public GitHub repository, for example `fengshui-lottery-picker`
2. Upload `index.html`, `README.md`, `README.zh-CN.md` and `LICENSE` to the repository root
3. Open **Settings → Pages**
4. Under **Source** choose **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**
5. After a minute or two the page shows your link: `https://<your-username>.github.io/fengshui-lottery-picker/`

## Privacy

- Everything runs in your browser. Nothing is collected, stored or uploaded, including birth dates.
- The only network request loads Google Fonts; if it fails, the page falls back to the system's own serif and sans-serif fonts.

## Browser support

Converting Gregorian dates to the Chinese lunar calendar uses the browser's built-in Chinese calendar. Chrome, Edge and recent Safari and Firefox support it.

If your browser does not:
- When casting by time, enter the lunar month and day by hand; the mansion on duty still works from the Gregorian date
- The Zi Wei birth chart is unavailable

## Known limitations

- The Zi Wei chart places only the fourteen major stars; minor stars, the Four Transformations and decade periods are not included
- Births between 23:00 and 24:00 count as Zi hour of the chosen day, not the next day
- For a leap-month birth, days 1–15 use that month and days 16 onwards use the next month

## Note on the interface

The page itself is in Chinese.

## License

[MIT License](LICENSE)
