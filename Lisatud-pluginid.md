# Saidil on sotsiaalvõrgustiku voog
Feed them social pluginiga saab lehele sotsiaalvõrgustiku feed-i panna. Plugini settingutest valisin twitteri, lisasin access tokeni ja access secreti. Plugin seejärel genereeris short code-i mille panin twitter feed lehele

# Google analytics lisamine
Tuli teha google analyticsi lehel kasutaja ja lisada seal lehel oma veebilehe andmed. Siis lisasin wordpressi Google Analytics Dashboard for WP plugini mis tuli veel kokku viia oma google analytics kasutajaga.
![](https://rasmuskiviblog.files.wordpress.com/2017/12/googleanalytics.png?w=656)

# HTTPS ja turvalisus
Panin peale SSL ja https õpetuse järgi: [How To Secure Apache with Let's Encrypt on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04)
Wordpressi settingutes pidi home URL-ile https:// ette panema, muidu ei töötanud.
Vaatasin, et default wordpress kasutajat ei oleks. FTP serverisse autentimiseks kasutan SSH keyd, mille sai lihtsalt paigaldada Digitalocean-i lehel kui veebiserverit taotlesin. 
Lisasin ka basic firewalli. [Initial Server Setup with Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04)