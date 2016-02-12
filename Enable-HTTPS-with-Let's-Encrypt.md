---
**If you are seeing message, this means that this page is not actively maintained anymore.**<br>
**Please refer to [the wiki of The Lounge](https://github.com/thelounge/lounge/wiki/) for up-to-date information.**

---


To enable HTTPS in the easiest way, use [Let's Encrypt](https://letsencrypt.org/).

```
git clone https://github.com/letsencrypt/letsencrypt
cd letsencrypt/
./letsencrypt-auto certonly --standalone --email you@email.com -d domain.com -d www.domain.com
```

Follow the instructions, and you should have your new certificate (remember to set an alarm for a few days before the date it tells you, to update your certificates).

Finally, edit your shout config, enable HTTPS support, add the file "privkey.pem" as the key, and add the "fullchain.pem" as the certificate. (Bear in mind that Let's Encrypt will create your `/etc/letsencrypt` folder as root, so you might have to change the owner to the user that runs shout).