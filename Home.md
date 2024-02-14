Welcome to the steam gifts bot wiki!
Program is Written in Python3.

#### Installation
There are 2 ways available for installation on Linux: via **git clone** and **deb-package** for Debian-based distros. Warning: tested only on Ubuntu 18.04+

#### Requirements
We need Python 3.6+. Earlier version of python is not supported due to f-strings and etc.
"Beep" utility on Linux (sudo apt install beep)

#### Requirements additional modules for Python on Windows
requests, bs4

#### Requirements additional modules for Python on Linux
notify2, gi, requests, bs4
```
sudo apt install python3-gi python3-notify2 python3-requests python3-bs4
```

#### Very important steps before installation
Firstly, you need save your browser user-agent.<br>
Please, visit http://www.procato.com/my+headers/ website and save your **User-Agent**.<br> For example: _Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:66.0) Gecko/20100101 Firefox/66.0_<br>

Secondary, you should extract steamgifts cookie. <br>For extract cookies you can use [cookie-editor](https://addons.mozilla.org/en-US/firefox/addon/cookie-editor/) for Firefox or find instruction on google for your browser. We need **PHPSESSID** cookie.

#### Installation on Debian-based Linux via apt
You can easy install application via apt as follow:<br>
`wget -O /tmp/sg.deb https://github.com/4815162342lost/steam_gifts_bot/raw/master/create_deb_package_sources/steamgiftsbot.deb`<br>
`sudo apt install /tmp/sg.deb`

After that you should put your **user-agent** and **cookie to** _settings.cfg_ file. Open _settings.cfg_ via any text editor (for example, via **nano**)<br>
`sudo nano /etc/steam_gifts/settings.cfg`<br>
And put **user-agent** and **cookie** to appropriate sections.<br>
And restart systemd-service:<br>
`sudo systemctl restart steam_gifts.service`<br>
Via following command you can activate the service on boot:<br>
`sudo systemctl enable steam_gifts.service`<br>
After starting please, check the logs and make sure that all OK:<br>
`journalctl -u steam_gifts.service -f`<br>

You should wait at least 5 min. No output during several minutes is OK. Script want to sleep after start :-)

#### Manual installation 
Firstly, please, copy the repository:<br>
git clone https://github.com/4815162342lost/steam_gifts_bot<br>
Change the current directory:<br>
`cd steam_gifts_bot`<br>
After that you should put your **user-agent** and **cookie to** _settings.cfg_ file. Open _settings.cfg_ via any text editor (for example, via **nano**)<br>
`sudo nano ./settings.cfg`<br>
And put **user-agent** and **cookie** to appropriate sections.<br>
Finally, you can run the script:<br>
`./sg.py`<br>
Of course you can add the script to autostart via any way. Most good idea -- via systemd-service.
Example (just change paths): https://github.com/4815162342lost/steam_gifts_bot/blob/master/create_deb_package_sources/steamgiftsbot/etc/systemd/system/steam_gifts.service

Just create file **/etc/systemd/system/steam_gifts.service**
Put content above and change paths.
Reload daemons and enable autostart, run service:
```
systemctl daemon-reload
systemctl enable --now steam_gifts.service
```


#### Program settings
Edit settings.cfg file. 1 -- is enable, 0 -- is disable.
* giveaways_from_banners enter to "big" giveaways (often from developers)
* whishlist -- enter to giveaways from your steam wishlist ( https://www.steamgifts.com/giveaways/search?type=wishlist )
* search_list -- enable or disable search list (search.txt file)
* recommended -- enter to giveaways from your steam recommended (https://www.steamgifts.com/giveaways/search?type=recommended )
* random_list -- enter to random giveaways.

#### Before starting
1. Edit "search.txt" according to your desire. **WARNING!** Only utf-8 encoding. Use [Notepad++](https://notepad-plus-plus.org/download/v6.9.2.html) on Windows

2. Enter your cookie to settings.cfg file ([cookies] section). For show cookies you can use [cookie-editor](https://addons.mozilla.org/en-US/firefox/addon/cookie-editor/) for Firefox or find instruction on google for your browser

3. Put your browser headers to settings.cfg file ([user-agent] section). You may show you header by http://www.procato.com/my+headers/ . You must edit file every time when your browser was updated or your will change OS

4. Insert link to bad_giveaways_link.txt for adding giveaways to blacklist

5.  Add game names on black_list_games_name.txt for adding games to blacklist. Copy game name from steamgifts site. Name of game on file must match on 100% with steam-gifts site

#### Program main idea: 
1. Firstly bot enter giveaways from your steam wishlist (if enable)

2. After bot search giveaways from search list (search.txt)

3. In end, bot enter to all giveaways from main page

4. If coins not enough, bot go to sleep near 1 hour
