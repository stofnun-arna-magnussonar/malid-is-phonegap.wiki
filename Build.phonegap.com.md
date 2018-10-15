Upplýsingar um byggingu forrits á http://build.phonegap.com

# Android
## .keystore skrá búin til

Til að byggja framleiðslusmíð þarf að leggja til .keystore skrá.

`keytool -genkey -v -keystore malid_app.keystore -alias malid_app -keyalg RSA -keysize 2048 -validity 10000`

[Nánari upplýsingar](http://docs.phonegap.com/phonegap-build/signing/android/)

malid_app.keystore skráin er því næst hlaðið upp á build.phonegap.com