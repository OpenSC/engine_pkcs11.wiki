# OpenSSL engine for PKCS#11 modules

_engine_pkcs11_ is an implementation of the [OpenSSL](https://www.openssl.org/) [engine interface](https://www.openssl.org/docs/crypto/engine.html).  It is meant to interface the OpenSSL library with PKCS#11 hardware drivers, such as [OpenSC](https://github.com/OpenSC/OpenSC/wiki).

_engine_pkcs11_ uses the [libp11](https://github.com/OpenSC/engine_pkcs11) library to interface with PKCS#11.

### Supported algorithms
* RSA with PKCS#1 padding (CKM_RSA_PKCS)
* ECDSA (when used with OpenSSL 1.0.2 and above)

### License
_engine_pkcs11_ is written by an international team.
It is a free software licensed under a two-clause BSD license:
```
Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:
1. Redistributions of source code must retain the above copyright
   notice, this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright
   notice, this list of conditions and the following disclaimer in the
   documentation and/or other materials provided with the distribution.
```

### Important Links
* [Download](https://github.com/OpenSC/engine_pkcs11/releases) the _engine_pkcs11_ releases
* [Installation](https://github.com/OpenSC/engine_pkcs11/blob/master/README.md) overview
* Important [changes](https://github.com/OpenSC/engine_pkcs11/blob/master/NEWS)
* [Mailing lists](http://sourceforge.net/p/opensc/mailman/)

### Reporting Bugs
Please file bug reports by creating [GitHub issues](https://github.com/OpenSC/engine_pkcs11/issues).