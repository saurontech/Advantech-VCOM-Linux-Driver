include ../Config.mk


all: keys

keys: vcom.pem

# Key generation.
#
# Both the rootCA and the vcom key are ML-DSA-87 post-quantum keys
# (FIPS 204); requires OpenSSL >= 3.5.
#
# The PQC key-exchange group (e.g. X25519MLKEM768 / SecP384r1MLKEM1024)
# is negotiated at runtime by the daemon's TLS stack; no persistent
# key material for it is generated here.

rootCA.key:
	openssl genpkey -algorithm ML-DSA-87 -out $@

rootCA.pem: rootCA.key
	openssl req -x509 -new -nodes -key $^ -days $(CA_DAYS) -out $@ -config ./rootca.conf -addext "basicConstraints=critical,CA:true" -addext "keyUsage=critical,keyCertSign,cRLSign"

vcom.key:
	openssl genpkey -algorithm ML-DSA-87 -out $@

vcom_pub.pem: vcom.key
	openssl pkey -in $^ -pubout -out $@

vcom.csr: vcom_pub.pem vcom.conf
	openssl req -new -key vcom.key -out $@ -config ./vcom.conf

vcom_cert.pem: vcom_pub.pem vcom.csr rootCA.key rootCA.pem
	openssl x509 -req -in vcom.csr -days $(CERT_DAYS) -CAkey ./rootCA.key -CA ./rootCA.pem -force_pubkey vcom_pub.pem -out $@ -CAcreateserial

vcom.pem: vcom_cert.pem vcom.key
	cat $^ > $@

clean:
	rm -f *.pem
	rm -f *.csr
	rm -f *.key
	rm -f *.srl
	rm -f .srl
