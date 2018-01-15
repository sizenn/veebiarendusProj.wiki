# Saidil on sotsiaalvõrgustiku voog
Feed them social pluginiga saab lehele sotsiaalvõrgustiku feed-i panna. Plugini settingutest valisin twitteri, lisasin access tokeni ja access secreti. Plugin seejärel genereeris short code-i mille panin twitter feed lehele

# Google analytics lisamine
Tuli teha google analyticsi lehel kasutaja ja lisada seal lehel oma veebilehe andmed. Siis lisasin wordpressi Google Analytics Dashboard for WP plugini mis tuli veel kokku viia oma google analytics kasutajaga.
![](https://rasmuskiviblog.files.wordpress.com/2017/12/googleanalytics.png?w=656)

# HTTPS ja turvalisus
Panin peale SSL ja https õpetuse järgi: [How To Secure Apache with Let's Encrypt on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04)
Wordpressi settingutes pidi home URL-ile https:// ette panema, muidu ei töötanud.
Vaatasin, et default wordpress kasutajat ei oleks. FTP serverisse autentimiseks kasutan SSH keyd, mille sai lihtsalt paigaldada Digitalocean-i lehel kui veebiserverit taotlesin. 
Lisasin ka basic firewalli õpetuse järgi: [Initial Server Setup with Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04)

# A/B testimine
Lisasin plugini Heatmap for Wordpress. Pidin nende kodulehel registreerima ja oma lehe URL-i sisestama. Sain nendel heatmap plugina ja pidin igal lehel eraldi recordima panna. Nende kodulehel saan näha statistikat.

# Faviconi genereerimine
Võtsin pildi mida tahtsin faviconina kasutada. Pilt tuli panna wordpressis appearance->customize->Site title/tagline/logo->site icon-i alla.

# Varundamine
Varundamiseks maksan Digitalocean-ile, et mu veebisaidist snapshotte tehakse. Nii saan rollbackida kui midagi veebisaidiga juhtub.

# XML sitemaps
Lisasin plugini Google XML sitemaps. https://sizenn.me/sitemap.xml

# RSS feed
Wordpressil on juba sisseehitatud RSS feedi functsionaalsus. Seda saab näha https://sizenn.me/feed

# Galerii
Lisasin wordpressi plugini Photo Gallery by WD. Plugini all tegin uue galerii, kuhu lisasin pexels.com-ist saadud pildid. Ühe nupuvajutusega genereeris plugin mulle shortcode-i mille panin galerii lehele. Mobiilsel seadmel swipedes piltide vahetamine oli pluginisse sisse ehitatud.

# Kontaktivorm koos reCAPTCHA-ga
Lisasin lehele plugini contact form 7. Google recaptcha lehel tuli oma domeen sisestada ja sain site ja secret key-d. Need panin contact->integration-isse ja siis sain kontakti vormi luues lisada ka reCAPTCHA. Shortcode-i lisasin kontakti lehele.

# Võimalus kommenteerida
Lisasin plugini Disqus Conditional Load. Pidin nende lehel registreerima, oma URL-i lisama ja plugin tegi ülejäänud ära.

# Töötav otsing
Otsing tuli koos themega kaasa ja töötas kohe nagu vaja.

#Küljemenüü blogi postitustega
Selle saab theme-i customize valikute alt sisse lülitada.

# Töötav mobiilne vaade
Theme-ga tuli responsiveness kaasa

# 404 leht
Installisin plugini 404page – your smart custom 404 error page. See plugin lubab ükskõik mis lehe 404 leheks määrata. 

# Custom post type
Installisin CPT UI plugini. Sellega sai uue post type teha. Järgmiseks tuli vajutada "get code" nuppu oma custom post type peal ja see kood tuli functions.php-sse pasteda. Nüüd tekkid wordpressi dashboardile custom postituse koht, kus saab neid luua ja muuta.