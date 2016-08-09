Welcome to the Scrappy wiki!


# Overview
Scrappy [version 1.0](https://github.com/chouwong/Scrappy/releases/tag/v1.0) is an auto sender tool for [LINE: ディズニー ツムツム](http://www.disney.co.jp/games/dtt.html), Disney Tsum Tsum Japan version only, scripted using [AutoHotKey](https://www.autohotkey.com/). The script was originally written by OhBoy and it is a modified version of OhBoy script.

Scrappy will start to send hearts down the leader board until end of list reached. It will then scroll up till top of the list and continue send hearts downward. It will stop sending and start to collect coins if end of list reach or after 100 times of page down of the leader board. The cycle then continue to repeat itself.   

While collecting coins. Scrappy claims coins and hearts from mailbox one by one until end of list or no coins to be collected. It only click on the collect button with a small coin icon on the top right and ignore those without the icon. 

# Instruction
* Press F12 to start sending hearts downward. 
* Press F9 to start collect coins and then back to send hearts. 
* Press ESC to stop Scrappy running.

# Replacing the Image
All the images are in the image folder inside the Scrappy script. Have a look at the original image you need to replace, especially the height and width. You can use any imaging tools that support BMP format e.g. Paint. Make sure BS is at the right size, screen dump the image, paste in Paint. Cut the image out just about the same height and width as the original and save as "24bit-bitmap" bmp.

# Tuning the Sensitivity
First you need to download [AutoHotKey](www.autohotkey.com). Once you got AutoHotkey installed, use any text editor e.g. notepad, to change the value. Save the script and then right click on the .ahk file, the one you are editing, choose "Run Script". Do not run the .exe as the .exe does not have the current changes. Test and repeat the process until you are satisfy with the changes. Then right click on the .ahk and choose "Compile Script", it will generate a new .exe and now you can start to use the .exe

# Sensitivity
Sensitivity is a value, range from 0 to 255, aid in considering an image does match. Scrappy search on the screen for a match to the image. Taking imageendoflist as an example. Scrappy suppose to do an identical search. An exact match will make Scrappy scrollup all the way back to top of the list. But the combination of hardware and software (driver in this case) make the presentation of the same image a slightly different. Hence sensitivity comes into play. A value of 0 means exact match, the higher the value the more tolerate it is.

Putting this into a real life scenario. Tom is a guy with glasses. There is a place only Tom can get into. If security guard Sec follows the rule and only allows Tom to enter, that is sensitivity 0. But what if Sec allows any guys that wear glasses to enter, that will be sensitivity of 100 maybe. If Sec allow any male to get into, that is sensitivity of 150. Any human being can get in, that may be sensitivity of 255. 

# Troubleshooting
1. Scrappy does not send heart till end of list reached. To make sure it is imageendoflist.bmp causing the problem, you can do the following simple test
 1. Rename imagendoflist.bmp to imageendoflist.bak.bmp.
 1. Copy imageranking.bmp to imageendoflist.bmp.
 1. Run Scrappy and see if it reach end of list.