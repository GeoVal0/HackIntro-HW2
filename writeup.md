## Dagobah

First of all, i scanned the QR code that i found outside the amphitheater and got this link ```otpauth://totp/Dagobah%20BBS:masteryoda?secret=ENLEAZBTOJESIVDIMVDGC5DIMVZD6IJD&issuer=Dagobah%20BBS```. 

Then, i connected via netcat and tried to login using as username ```masteryoda``` and as password ```ENLEAZBTOJESIVDIMVDGC5DIMVZD6IJD``` with no success.

While investigating the TOTP, found out that ```ENLEAZBTOJESIVDIMVDGC5DIMVZD6IJD``` is base32-encoded, so i used an online decoder (https://emn178.github.io/online-tools/base32_decode.html) and got ```#V@d3rI$TheFather?!#``` as the output. Again, i tried to login using the same username and the new password that i could have possibly just discover, but with no success this time too.

After spending a lot of time trying to understand what is going on, i watched carefully the QR code i had scanned earlier. It was not a regular QR code, but an Aztec QR code. Those QRs have the "bullseye" in the center and three corner squares, just like every QR code.

I uploaded the QR in an online decoder (https://zxing.org/w/decode.jspx) and finally was able to discover the password ```	
$tr0ng+h3ForceIS!456123789```. Successful login this time, but i needed an OTP code to get the flag. I noticed that every time i was connecting to the service, the timestamp was different and completely random, so i had to write a python script that generates the OTP code based on the timestamp of the server and the previous secret, which is used as seed.


```
import pyotp
from email.utils import parsedate_to_datetime

secret = 'ENLEAZBTOJESIVDIMVDGC5DIMVZD6IJD'                 # shared seed between server and user so the generated OTP is valid
totp = pyotp.TOTP(secret)

server_time_str = "Sun, 12 Jan 2025 09:50:45 +0000"         # paste the exact timestamp the server prints each time
server_timestamp = parsedate_to_datetime(server_time_str).timestamp()

print(f"OTP: {totp.at(server_timestamp)}")                  # generates 3 OTP codes because im not fast enough to send the right
print(f"OTP +30s: {totp.at(server_timestamp + 30)}")        # OTP inside the 30 sec window that each code is valid for
print(f"OTP +60s: {totp.at(server_timestamp + 60)}")
```

In order to get the flag, i needed to connect to the shell server, copy the timestamp, paste it to the above script, wait for Yoda to finish drawing, run the script, enter username ```masteryoda``` password ```$tr0ng+h3ForceIS!456123789``` and type in the correct OTP. After a few tries with the OTP, i finally got the flag ```do_or_do_not_there_is_no_try_6eBb8aB0A277C57e```