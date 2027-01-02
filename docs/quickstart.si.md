# LOTHSCAN — සිංහලෙන් වැඩ අරඹමු (Quickstart)

LOTHSCAN යනු වෙබ් අඩවිවල තත්ත්වය පරීක්ෂා කිරීම සඳහා LOTHLAND නිර්මාණය කළ සරල මෙවලමකි.

වෙබ් පිටුවක HTML ලැබෙන ආකාරය, HTTP security headers, SEO metadata සහ ප්‍රවේශතාව (Accessibility) පිළිබඳ මූලික කරුණු එකම විධානයකින් පරීක්ෂා කළ හැකිය.

මේ සඳහා service account එකක්, API key එකක් හෝ browser engine එකක් අවශ්‍ය නොවේ. අමතර Python පැකේජ ස්ථාපනය කිරීමද අවශ්‍ය නොවේ.

## ආරම්භයට පෙර

**Python 3.10 හෝ ඊට වැඩි අනුවාදයක් අවශ්‍ය වේ.**

ව්‍යාපෘතියේ ප්‍රධාන ෆෝල්ඩරය (project root) තුළ terminal එකක් විවෘත කරන්න. එහි `pyproject.toml` සහ `README.md` ගොනු දෙකත් `lothscan` ෆෝල්ඩරයත් තිබිය යුතුය.

## මුලින්ම Demo එක අත්හදා බලමු

මේ සඳහා LOTHSCAN ස්ථාපනය කිරීමට හෝ අන්තර්ජාලයට සම්බන්ධ වීමට අවශ්‍ය නොවේ. Demo එකේදී LOTHSCAN ආදර්ශ HTML භාවිත කරන අතර වෙබ් සේවාදායකයක ප්‍රතිචාර කාලය අනුකරණය කරයි.

ඔබේ මෙහෙයුම් පද්ධතියට අදාළ විධාන තුන පිළිවෙළින් ක්‍රියාත්මක කරන්න.

1. පළමු විධානයෙන් Python අනුවාදය පෙන්වයි.
2. දෙවැනි විධානයෙන් Demo එකේ ප්‍රතිඵල terminal එකේ පෙන්වයි.
3. තෙවැනි විධානයෙන් `report.html` නමින් HTML වාර්තාවක් සාදයි.

> **වැදගත්** — `report.html` නමින් ගොනුවක් දැනටමත් තිබේ නම් LOTHSCAN එය වෙනස් නොකරයි. එවිට තෙවැනි විධානයේ ගොනු නම වෙනස් කරන්න. උදාහරණයක් ලෙස `--output report-2.html` යොදන්න. වාර්තාව විවෘත කරන විටත් එම නම භාවිත කරන්න.

### Linux සහ macOS

```sh
python3 --version
python3 -m lothscan --demo
python3 -m lothscan --demo --format html --output report.html
```

### Windows (PowerShell)

```powershell
py -3 --version
py -3 -m lothscan --demo
py -3 -m lothscan --demo --format html --output report.html
```

## HTML වාර්තාව විවෘත කරමු

වාර්තාව සෑදූ පසු එය පෙරනිමි browser එකෙන් විවෘත කිරීමට අදාළ විධානය භාවිත කරන්න.

| මෙහෙයුම් පද්ධතිය | වාර්තාව විවෘත කරන විධානය | පරීක්ෂණ තත්ත්වය |
| --- | --- | --- |
| Linux | `xdg-open report.html` | ඉහත CLI විධාන තුන පරීක්ෂා කර ඇත. වාර්තාව browser එකෙන් විවෘත කිරීම පරීක්ෂා කර නැත. |
| macOS | `open report.html` | විධාන පරීක්ෂා කර නැත. |
| Windows (PowerShell) | `Start-Process report.html` | විධාන පරීක්ෂා කර නැත. |

## සැබෑ වෙබ් පිටුවක් පරීක්ෂා කරමු

ඔබට අයත් හෝ පරීක්ෂා කිරීමට ඔබට අවසර ඇති වෙබ් අඩවිවල පොදු URL පමණක් භාවිත කරන්න. Demo එක සඳහා මෙම පියවර අවශ්‍ය නොවේ.

ප්‍රතිඵල JSON ආකෘතියෙන් ලබාගැනීමට පහත විධානයේ `https://example.com/` වෙනුවට පරීක්ෂා කිරීමට අවශ්‍ය පිටුවේ URL එක යොදන්න.

```sh
python3 -m lothscan https://example.com/ --format json
```

## අවශ්‍ය නම් LOTHSCAN ස්ථාපනය කරමු

`python3 -m lothscan` වෙනුවට `lothscan` විධානය භාවිත කිරීමට කැමති නම්, ව්‍යාපෘතියේ ප්‍රධාන ෆෝල්ඩරය තුළ පහත විධානය ක්‍රියාත්මක කරන්න.

```sh
python3 -m pip install .
```

## ව්‍යාපෘතියේ පරීක්ෂණ ධාවනය කරමු

මෙම පරීක්ෂණ සඳහා අන්තර්ජාල සම්බන්ධතාවක් අවශ්‍ය නොවේ.

```sh
python3 -m unittest discover -s tests -v
```
