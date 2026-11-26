# Clause map

XML Encryption Syntax and Processing Version 1.1, W3C Recommendation 11 April 2013.
Namespace `https://hiltonroscoe.com/ns/gufo/xmlenc#`, prefix `xmlenc`.

The document is `xmlenc:XmlEncryptionRecommendation`. A ciphertext value is the quality `xmlenc:CiphertextValue` and uses `gufo:hasQualityValue`. The encryption is the event `xmlenc:Encryption`. The ciphertext is not that event. The encrypted-data element aligns with the XML element. It is not a subclass of an XML document. There is no document class. XML Signature 1.1 is imported at `657750ebe802879ee703da6aae7b1589ebc253cb` and its classes are not redeclared. Cipher algorithms are citations and stay recorded. A classifying class is a `gufo:Type`. This ontology uses no structures class, so it does not import the components module.

| Section | Status | Class or record |
| --- | --- | --- |

| `title` | encoded | `xmlenc:XmlEncryptionRecommendation` |
| `w3c-recommendation-11-april-2013` | encoded | `xmlenc:XmlEncryptionRecommendation` |
| `abstract` | encoded | `xmlenc:XmlEncryptionLanguage` |
| `sotd` | recorded | The status section names the Recommendation track and the patent policy. The publication is xmlenc:XmlEncryptionRecommendation. The status section adds no encryption class. |
| `toc` | recorded | The table of contents is navigation. It states no encryption class. |
| `sec-Introduction` | encoded | `xmlenc:XmlEncryptionRecommendation` |
| `sec-Editorial` | encoded | `xmlenc:EncryptionApplication` |
| `sec-Design` | recorded | The design philosophy explains granularity and super-encryption. The element is xmlenc:EncryptedDataElement and the ciphertext is the quality xmlenc:CiphertextValue. The philosophy adds no further class. |
| `sec-Versions` | encoded | `xmlenc:EncryptionNamespace` |
| `sec-Acknowledgements` | recorded | The acknowledgements name contributors. They state no encryption class. |
| `sec-Overview` | recorded | The overview introduces the examples that follow. The element those examples illustrate is xmlenc:EncryptedDataElement. |
| `sec-eg-Granularity` | recorded | The granularity overview introduces element, content, and octet encryption. The carrier is xmlenc:EncryptedDataElement. The overview adds no document class. |
| `sec-eg-Element` | recorded | The example replaces one element with xmlenc:EncryptedDataElement. The plaintext classification is xmlenc:PlaintextClassification. The example is not a second element class and not a document. |
| `sec-eg-Element-Content` | recorded | The example replaces element content with xmlenc:EncryptedDataElement. The carrier aligns with the XML element and is not a document. |
| `sec-eg-Element-Content-Character` | recorded | The example encrypts character data inside element content. The carrier is xmlenc:EncryptedDataElement. The character data is not a second class. |
| `sec-eg-Arbitrary-Data` | recorded | The example encrypts arbitrary octets or an XML document. The carrier is xmlenc:EncryptedDataElement. There is no document class in this namespace, and the octets are the ciphertext quality xmlenc:CiphertextValue. |
| `sec-eg-Super-Encryption` | recorded | Super-encryption encrypts an EncryptedData element. The event is still xmlenc:Encryption and the carrier is still xmlenc:EncryptedDataElement. The example adds no second event. |
| `sec-Usage` | recorded | The usage overview introduces encrypted data and encrypted keys. Those elements are xmlenc:EncryptedDataElement and xmlenc:EncryptedKeyElement. |
| `sec-eg-Symmetric-Key` | recorded | The symmetric-key example names a key inside the imported key-information element. The carrier is xmlenc:EncryptedDataElement. The example adds no second key class. |
| `sec-eg-EncryptedKey` | recorded | The example shows an encrypted key, a reference list, retrieval, and a carried key name. The element is xmlenc:EncryptedKeyElement. Retrieval stays on the imported key-information element and is not a second class. |
| `sec-Encryption-Syntax` | encoded | `xmlenc:EncryptionSyntaxElement` |
| `sec-EncryptedType` | encoded | `xmlenc:EncryptedTypeElement` |
| `sec-EncryptionMethod` | encoded | `xmlenc:EncryptionMethodElement` |
| `sec-CipherData` | encoded | `xmlenc:CiphertextValue` |
| `sec-CipherReference` | encoded | `xmlenc:CipherReferenceElement` |
| `sec-EncryptedData` | encoded | `xmlenc:EncryptedDataElement` |
| `sec-Extensions-to-KeyInfo` | recorded | Key information is the imported xmldsig:KeyInfoElement, which is not redeclared. Implementations must support xmlenc:EncryptedKeyElement inside it, and same-document retrieval stays on that imported element. Agreement is xmlenc:AgreementMethodElement. No signature class is redeclared. |
| `sec-EncryptedKey` | encoded | `xmlenc:EncryptedKeyElement` |
| `sec-DerivedKey` | encoded | `xmlenc:DerivedKeyElement` |
| `sec-ds-RetrievalMethod` | recorded | Retrieval of key information is the imported xmldsig:KeyInfoElement. Same-document retrieval is required of that element. This ontology does not redeclare a retrieval class. |
| `sec-ReferenceList` | encoded | `xmlenc:ReferenceListElement` |
| `sec-EncryptionProperties` | encoded | `xmlenc:EncryptionPropertiesElement` |
| `sec-Processing` | recorded | The processing overview names encryption and decryption. Those events are xmlenc:Encryption and xmlenc:Decryption. The overview adds no further class. |
| `sec-Intended-Processing` | recorded | The intended model is the application xmlenc:EncryptionApplication performing xmlenc:Encryption and xmlenc:Decryption. Schema validity of a host document is not required and is not a document class. When element or content plaintext is serialized inside the application, the serialization is still the encryption event. |
| `sec-Type-Parameters` | encoded | `xmlenc:PlaintextClassification` |
| `sec-Processing-Encryption` | encoded | `xmlenc:Encryption` |
| `sec-Processing-Decryption` | encoded | `xmlenc:Decryption` |
| `sec-Processing-XML` | recorded | Encrypting XML is the event xmlenc:Encryption applied to serialized octets. The carrier is xmlenc:EncryptedDataElement. This section adds no document class. |
| `sec-Decrypt-Imp` | recorded | The non-normative decrypt sketch is the event xmlenc:Decryption. The ciphertext read is the quality xmlenc:CiphertextValue. The sketch adds no second event. |
| `sec-Decrypt-Replace-Imp` | recorded | The non-normative replace sketch must yield the same octets as decrypting the element and reparsing the host serialization. That event is xmlenc:Decryption. The XPath note is a citation. Node-set replacement is not a class, and there is no document class. |
| `sec-Serializing-XML` | recorded | Serializing XML before encryption is the imported canonicalization event, not a document class. The encryption remains xmlenc:Encryption. |
| `sec-Default-Namespace-Considerations` | recorded | Default-namespace inheritance during serialization is a constraint on the imported canonicalization event. It is not a second namespace class and not a document. |
| `sec-XML-Attribute-Considerations` | recorded | xml: attributes during serialization are a constraint on the imported canonicalization event. They are not a second attribute class. |
| `sec-Text-Wrapping` | recorded | Text wrapping adds a dummy root so a fragment can be serialized in UTF-8 and then unwrapped. The dummy root is not a document class. The encryption remains xmlenc:Encryption. |
| `sec-Algorithms` | recorded | The algorithms overview introduces identifiers defined by other specifications. Each identifier is a citation. None is an OWL implementation of a cipher. |
| `sec-AlgID` | recorded | Algorithm identifiers are the imported xmldsig:AlgorithmIdentifier. This ontology does not redeclare that class. Requirement levels name which citations an application supports. They are not OWL implementations of those algorithms. |
| `sec-Table-of-Algorithms` | recorded | The table names required and optional algorithm URIs, including Triple DES, AES, RSA-OAEP, ConcatKDF, and SHA-256. Each name is a citation recorded in ontology/citations.ttl. The ciphertext remains the quality xmlenc:CiphertextValue. None of the algorithms is implemented in OWL. |
| `sec-Alg-Block` | recorded | Block encryption algorithms are citations named by xmlenc:EncryptionMethodElement. The ciphertext is xmlenc:CiphertextValue. This section adds no cipher class. |
| `sec-Padding` | recorded | Padding for a block cipher is part of the cited algorithm. The ciphertext is xmlenc:CiphertextValue. The padding steps are not a class. |
| `sec-tripledes-cbc` | recorded | Triple DES in CBC is SP 800-67, cited as xmlenc:citedTripleDes. The identifier sits on xmlenc:EncryptionMethodElement. Triple DES is not implemented in OWL. The ciphertext is the quality xmlenc:CiphertextValue. |
| `sec-AES` | recorded | AES is FIPS 197, cited as xmlenc:citedAes. The identifier sits on xmlenc:EncryptionMethodElement. AES is not implemented in OWL. The ciphertext is the quality xmlenc:CiphertextValue. |
| `sec-AES-GCM` | recorded | AES-GCM is SP 800-38D, cited as xmlenc:citedGcm. The identifier sits on xmlenc:EncryptionMethodElement. GCM is not implemented in OWL. The ciphertext is the quality xmlenc:CiphertextValue. |
| `sec-Alg-Stream` | recorded | No stream cipher is defined here. If a key-size parameter disagrees with the key, the application reports an error. That check is not an OWL cipher. The event remains xmlenc:Encryption. |
| `sec-Alg-KeyDerivation` | recorded | Key derivation algorithms are citations named from xmlenc:DerivedKeyElement. The derived octets are not a second ciphertext class. |
| `sec-ConcatKDF` | recorded | ConcatKDF is SP 800-56A, cited as xmlenc:citedSp80056a. SHA-256 is required and SHA-1 is only for compatibility, both as FIPS 180-3. The hash is not implemented in OWL. The derivation is not an event besides xmlenc:Encryption. |
| `sec-PBKDF2` | recorded | PBKDF2 is PKCS #5, cited as xmlenc:citedPkcs5. It is optional. This ontology does not implement password-based derivation. |
| `sec-Alg-KeyTransport` | recorded | Key transport algorithms are citations named by xmlenc:EncryptionMethodElement. RSA is not implemented in OWL. The transported key is not the encryption event. |
| `sec-RSA-1_5` | recorded | RSA version 1.5 is RFC 3447, cited as xmlenc:citedPkcs1. Support is limited to transporting 192-bit Triple DES keys. RSA is not implemented in OWL. The ciphertext is the quality xmlenc:CiphertextValue. |
| `sec-RSA-OAEP` | recorded | RSA-OAEP is RFC 3447, cited as xmlenc:citedPkcs1. The mask-generation element is omitted when the default applies. RSA-OAEP is not implemented in OWL. The ciphertext is the quality xmlenc:CiphertextValue. |
| `sec-Alg-KeyAgreement` | encoded | `xmlenc:AgreementMethodElement` |
| `sec-DHKeyValue` | recorded | Diffie-Hellman public values are parameters of xmlenc:AgreementMethodElement. The arithmetic is RFC 2631, cited as xmlenc:citedDh. It is not implemented in OWL. |
| `sec-DHKeyAgreement` | recorded | Diffie-Hellman agreement is RFC 2631, cited as xmlenc:citedDh. The element is xmlenc:AgreementMethodElement. Leading-zero and parameter-size checks are not an OWL implementation of the agreement. The encryption remains the event xmlenc:Encryption. |
| `sec-DHKeyAgreementExplicitKDF` | recorded | Explicit key derivation for Diffie-Hellman uses ConcatKDF, cited from SP 800-56A. The function is not implemented in OWL. The element remains xmlenc:AgreementMethodElement. |
| `sec-DHKeyAgreementLegacyKDF` | recorded | Implementations that provide Diffie-Hellman must support the legacy derivation. That function is a citation, not an OWL hash. The element remains xmlenc:AgreementMethodElement. |
| `sec-ECCKeyValue` | recorded | Elliptic-curve public values are parameters of xmlenc:AgreementMethodElement. When curve parameters are explicit, the cofactor is included. The curve arithmetic is not implemented in OWL. |
| `sec-ECDH-ES` | recorded | ECDH-ES must support the P-256 curve from FIPS 186-3, cited as xmlenc:citedFips186, and must implement ConcatKDF. The agreement is not implemented in OWL. The element is xmlenc:AgreementMethodElement and the encryption is the event xmlenc:Encryption. |
| `sec-Alg-SymmetricKeyWrap` | recorded | Symmetric key wrap algorithms are citations. The wrapped key is not a second encryption event. |
| `sec-kw-tripledes` | recorded | Triple-DES key wrap is RFC 3217, cited as xmlenc:citedCmsWrap. Wrapping 168-bit keys is required. The wrap is not implemented in OWL. The ciphertext is the quality xmlenc:CiphertextValue. |
| `sec-kw-aes` | recorded | AES key wrap is RFC 3394, cited as xmlenc:citedAesWrap. Wrapping 128-bit and 256-bit keys is required. The wrap is not implemented in OWL. The ciphertext is the quality xmlenc:CiphertextValue. |
| `sec-Alg-MessageDigest` | recorded | Message digests are citations of FIPS 180-3. SHA-1 is required only for compatibility. The digest is not an OWL hash and not the ciphertext quality. |
| `sec-SHA1` | recorded | SHA-1 is the FIPS 180-3 digest required only for compatibility. The hash is not implemented in OWL. |
| `sec-SHA256` | recorded | SHA-256 is the FIPS 180-3 digest this Recommendation requires. The hash is not implemented in OWL. |
| `sec-SHA384` | recorded | SHA-384 is the FIPS 180-3 digest named as an identifier. The hash is not implemented in OWL. |
| `sec-SHA512` | recorded | SHA-512 is the FIPS 180-3 digest named as an identifier. The hash is not implemented in OWL. |
| `sec-RIPEMD-160` | recorded | RIPEMD-160 is an optional digest, cited as xmlenc:citedRipemd. The hash is not implemented in OWL. |
| `sec-Alg-Canonicalition` | recorded | Canonicalization algorithms serialize XML to the octets that xmlenc:Encryption encrypts. The events are the imported canonicalization classes. They are not redeclared and they are not documents. |
| `sec-Inclusive-Canonicalization` | recorded | Inclusive canonicalization names Canonical XML 1.0 of 15 March 2001 and Canonical XML 1.1 of 2 May 2008. The 2 May 2008 method is the imported inclusive event. The 1.0 method is a citation and is not that event. Neither is a document. |
| `sec-Exclusive-Canonicalization` | recorded | Exclusive XML Canonicalization 1.0 of 18 July 2002 is the imported exclusive event. This ontology does not restate the octet procedure and does not declare a second canonicalization class. |
| `sec-Security` | recorded | The security overview introduces the considerations that follow. It does not add a class beside xmlenc:Encryption and xmlenc:CiphertextValue. |
| `sec-chosen-ciphertext-attacks` | recorded | Chosen-ciphertext attacks are guidance about xmlenc:Encryption and xmlenc:Decryption. The attack steps are not a cipher class. |
| `sec-edata-attacks` | recorded | Attacks on encrypted data are guidance about the quality xmlenc:CiphertextValue. They are not an OWL implementation of a cipher. |
| `sec-bleichenbacher-attack` | recorded | The attack on PKCS #1 v1.5 key transport is a citation of that risk. RSA is not implemented in OWL. The encrypted key remains xmlenc:EncryptedKeyElement. |
| `sec-backwards-compatibility-attacks` | recorded | Backwards-compatibility attacks are guidance about algorithm identifiers that remain citations. They add no cipher class. |
| `sec-Sign-with-Encrypt` | recorded | Signing and encrypting together uses the imported signing event and xmlenc:Encryption. The signature classes are not redeclared. This section adds no document class. |
| `sec-InformationRevealed` | recorded | Information revealed by an encrypted element is guidance about xmlenc:EncryptedDataElement. It adds no second element class. |
| `sec-Nonce` | recorded | A nonce or initialization vector is a parameter of the cited cipher. It is not a second ciphertext quality. |
| `sec-Denial` | recorded | Denial of service is guidance for xmlenc:EncryptionApplication. It is not a second application class. |
| `sec-Unsafe-Content` | recorded | Unsafe content after decryption is guidance for xmlenc:Decryption. It is not a document class. |
| `sec-Errors` | recorded | Error messages are application behavior of xmlenc:EncryptionApplication. The message text is not a class. |
| `sec-TimingAttacks` | recorded | Timing attacks are guidance about xmlenc:Encryption and xmlenc:Decryption. They are not an OWL cipher. |
| `sec-cbcBlockEncryptionAttacks` | recorded | CBC vulnerabilities are guidance about the cited block ciphers. AES and Triple DES are not implemented in OWL. The ciphertext remains the quality xmlenc:CiphertextValue. |
| `sec-Conformance` | encoded | `xmlenc:EncryptionApplication` |
| `sec-MediaType` | recorded | The media type names data whose root element is encryption syntax. There is no document class. The carrier is xmlenc:EncryptedDataElement. |
| `sec-MediaType-Introduction` | recorded | The media-type introduction names application/xenc+xml. The root element is encryption syntax. There is no document class. |
| `sec-MediaType-Registration` | recorded | The application/xenc+xml name is used only when the root element is from the encryption namespace. That element is xmlenc:EncryptionSyntaxElement. The registration is not a document class. |
| `sec-Schema` | encoded | `xmlenc:encryptedDataElementDeclaration` |
| `sec-xsdSchema` | encoded | `xmlenc:encryptedDataElementDeclaration` |
| `sec-rngSchema` | recorded | The RELAX NG schema is an alternative spelling of the same encrypted-data element. The element declaration this ontology uses is xmlenc:encryptedDataElementDeclaration. RELAX NG is not a second declaration class. |
| `reserved-algorithm-identifiers` | recorded | Reserved identifiers name algorithms with no implementation requirement. They are citations. They are not OWL implementations. |
| `sec-kw-aes-with-pad` | recorded | AES key wrap with padding is RFC 5649, cited as xmlenc:citedAesWrapPad. The identifiers are reserved. The wrap is not implemented in OWL. |
| `references` | recorded | The references annex points at the normative and informative lists. Each cited publication is recorded in ontology/citations.ttl. The annex adds no encryption class. |
| `normative-references` | recorded | The normative references name the editions recorded in ontology/citations.ttl. XML Signature 1.1 is imported. Algorithms stay citations. Structures is cited and not imported. |
| `informative-references` | recorded | The informative references include the requirements note and earlier material recorded in ontology/citations.ttl. They are not a second encryption class. |
