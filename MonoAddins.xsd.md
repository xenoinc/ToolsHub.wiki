More information can be found at Mono.Addins' Description Models [XML Manifest](https://github.com/mono/mono-addins/wiki/Description-models#xml-manifest) page. A request for a standard XSD document has been made on Mono.Addins' project page, [Issue #125](https://github.com/mono/mono-addins/issues/125)

### Generators
* https://www.liquid-technologies.com/online-xml-to-xsd-converter
* https://www.freeformatter.com/xsd-generator.html

## MonoAddins.xsd

```xml
<?xml version="1.0" encoding="utf-8"?>
<xs:schema id="MonoAddins"
    targetNamespace="https://github.com/mono/mono-addins/MonoAddins.xsd"
    elementFormDefault="qualified"
    xmlns="https://github.com/mono/mono-addins/MonoAddins.xsd"
    xmlns:mstns="https://github.com/mono/mono-addins/MonoAddins.xsd"
    xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="Addin">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="Runtime">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="Import">
                <xs:complexType>
                  <xs:simpleContent>
                    <xs:extension base="xs:string">
                      <xs:attribute type="xs:string" name="Assembly"/>
                    </xs:extension>
                  </xs:simpleContent>
                </xs:complexType>
              </xs:element>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
        <xs:element name="ExtensionPoint">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="ExtensionNode">
                <xs:complexType>
                  <xs:simpleContent>
                    <xs:extension base="xs:string">
                      <xs:attribute type="xs:string" name="Name"/>
                      <xs:attribute type="xs:string" name="ObjectType"/>
                    </xs:extension>
                  </xs:simpleContent>
                </xs:complexType>
              </xs:element>
            </xs:sequence>
            <xs:attribute type="xs:string" name="Path"/>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
      <xs:attribute type="xs:string" name="Namespace"/>
      <xs:attribute type="xs:string" name="Id"/>
      <xs:attribute type="xs:float" name="Version"/>
      <xs:attribute type="xs:string" name="IsRoot"/>
      <xs:attribute type="xs:float" name="CompatVersion"/>
    </xs:complexType>
  </xs:element>
</xs:schema>
```
