Olulised turvanõuded ID-kaardi kasutamiseks, https://www.id.ee/index.php?id=30250

Rakendus uurimiseks, kuidas sirvikud ID-kaardiga autentimisel puhverdavad PIN1 ja isikutuvastuse serti.

Node.js rakendus - HTTPS server, millel on isetehtud CA poolt väljastatud sert.

HTTPS serverisse on paigaldatud ka ID-kaardi vahesert ja SK juursert.

Vahesert: Väljastaja: ESTEID-SK 2015
organizationIdentifier = NTREE-10747013
C = EE
CN = ESTEID-SK 2015
O = AS Sertifitseerimiskeskus
https://www.sk.ee/upload/files/ESTEID-SK_2015.pem.crt

Windows Powershell-ga serdi allalaadimine SK veebilehelt:

(new-object System.Net.WebClient).DownloadFile('https://www.sk.ee/upload/files/ESTEID-SK_2015.pem.crt','ESTEID-SK_2015.pem.crt')

SK juursert: Väljaandja:
E = pki@sk.ee
CN = EE Certification Centre Root CA
O = AS Sertifitseerimiskeskus
C = EE
https://www.sk.ee/upload/files/EE_Certification_Centre_Root_CA.pem.crt

https://www.sk.ee/Repositoorium/SK-sertifikaadid/juursertifikaadid

Kasutame küll:
1) TLS ümberkätlust (renegotiation)
2) OpenSSL parameetrit SSL_OP_NO_SESSION_RESUMPTION_ON_RENEGOTIATION
kuid neil ei ole mõju.

Samuti ei ole mõju saki ega sirviku ühe akna sulgemisel sulgemisel. Sirvik tuleb sulgeda täielikult, s.t kõik aknad.

SSL_OP_NO_SESSION_RESUMPTION_ON_RENEGOTIATION

https://nodejs.org/api/https.html#https_https_createserver_options_requestlistener

https://nodejs.org/api/tls.html#tls_tls_createsecurecontext_options

https://nodejs.org/api/crypto.html#crypto_openssl_options

SSL_OP_NO_SESSION_RESUMPTION_ON_RENEGOTIATION 	Instructs OpenSSL to always start a new session when performing renegotiation.

https://github.com/nodejs/node/issues/2259

https://medium.com/@sevcsik/authentication-using-https-client-certificates-3c9d270e8326

Andrise õpetus: https://gist.github.com/andris9/1132553/46058155112309a75c54248ca7905c3490c05a4c



