Welcome to the steam gifts bot wiki!

Program is Written in Python3.

#### Description
Bot for https://www.steamgifts.com/

#### Requirements
python 3
"Beep" utility on Linux (sudo apt install beep)

#### Requirements modules for Python (for Windows)
time, requests, random, bs4, os, json, platform, re, sys, subprocess, datetime

**WARNING!** Some modules are a standard python 3 modules and not needed to install (for example time, random, os, json, platform, re, sys, subprocess).

#### Requirements modules for Python (for Linux)
All windows-modules + notify2, gi

use `pip3 install requests bs4 datetime notify2 gi`

#### Program settings
Edit settings.txt file. 1 -- is enable, 0 -- is disable.
* giveaways_from_banners enter to "big" giveaways (often from developers)
* whishlist -- enter to giveaways from your steam wishlist ( https://www.steamgifts.com/giveaways/search?type=wishlist )
* search_list -- enable or disable search list (search.txt file)
* random_list -- enter to random giveaways.
* steam_companion_bot -- enable or disable https://steamcompanion.com/gifts/ bot (Temporally site are not working)

#### Before starting
1. Change os.chdir("/home/vodka/scripts/python/steam_gifts/")" on 12 line to your directory. (For example to C:\Python34\Scripts\Steam_gifts\)

2. Edit "search.txt" according to your desire. **WARNING!** Only utf-8 encoding. Use [Notepad++](https://notepad-plus-plus.org/download/v6.9.2.html) on Windows

3. Edit cookie.txt. For show cookies you may use [view-cookies](https://addons.mozilla.org/ru/firefox/addon/view-cookies/) for Firefox or find instruction on google for your browser

4. Edit your browser headers on user_agent.txt. You may show you header by http://www.procato.com/my+headers/ . You must edit file every time when your browser was updated or your will change OS

5. Insert link to bad_giveaways_link.txt for adding giveaways to blacklist

6.  Add game names on black_list_games_name.txt for adding games to blacklist. Copy game name from staemgifts site. Name of game  on file must match on 100% with steam-gifts site

7. If you want to use steam companion bot, write you cookies to steam_companion_cookies.txt


#### Program main idea: 
1. Firstly bot enter giveaways grom your steam wishlist (if enable)

2. After bot search giveaways from search list (search.txt)

3. In end, bot enter to all giveaways from main page

4. If coins not enough, bot go to sleep near 1 hour
