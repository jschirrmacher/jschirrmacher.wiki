# Adventures with my new internet router

After my partner [Christiane](https://www.linkedin.com/in/cgerigk) and me decided to finally shut down our common company, Justso GmbH, it was my part to handle all technical issues. Since the Internet access in our home office was running on the company, a new contract was needed. I decided to use "GigaZuhause 250 Kabel" from Vodafone.

After a few days, the new internet router, a so called "Vodafone Station" (actually a [CGA6444VF](https://www.vodafone.de/downloadarea/CGA6444VF-DMS3-CTC-25-593_v2.0_German_public_20210511_hw.pdf)) arrived and I managed to connect it to the cable very easily. Even connection to the router via the pre-configured WLAN was easy. And, even better, they finally managed to have different passwords for each new router! The only difficulty was recognizing the very small printed password on the slip of paper provided.

Now, I wanted to change the WLAN password to the one I used with the old router, to be able to keep the downtime of all connected devices as small as possible.

Regrettably, the "change password" function had a kind of enforcement of "strong" passwords. At least, to enforce passwords it _thinks_ are strong. Like many others, the developers at Vodafone seems to think, that it would help to have characters of different groups (capital letters, numbers, some special characters) in my password. Well, no problem for me, my password contains such characters.

However, it is quite a long password. After entering the first few characters, the system showed the "quality" of the password increase continuously. Especially, as the first characters from other groups arrived, the quality went from red to yellow to green!

But suddenly the quality was displayed red again! What happened? I've entered more than 16 characters! Good password quality seems not to be possible with length. At least, according to the developers at Vodafone. Password length restrictions always make me wonder, if the [password is stored in clear text](https://stackoverflow.com/a/2094723/1950957). (Later, I found out, that exactly this is the case: it is possible to look up the password later just be clicking on a switch in the user interface). 

![Facepalming Captain Picard](https://gifimage.net/wp-content/uploads/2017/10/captain-picard-facepalm-gif-13.gif)

I searched the internet, and found some Vodafone forum entries regarding this issue. Or, to be more exact, it was an [older (about 1 year) entry](https://forum.vodafone.de/t5/Ger%C3%A4te/Wi-Fi-6-Station-WLAN-Passwort-angeblich-zu-schwach/m-p/2838709#M200227), and it was only 10 characters. It seems that this problem was even worse, and they actually decided to do something, but found it sufficient to increase from 10 to 16 characters.

But, even more suddenly, at without no warning, my internet access got lost! The router went into a mode with all LEDs blinking in a nice pattern. After careful reading of the printed user manual, I found out that Vodafone initiated an automatic firmware update. Fortunately, it was completed after about 10 minutes.

Now the length restriction was obviously abolished. But my password also did contain blanks, to make the parts easier to remember. And blanks seem to be not expected by the password validator - it still rejected the password.

![Even more facepalms](https://www.icegif.com/wp-content/uploads/facepalm-icegif-1.gif)

I remembered the said forum entry to contain an answer from someone who wrote a script that, copied to the browser's web developer console, changes the password just after the validation and before sending it to the router. Such a luck, that Vodafone developers not only know much about password security, but also not much about securing form input.

The password still can be seen in the router's user interface at any time, and so is still stored in clear text...