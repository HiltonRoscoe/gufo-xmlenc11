# gufo-xmlenc11

gUFO specification ontology of [XML Encryption Syntax and Processing Version 1.1](https://www.w3.org/TR/2013/REC-xmlenc-core1-20130411/), W3C Recommendation 11 April 2013.

Namespace: `https://hiltonroscoe.com/ns/gufo/xmlenc#`

Prefix: `xmlenc`

The Recommendation is the document (`xmlenc:XmlEncryptionRecommendation`). A ciphertext value is a quality (`xmlenc:CiphertextValue`) and uses `gufo:hasQualityValue`. The encryption is an event (`xmlenc:Encryption`). The ciphertext is not that event. Cipher algorithms are citations of other specifications. They are recorded. They are not OWL implementations of RSA, AES, SHA, or the other algorithms.

The encrypted-data element aligns with `xml1:Element`. It is not a subclass of an XML document. There is no document class in this namespace. XML Signature 1.1 is imported at `657750ebe802879ee703da6aae7b1589ebc253cb` (`https://hiltonroscoe.com/ns/gufo/xmldsig#`). Its classes are not redeclared. Canonicalization is the imported event. It is not a document.

A classifying class is a `gufo:Type`. It is not a `gufo:AbstractIndividualType` and not a subclass of the individual it classifies. This ontology uses no structures class. It does not import `https://hiltonroscoe.com/ns/gufo/xsdstr#components`, does not load `ontology/components.ttl`, and does not union that file with `ontology/validation.ttl`. The repaired components document is `8382c64c0db3ab3e34429a59ae107d6497d73014`. The older pin `77beeda9d0cd3df1c685ccb9f5488ac4672c5889` is not imported for that module. The validation-run class is not declared here.

The clause map is `docs/clause-map.md`.

Event-B reads the same edition. `eventb/encryption/` is the encryption event and `eventb/decryption/` is the decryption event. Camille text is the source. `eventb/encryption-coverage.ttl` and `eventb/decryption-coverage.ttl` register those rows. `eventb/behavioral-coverage.ttl` registers every other clause. The registries import `https://hiltonroscoe.com/ns/gufo/eventb-coverage#` and leave the reasoned modules as they are. Markup, XML Signature 1.1, and XSD structures stay on their own developments. XML Signature's Event-B merge is `9a62228baf431e27b09ba6b7b1c9187d5956a08a`. A formula the Event-B fragment rejects is copied into the registry.

```bash
./mvnw test
```

Sibling checkouts named by `ci/upstream.lock` must sit next to this repository, or `GUFO_SIBLINGS` must point at their parent directory.
