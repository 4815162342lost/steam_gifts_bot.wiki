Welcome to the steam gifts bot wiki!

Program Written on Python3.

#### Description
Bot for https://www.steamgifts.com/

#### Requirements
python 3. And "beep" on Linux. (sudo apt install beep)

#### Requirements modules for Python (for Windows)
time, requests, random, bs4, os, json, platform, re, sys, subprocess, datetime

#### Requirements modules for Python (for Linux)
all windows-modules + notify2, gi

#### Program settings
Edit settings.txt file. 1 -- enable, 0 -- disable.
* giveaways_from_banners enter to "big" giveaways (often from developers)
* whishlist -- enter to giveaways from your steam wishlist ( https://www.steamgifts.com/giveaways/search?type=wishlist )
* search_list -- enable or disable search list
* random_list -- enter to random giveaways. If it disable, sleep after wishlist or searchlist.
* steam_companion_bot -- enable or disable https://steamcompanion.com/gifts/ bot

#### Before starting
1. Change os.chdir("/home/vodka/scripts/python/steam_gifts/")" on 12 line to your directory. (For example to C:\Python34\Scripts\Steam_gifts\)

2. Edit "search.txt" according to your desire. **WARNING!** Only utf-8 encoding. Use [Notepad++](https://notepad-plus-plus.org/download/v6.9.2.html) on Windows

3. Edit cookie.txt. For show cookies you may use [view-cookies](https://addons.mozilla.org/ru/firefox/addon/view-cookies/) for Firefox or find instruction on google for you browser

4. Edit your browser headers on user_agent.txt. You may show you header by http://www.procato.com/my+headers/ . You must edit file every time when your browser was updated or you change OS

5. Insert link to bad_giveaways_link.txt for adding giveaways to blacklist

6.  Add game names in black_list_games_name.txt for adding games on blacklist. Copy game name from staemgifts site. Game name on file must match on 100% with steam-gifts site

7. If you want to use steam companion bot, write you cookies to steam_companion_cookies.txt


#### Program main idea: 
1. Firstly bot enter giveaways grom your steam wishlist (if enable)

2. After bot search giveaways from search list (search.txt)

3. In end, bot enter to all giveaways from main page

4. If coins not enough, bot go to sleep near 1 hour
