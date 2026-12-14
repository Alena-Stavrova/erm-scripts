# Ermenrich Automated Orders Suite

This repository contains test scripts for automated orders on Ermenrich websites (https://eu.ermenrich.com/). The script picks a random SKU from an item list, types it into a searchbox, puts it in the basket, fills the order form, selects random delivery and payment options and sends an order.

Countries:

BG <img width="16" height="11" alt="BG flag" src="https://bg.levenhuk.com/upload/uf/914/ailuas7wc7b4u7esam52hmkb9k92qary/BG.svg"> |  CZ <img width="16" height="11" alt="CZ flag" src="https://cz.levenhuk.com/upload/uf/aae/3xkmguzh9wbv2rf1tihnbrwqe2g7opub/CZ.svg"> | DE <img width="16" height="11" alt="DE flag" src="https://de.levenhuk.com/upload/uf/c3d/0g1sijegx0japf8h3xrmfwe38yhzncs4/DE.svg"> | ES <img width="16" height="11" alt="ES flag" src="https://es.levenhuk.com/upload/uf/240/7xfauisyvrj1lvq4xo6ez8edulm4jx1b/ES.svg" /> | EU <img width="16" height="11" alt="EU flag" src="https://eu.levenhuk.com/upload/uf/3c6/mjgpqapw7zairhbqam8ti91z8koanis2/EU.svg" /> | HU <img width="16" height="11" alt="HU flag" src="https://hu.levenhuk.com/upload/uf/fd6/ff08i0019151736dcl9fx7y8gn4pizdv/HU.svg" /> | IT <img width="16" height="11" alt="IT flag" src="https://it.levenhuk.com/upload/uf/902/r191twfwccz3c5yrbdkt32r19fi4trzz/IT.svg"> | PL <img width="16" height="11" alt="PL flag" src="https://pl.levenhuk.com/upload/uf/004/b9fnsrp8csujk4mh0bnf0a3ykokyzm7d/PL.svg"> |  RU <img width="16" height="11" alt="RU flag" src="https://levenhuk.ru/upload/uf/fd4/050df7ad13b5gwj4zuqn2n558vhfatkd/Russia.svg">  (9 / 9)

## Prerequisites / Requirements

- **Python 3.7 or higher** – [Download Python](https://www.python.org/downloads/)
- **Google Chrome browser** – latest version recommended
- **ChromeDriver** – matching your Chrome version (see below)

### ChromeDriver Setup

This script requires ChromeDriver to control the Chrome browser.

1. **Check your Chrome version**: Open Chrome, go to `chrome://settings/help`
2. **Download ChromeDriver**: Visit [https://chromedriver.chromium.org/downloads](https://chromedriver.chromium.org/downloads) and download the version matching your Chrome
3. **Place ChromeDriver**: 
   * Either put `chromedriver.exe` in a folder that's in your system PATH
   * Or place it in the same folder as the Python scripts

**Note**: The scripts assume ChromeDriver is accessible via PATH. If you get a "WebDriver not found" error, you may need to specify the path manually.

I also keep a development log ([DEVLOG.md](https://github.com/Alena-Stavrova/dev-log/blob/main/DEVLOG.md)) where I document my progress, problems, and insights across my projects.
