This collection of frequently asked questions (FAQs) has been compiled from enquiries raised in introductory courses on encoding Greek and Neo-Latin texts in TEI at the Ruhr University Bochum and the Freie Universität Berlin since 2021. Thanks to all course participants who have thus contributed to this collection. The FAQs may be further augmented by the working groups involved in building NeoLatDraCor.  
## General FAQs
### How should I name my file?
The filename consists of the author’s surname and the main title of their comedy. For NeoLatDraCor, we unify the filenames as follows.
- We write filenames completely in lowercase. The words are connected through hyphens.
- We distinguish between v and u.
- We do not give subtitles in the filenames. For instance, it is narssius-gustavus-saucius, not narssius-gustavus-saucius-tragoedia
- We do not give alternative titles in the filenames unless they are necessary to disambiguate. For instance, it is aler-innocentia-victrix, not aler-innocentia-victrix-sive-genovefa.
- Some dramatic titles are structured as follows: “a drama/comedy/tragoedia entitled...”. We shorten these titles in the filenames. For instance, it is knuyt-de-slyterhoven-scornetta, not knuyt-de-slyterhoven-comoedia-salebrosa-atque-lepidissima-cui-titulus-scornetta.
- We may shorten main titles with long participle constructions. For instance, it is besnecker-amicitia, not besnecker-amicitia-usque-ad-aras-necis-non-interrupta.
- For translations, we may shorten the information on the translated author. For instance, it is roterodamus-iphigenia-in-aulide, not roterodamus-euripidis-iphigenia-in-aulide.
### Where may I find the encoding guidelines for DraCor TEI files in general?
All elements used for encoding the plays for DraCor can be found in the DraCor ODD, which includes explanations and examples:  
DraCor (ed.): DraCor ODD. 23.10.2024. Version 1.1.0. [https://www.dracor.org/doc/odd]( https://www.dracor.org/doc/odd) (last access on 21.12.2025).  
DraCor (ed.): DraCor ODD. 12.12.2025. [https://github.com/dracor-org/dracor-schema/blob/main/dracor.odd](https://github.com/dracor-org/dracor-schema/blob/main/dracor.odd). (last access on 21.12.2025).  
### Which characters must be represented by an entity reference in the TEI file?
Refer to the following table:  
| meaning      | character | character entity |  
|--------------|-----------|------------------|  
| less than    | &lt;         | \&lt;             |  
| greater than | &gt;         | \&gt;             |  
| ampersand    | &         | \&amp;            |  
## FAQs on Encoding Metadata
The questions and answers in this subsection pertain to the superordinated element [&lt;teiHeader&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-teiHeader.html).  
### How should I indicate who prepared the file?
The information should be encoded using the element [&lt;respStmt&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-respStmt.html), e.g:  
  
```xml
<respStmt>
<resp>Converted to TEI by </resp>
<persName>forename surname</persName>
<persName>forename surname</persName>
</respStmt>
```
  
For instance, if the TEI file has been encoded by students as part of a teaching project, this is indicated as follows:  
```xml
<respStmt>
<resp>Converted to TEI under the supervision of</resp>
<persName>name of the lecturer</persName>
</respStmt>
<respStmt>
<resp>Converted to TEI by</resp>
<persName>name of the student</persName>
<persName>name of the student</persName>
</respStmt>
```
### How should I encode funding information?
If you encode the TEI file in the context of a funded research project, you may include this information in the [&lt;funder&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-funder.html) element. This element is part of [&lt;titleStmt&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-titleStmt.html). An example from Menander’s _Dyskolos_ (GreekDraCor):  
```xml
        <funder>
          <orgName>Ruhr University Bochum</orgName>
          <name>Forschendes Lernen</name>
          <ref target="https://uni.ruhr-uni-bochum.de/de/forschendes-lernen-0">Funding Line</ref>
          <name>Digitales Lernen in der Philologie</name>
          <ref target="https://www.dekphil.ruhr-uni-bochum.de/dekphil/digitalelehre/digiphil.html.de">Funding Line</ref>
        </funder>
```
Please note that you may only include funding information directly related to creating the TEI file.  
### How should I encode the information on the digital version of the dramatic text on which the TEI file is based?
The information should be encoded using the element [&lt;bibl type="digitalSource"&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-bibl.html). This element is part of [&lt;sourceDesc&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sourceDesc.html).  
  
The availability of the digital version of the dramatic text should be specified using the element [&lt;availability&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-availability.html).  
Note that any text and/or digital version of said text to be published in NeoLatDraCor must be in the public domain or that the copyright owner(s) of the text or its digital version must have granted permission for its publication under the [CC0 licence](https://creativecommons.org/publicdomain/zero/1.0/).  
### How should I encode the information on the printed edition on which the digital version of the text is based which is the basis for the TEI file?
The information should be encoded using the element [&lt;bibl type="originalSource"&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-bibl.html). This element is part of [&lt;sourceDesc&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sourceDesc.html). This specification may follow the element &lt;bibl type="digitalSource"&gt;.  
An example from Macropedius’ *Hecastus*:
```xml
         <sourceDesc>
            <bibl type="digitalSource">
               <ref
                  target="https://www.let.leidenuniv.nl/Dutch/Ceneton/MacropediusHecastus1552.html"
                  >Census Nederlands Toneel (Ceneton)</ref>
               <availability status="free">
                  <p>The editions in the website edited by Antonius Harmsen (Leiden University) are
                     public domain. See https://www.let.leidenuniv.nl/Dutch/Canonisations.html</p>
               </availability>
               <bibl type="originalSource">
                  <author>Georgius Macropedius</author> : <title>Hecastus</title>. In: <author>Henk
                     Giebels</author> , <author>Frans Slits</author>: <title level="m">Georgius
                     Macropedius 1487 - 1558. Leven en werken van een Brabantse humanist</title> .
                     <pubPlace>Tilburg</pubPlace> : <publisher>Stichting Zuidelijk Historisch
                     Contact Tilburg</publisher>
                  <date>2005</date> , <biblScope unit="CD-ROM">De komedies van Macropedius. Latijnse
                     tekst van Omnes Fabulae Comicae</biblScope> . </bibl>
            </bibl>
         </sourceDesc>
```
### The TEI file I am preparing is directly based on a printed text edition. I do not use another digital version of the text. How should I encode the information on the printed text edition on which the TEI file is based?
The information should be encoded using the element [&lt;bibl type="originalSource"&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-bibl.html). This element is part of [&lt;sourceDesc&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sourceDesc.html).  
Note that any (edited) text to be published in NeoLatDraCor must be in the public domain or that the copyright owner(s) of the text edition must have granted permission for its publication under the [CC0 licence](https://creativecommons.org/publicdomain/zero/1.0/).  
### Why should the TEI file include the element &lt;listPerson&gt; if there is already a list of the dramatis personae?
The element [&lt;listPerson&gt;](https://tei-c.org/release/doc/tei-p5-doc/en/html/ref-listPerson.html) is part of the element [&lt;particDesc&gt;](https://tei-c.org/release/doc/tei-p5-doc/en/html/ref-particDesc.html). It encompasses the identifiable speakers within the dramatic text. Consequently, the information provided in the element &lt;listPerson&gt; may differ from the information provided in the list of the dramatis personae. For illustration, characters that do not speak in the drama may be included in the list of the dramatis personae, but are excluded from the element &lt;listPerson&gt;.  
The distinction between the two elements may also be discerned through their respective attributions. The element &lt;listPerson&gt; is part of the element [&lt;teiHeader&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-teiHeader.html), which encompasses metadata and similar information, the element &lt;castList&gt; is part of the element [&lt;front&gt;] (https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html), which encompasses paratexts preceding the dramatic text.  
Most importantly, a speaker ID is assigned to all speaking characters included in the element &lt;listPerson&gt;. When encoding the dramatic text itself, this ID is used to link the speeches to the respective speaking characters. This ensures that a speech is always assigned to the correct character, regardless of whether the speaker information in the text is missing, misspelt, or similar.  
### How should I assign an ID to a speaking character or character group?
The ID should be assigned by adding the attribute [xml:id](https://tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.global.html#tei_att.xml-id) to the elements [&lt;person&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-person.html) or [&lt;personGrp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-personGrp.html).  
The ID should be in lowercase and must not contain spaces. Spaces may be substituted by hyphens.  
### In the dramatic text, different names are used for a speaking character. How should I encode this information?
While only one ID is assigned to such a character, the different names may be listed in the element [&lt;persName&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-persName.html). An example from Macropedius’ _Hecastus_:  
```xml
<person xml:id="panocnus" sex="MALE" role="servus">
 <persName>Panocnus/servus/famulus</persName>
</person>
```
### How should I encode speaking character groups in the element &lt;listPerson&gt;?
Encode character groups using the element [&lt;personGrp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-personGrp.html).  
### How should I encode the sex of a speaking character or character group in the element &lt;listPerson&gt;?
Encode the sex of a character or character group by adding the attribute [sex](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-person.html#tei_att.sex) to the elements [&lt;person&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-person.html) or [&lt;personGrp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-personGrp.html).  
### How may I encode stock characters?
Encode stock characters by adding the attribute [role](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-person.html#tei_att.role) to the elements [&lt;person&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-person.html) or [&lt;personGrp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-personGrp.html). An example from Macropedius’ _Hecastus_:
```xml
<person xml:id="daetrus" sex="MALE" role="coquus">
  <persName>Daetrus</persName>
</person>
```  
Generally, the name of a stock character role is taken from the information given in the paratexts of a drama (see below on the role descriptions).

### How should I sort the attributes to the elements &lt;person&gt; or &lt;personGrp&gt;?
The attributes should be sorted as follows: xml:id, sex, role. Note that the first attribute is necessary for the validation of the TEI file against the DraCor schema while the other two are optional.  
## FAQs on Encoding the Preceding Paratexts of a Dramatic Text
The questions and answers in this subsection pertain to the superordinated element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html).  
### How should I encode paratexts that precede the actual dramatic text?
The preceding paratexts should be encoded using the element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html). Such paratexts may include but are not limited to, the following: title(s), epigraph, imprint, dedication, letter of dedication, letter to the reader, preface, list of the dramatis personae, _argumentum_, or perioche.  
### How should I encode the letter of dedication?
The letter of dedication should be encoded using the element [&lt;div&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-div.html) and adding the attribute [&lt;type&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.typed.html#tei_att.type): &lt;div type="dedication"&gt;. This element is part of the element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html).  
### How should I encode the letter to the reader or the preface?
The letter to the reader or the preface should be encoded using the element [&lt;div&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-div.html) and adding the attribute [&lt;type&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.typed.html#tei_att.type): &lt;div type="preface"&gt;. This element is part of the element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html).  
### How should I encode the _argumentum_ or perioche?
The _argumentum_ or perioche should be encoded using the element [&lt;argument&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-argument.html). This element is part of the element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html). If the element [&lt;argument&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-argument.html) is not allowed at a certain position, use the element [&lt;div&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-div.html) and add the attribute [type](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.typed.html#tei_att.type): &lt;div type="argument"&gt;. This element is part of the element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html).    
### How should I encode the list of the dramatis personae?
The list of the dramatis personae should be encoded using the element [&lt;castList&gt;](https://tei-c.org/release/doc/tei-p5-doc/de/html/ref-castList.html). This element is part of the element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html).    
An example from Macropedius’ *Hecastus*:

```xml
<castList>  
 <pb n="fol. b4r"/>
 <head>
   <lb/>PERSONAE DRAMATIS,<lb/> seu fabulae interlocutores.</head>
  </head>
  <castItem>
    <role>Hecastus,</role>
    <roleDesc>maritus.</roleDesc>
   </castItem>
[…] 
 </castList> 
```
If the list of the dramatis personae is given in columns, provide the individual items in the order in which they are meant to be read (i.e. the first column from top to bottom, then the second from top to bottom, etc.).
### How should I encode the role and the role description provided in the list of the dramatis personae?
The information should be encoded using the elements [&lt;role&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-role.html) and [&lt;roleDesc&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/examples-roleDesc.html) respectively. These elements are part of the element [&lt;castItem&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-castItem.html) which is part of the element [&lt;castList&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-castList.html).  
An example from Macropedius’ *Hecastus*:  
```xml
<castItem>
<role>Hecastus,</role>
<roleDesc>maritus.</roleDesc>
</castItem>
```
### What is the difference between the elements &lt;castList&gt; and &lt;listPerson&gt;?
The element [&lt;castList&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-castList.html) contains the list of the dramatis personae as printed in the text. The element [&lt;listPerson&gt;](https://tei-c.org/release/doc/tei-p5-doc/en/html/ref-listPerson.html) contains all the speaking characters in the drama. Consequently, the information in both elements may differ. For illustration, if the list of the dramatis personae includes characters that do not speak in the drama, those will be excluded from the element &lt;listPerson&gt;. The distinction between the two elements may also be discerned through their respective attributions. The element &lt;listPerson&gt; is part of the element [&lt;teiHeader&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-teiHeader.html), which encompasses metadata and similar information, the element &lt;castList&gt; is part of the element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html), which encompasses paratexts preceding the dramatic text.  
Moreover, a speaker ID is assigned to all speaking characters included in the element &lt;listPerson&gt;. When encoding the dramatic text itself, this ID is used to link the character speeches to the respective character. This ensures that the character speech is always assigned to the correct character, regardless of whether the speaker information in the text is missing, misspelt, or similar.  
### How should I encode the prologue?
The prologue should be encoded using the element [&lt;div&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-div.html) and adding the attribute [type](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.typed.html#tei_att.type): &lt;div type="prologue"&gt;.
### How should I encode the epilogue?
The epilogue should be encoded using the element [&lt;div&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-div.html) and adding the attribute [type](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.typed.html#tei_att.type): &lt;div type="epilogue"&gt;.
## FAQs on Encoding the Dramatic Text
The questions and answers in this subsection pertain to the superordinated element [&lt;body&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html).  
### How should I encode stage directions?
Stage directions should be encoded using the element [&lt;stage&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/de/html/ref-stage.html).  
### How should I encode the text passage at the beginning of each scene which lists all the characters appearing in the respective scene?
The information should be encoded using the element [&lt;stage&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/de/html/ref-stage.html). You may add `type ="characters"` as an attribute.  
### How should I encode the information about the metre at the beginning of a scene?
The information should be encoded using the element [&lt;stage&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/de/html/ref-stage.html). You may add `type ="delivery"` as an attribute. 
### How should I encode an _argumentum_ at the beginning of a scene?  
Some dramas not only give an _argumentum_ before the beginning of the dramatic text, but also at the beginning of each act and/or scene. This type of _argumentum_ is encoded using the element [&lt;argument&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-argument.html). An example from Aler’s _Innocentia victrix_:  
```xml
<div type="act" n="1">
  <pb n="3"/>
  <head>ACTUS I</head>
  <argument>
    <p>Hinc Sigefridus redux à suis cum plausu excipitur; indè Genovefa in eremo
    exhibetur.</p>
  </argument>
    <div type="scene" n="1">
    <head>SCENA I.</head>
    <argument>
      <p>Sigefridus, devictis Mauris, redux; jam proximus aulae suae, cum Milite suo
      triumphum ob reportatam victoriam celebrat.</p>
    </argument>
[...]
    </div>
[...]
</div>
```
  
### How should I encode illustrations and sheets of music interspersed in the dramatic text?
Illustrations and sheets of music are not included in the TEI file. Their omission is indicated using the element [&lt;gap&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-gap.html) and adding the attribute [reason](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-gap.html#tei_att.reason).  
An example from Macropedius’ *Hecastus*:  
```xml
<gap reason="figure"></gap>
```
### How should I encode page numbers of the text edition or the editio princeps?
The page numbers should be encoded using the element [&lt;pb&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-pb.html) at the page beginning.  
### How should I encode a verse spoken by more than one character (i.e. an antilabe)?
Encode an antilabe by adding the attribute [part](https://tei-c.org/release/doc/tei-p5-doc/de/html/ref-att.fragmentable.html) to the element [&lt;l&gt;](https://tei-c.org/release/doc/tei-p5-doc/de/html/ref-l.html).  
An example from Macropedius’ *Hecastus*:  
```xml
<sp who="#fides">
<speaker>Fid.</speaker>
<l part="F">Adest</l>
<l>Nec est superbia haec vel arrogantia,</l>
<l>Sed in Deum fidei bonae constantia.</l>
<l n="1835" part="I">En tibi hominem.</l>
</sp>
<sp who="#mors">
<speaker>Mor.</speaker>
<l part="M">Moriturus es.</l>
</sp>
<sp who="#hecastus">
<speaker>Heca.</speaker>
<l part="F">Et id expeto.</l>
</sp>
```

### Should the dash that indicates a half-line of verse at the beginning or end of a scene be retained in the TEI file?
This type of dash should be deleted in the TEI file. The half-line of verse is encoded as such by adding the attribute [part](https://tei-c.org/release/doc/tei-p5-doc/de/html/ref-att.fragmentable.html) to the element [&lt;l&gt;](https://tei-c.org/release/doc/tei-p5-doc/de/html/ref-l.html).  
### How should I encode a speech which cannot be assigned to a specific character?
In this case, the element [&lt;sp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sp.html) should be left without the attribute [who](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.ascribed.html).  
### How should a speech be encoded and attributed when the speaker cannot be clearly identified? 
In this case, the speech should be linked to all the characters that might be the speaker, adding the attribute [who](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.ascribed.html) to the element [&lt;sp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sp.html).  
An example from Macropedius’ *Hecastus*:  
```xml
<sp who="#epicuria">
 <speaker>Ep.</speaker>
 <l part="F">Puella, vade, &amp; evoca</l>
 <l part="I">Nostra ex familia quempiam.</l>
</sp>
<sp who="#ancilla_a #ancilla_b">
 <speaker>Pu.</speaker>
 <l part="F">Evocavero.</l>
</sp>
```

Note: In this passage, Epicuria gives orders to one of her two female servants or slaves who is referred to as “Pu.[ella]”. It is unclear whether the dialogue involves ancilla A or ancilla B, both of whom appear in the list of the dramatis personae.
### How should a speech be attributed when it is spoken by more than one character?
All speakers should be linked to the speech. To do so, use and add the attribute [who](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.ascribed.html) to the element [&lt;sp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sp.html).  
An example from Macropedius’ *Rebelles*:  
```xml
<sp who ="#aristippus">
 <speaker>Did.</speaker>
 <l part="I">Heus vos, adeste.</l>
</sp>
<sp who ="#dyscolus #clopicus">
 <speaker>Libe.</speaker>
 <l part="M">hem.</l>
</sp>
<sp who ="#aristippus">
 <speaker>Didas.</speaker>
 <l part="F">quidnam ad haec promittitis?</l>
</sp>
```

Note: “Libe.” is the abbreviation for “Liberi”, children, both of which are tagged with their speaker ID.  
### How should I encode the verse number?
Encode the verse number by adding the attribute [n](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.global.html#tei_att.n) to the element [&lt;l&gt;](https://tei-c.org/release/doc/tei-p5-doc/de/html/ref-l.html).  
### If one element has more than one attribute, which of these should be given first?
In the case of the attributes of the &lt;person&gt; elements, we give the most important information first, which is the xml:id. The role and ana attributes are optional. An example from Aler’s _Innocentia_:
```xml
<person xml:id="iupiter" sex="MALE" role="deus" ana="https://www.wikidata.org/wiki/Q4649">
  <persName>Iupiter</persName>
</person>
```  
The attributes of &lt;div&gt; elements are similarly sorted:  
```xml
<div type="act" n="1">
``` 
For &lt;l&gt; elements, the attributes should be sorted alphabetically. An example from Macropedius’ _Hecastus_:  
```xml
<l n="140" part="I">Tractandi erunt.</l>
```  
### How should I encode text parts written in a language other than Neo-Latin?  
A play may feature words, speeches or entire scenes in a language other than Neo-Latin. To encode this information, proceed as follows. Add the [xml:lang](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.global.html#tei_att.xml-lang) attribute to the highest possible element, e.g. a &lt;sp&gt; or &lt;div&gt; element.  
If there is no element to add the xml:lang attribute to, use the [&lt;foreign&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-foreign.html) tag to mark up the respective word or passage. This case may apply to single words or sentences within a speech, stage direction, or similar. The &lt;foreign&gt; element is used to mark up words or passages in another language. For words or passages in a dialect other than the main language of a play, use the [&lt;distinct&gt;](https://www.tei-c.org/Vault/P5//1.3.0/doc/tei-p5-doc/de/html/ref-distinct.html) element.
## FAQs on Encoding Information Added by the Editor of a Critical Edition
Note that the TEI files in DraCor do not include a critical apparatus. However, the dramatic text given in a (printed) text edition itself might include critical indicators or comments added by the editor. In this case, the information is included in the TEI file. Further details can be found below.
### How should I encode information inserted into the text by the editor(s) of the text edition on which the TEI file is based?
The information should be encoded using the element [&lt;note&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-note.html). This element is part of the element [&lt;gap&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-gap.html).  
An example from Menander’s *Dyskolos*: 
```xml
<gap><note>(desunt uersus fere iv)</note></gap>
``` 
### How should I encode a passage in the text that is corrupt as indicated by *obeli*?
The passage should be encoded using the element [&lt;sic&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sic.html). This markup substitutes the *obeli*.  
### How should I encode a conjecture?
The conjecture should be encoded using the element [&lt;corr&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/examples-corr.html). This markup substitutes the angle brackets found in the text edition.  
If the editor provides a conjecture to fill a gap, e.g. a lost passage due to physical damage to the text, you may use the element [&lt;supplied&gt;](https://tei-c.org/release/doc/tei-p5-doc/en/html/ref-supplied.html).

*written by Julia Jennifer Beine*