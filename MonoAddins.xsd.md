More information can be found at Mono.Addins' Description Models [XML Manifest](https://github.com/mono/mono-addins/wiki/Description-models#xml-manifest) page. A request for a standard XSD document has been made on Mono.Addins' project page, [Issue #125](https://github.com/mono/mono-addins/issues/125)

### Generators
* https://www.liquid-technologies.com/online-xml-to-xsd-converter
* https://www.freeformatter.com/xsd-generator.html

## MonoAddins.xsd

```xml
<?xml version="1.0" encoding="utf-8"?>
<xs:schema id="MonoAddins"
    attributeFormDefault="unqualified"
    elementFormDefault="qualified"
    targetNamespace="https://github.com/mono/mono-addins/MonoAddins.xsd"
    xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Addin">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Runtime">
          <xs:complexType>
            <xs:sequence>
              <xs:element maxOccurs="unbounded" name="Import">
                <xs:complexType>
                  <xs:attribute name="Assembly" type="xs:string" use="required" />
                </xs:complexType>
              </xs:element>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
        <xs:element maxOccurs="unbounded" name="ExtensionPoint">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="ExtensionNode">
                <xs:complexType>
                  <xs:attribute name="Name" type="xs:string" use="required" />
                  <xs:attribute name="ObjectType" type="xs:string" use="required" />
                </xs:complexType>
              </xs:element>
            </xs:sequence>
            <xs:attribute name="Path" type="xs:string" use="required" />
          </xs:complexType>
        </xs:element>
        <xs:element maxOccurs="unbounded" name="Extension">
          <xs:complexType>
            <xs:attribute name="Path" type="xs:string" use="required" />
          </xs:complexType>
        </xs:element>
      </xs:sequence>
      <xs:attribute name="namespace" type="xs:string" use="required" />
      <xs:attribute name="id" type="xs:string" use="required" />
      <xs:attribute name="version" type="xs:decimal" use="required" />
      <xs:attribute name="isroot" type="xs:boolean" use="required" />
      <xs:attribute name="compatVersion" type="xs:decimal" use="required" />
    </xs:complexType>
  </xs:element>
</xs:schema>
```
