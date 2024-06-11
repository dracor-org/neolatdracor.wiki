This collection of frequently asked questions (FAQs) has been compiled from enquiries raised in introductory courses on encoding Greek and Neo-Latin texts in TEI at the Ruhr University Bochum and the Free University Berlin since 2021. Thanks to all course participants who have thus contributed to this collection. The FAQs may be further augmented by the working groups involved in building the NeoLatDraCor.  
## General FAQs
### Where may I find the encoding guidelines for the DraCor infrastructure in general?
All elements used for encoding the plays for DraCor can be found in the DraCor ODD, which includes explanations and examples:  
DraCor (ed.): DraCor ODD. 15.12.2023. [https://www.dracor.org/doc/odd]( https://www.dracor.org/doc/odd) (last access on 02.05.2024).  
DraCor (ed.): DraCor ODD. 28.01.2024. [https://github.com/dracor-org/dracor-schema/blob/main/dracor.odd](https://github.com/dracor-org/dracor-schema/blob/main/dracor.odd). (last access on 02.05.2024).  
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
  
&lt;respStmt&gt;  
  &lt;resp&gt;Converted to TEI by &lt;/resp&gt;  
  &lt;persName&gt;forename surname&lt;/persName&gt;  
  &lt;persName&gt;forename surname&lt;/persName&gt;  
&lt;/respStmt&gt;  
  
If the TEI file has been encoded by students as part of a teaching project, this is indicated as follows:  
&lt;respStmt&gt;  
  &lt;resp&gt;Converted to TEI under the supervision of&lt;/resp&gt;  
  &lt;persName&gt;name of the lecturer&lt;/persName&gt;  
&lt;/respStmt&gt;  
&lt;respStmt&gt;  
  &lt;resp&gt;Converted to TEI by&lt;/resp&gt;  
  &lt;persName&gt;name of the student&lt;/persName&gt;  
  &lt;persName&gt;name of the student&lt;/persName&gt;  
&lt;/respStmt&gt;  
### How should I encode the information on the digital version of the dramatic text on which the TEI file is based?
The information should be encoded using the element [&lt;bibl type="digitalSource"&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-bibl.html). This element is part of [&lt;sourceDesc&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sourceDesc.html).  
  
The availability of the digital version of the dramatic text should be specified using the element [&lt;availability&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-availability.html).  
Note that any text and/or digital version of said text to be published in the NeoLatDraCor must be in the public domain or that the copyright owner(s) of the text or its digital version must have granted permission for its publication under the [CC0 licence](https://creativecommons.org/publicdomain/zero/1.0/).  
  
An example from Macropedius’ *Hecastus*:  
&lt;sourceDesc&gt;  
  &lt;bibl type="digitalSource"&gt;  
  &lt;name&gt;Census Nederlands Toneel (Ceneton)&lt;/name&gt;  
  &lt;idno type="URL"&gt;  
https://www.let.leidenuniv.nl/Dutch/Ceneton/MacropediusHecastus1552.html  
  &lt;/idno&gt;  
  &lt;availability status="free"&gt;  
  &lt;p&gt;The editions in the website edited by Antonius Harmsen (Leiden University) are public domain. See https://www.let.leidenuniv.nl/Dutch/Canonisations.html&lt;/p&gt;  
  &lt;/availability&gt;  
  &lt;/bibl&gt;  
&lt;/sourceDesc&gt;  
### How should I encode the information on the printed edition on which the digital version of the text is based which is the basis for the TEI file?
The information should be encoded using the element [&lt;bibl type="originalSource"&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-bibl.html). This element is part of [&lt;sourceDesc&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sourceDesc.html). This specification may follow the element &lt;bibl type="digitalSource".  
### The TEI file I am preparing is directly based on a printed text edition. I do not use another digital version of the text. How should I encode the information on the printed text edition on which the TEI file is based?
The information should be encoded using the element [&lt;bibl type="originalSource"&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-bibl.html). This element is part of [&lt;sourceDesc&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sourceDesc.html).  
Note that any (edited) text to be published in the NeoLatDraCor must be in the public domain or that the copyright owner(s) of the text edition must have granted permission for its publication under the [CC0 licence](https://creativecommons.org/publicdomain/zero/1.0/).  
### Why should the TEI file include the element &lt;listPerson&gt; if there is already a list of the dramatis personae?
The element [&lt;listPerson&gt;](https://tei-c.org/release/doc/tei-p5-doc/en/html/ref-listPerson.html) is part of the element [&lt;particDesc&gt;](https://tei-c.org/release/doc/tei-p5-doc/en/html/ref-particDesc.html). It encompasses the identifiable speakers within the dramatic text. Consequently, the information provided in the element &lt;listPerson&gt; may differ from the information provided in the list of the dramatis personae. For illustration, characters that do not speak in the drama may be included in the list of the dramatis personae, but are excluded from the element &lt;listPerson&gt;.  
The distinction between the two elements may also be discerned through their respective attributions. The element &lt;listPerson&gt; is part of the element [&lt;teiHeader&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-teiHeader.html), which encompasses metadata and similar information, the element &lt;castList&gt; is part of the element [&lt;front&gt;] (https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html), which encompasses paratexts preceding the dramatic text.  
Most importantly, a speaker ID is assigned to all speaking characters included in the element &lt;listPerson&gt;. When encoding the dramatic text itself, this ID is used to link the speeches to the respective speaking characters. This ensures that a speech is always assigned to the correct character, regardless of whether the speaker information in the text is missing, misspelt, or similar.  
### How should I assign an ID to a speaking character or character group?
The ID should be assigned by adding the attribute [xml:id](https://tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.global.html#tei_att.xml-id) to the elements [&lt;person&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-person.html) or [&lt;personGrp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-personGrp.html).  
The ID should be in lowercase and must not contain spaces. Spaces may be substituted by underscores.  
### In the dramatic text, different names are used for a speaking character. How should I encode this information?
While only one ID is assigned to such character, the different names may be listed in the element [&lt;persName&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-persName.html), e.g.:  
&lt;person xml:id="panocnus" sex="MALE" type="servus"&gt;  
  &lt;persName&gt;Panocnus/servus/famulus&lt;/persName&gt;  
&lt;/person&gt;  
### How should I encode speaking character groups in the element &lt;listPerson&gt;?
Encode character groups using the element [&lt;personGrp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-personGrp.html).  
### How should I encode the sex of a speaking character or character group in the element &lt;listPerson&gt;?
Encode the sex of a character or character group by adding the attribute [sex](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-person.html#tei_att.sex) to the elements [&lt;person&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-person.html) or [&lt;personGrp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-personGrp.html).  
### How may I encode stock characters?
Encode stock characters by adding the attribute [type](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.typed.html) to the elements [&lt;person&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-person.html) or [&lt;personGrp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-personGrp.html), e.g.:  
&lt;person xml:id="daetrus" sex="MALE" type="coquus"&gt;  
  &lt;persName&gt;Daetrus&lt;/persName&gt;  
&lt;/person&gt;  
### How should I sort the attributes to the elements &lt;person&gt; or &lt;personGrp&gt;?
The attributes should be sorted as follows: xml:id, sex, type. Note that the first attribute is necessary for the validation of the TEI file against the DraCor schema while the other two are optional.  
## FAQs on Encoding the Preceding Paratexts of a Dramatic Text
The questions and answers in this subsection pertain to the superordinated element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html).  
### How should I encode paratexts that precede the actual dramatic text?
The preceding paratexts should be encoded using the element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html). Such paratexts may include but are not limited to, the following: title(s), epigraph, imprint, dedication, letter of dedication, letter to the reader, preface, list of the dramatis personae, argumentum, or perioche.  
### How should I encode the letter of dedication?
The letter of dedication should be encoded using the element [&lt;div&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-div.html) and adding the attribute [&lt;type&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.typed.html#tei_att.type): &lt;div type="dedication"&gt;. This element is part of the element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html).  
### How should I encode the letter to the reader or the preface?
The letter to the reader or the preface should be encoded using the element [&lt;div&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-div.html) and adding the attribute [&lt;type&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.typed.html#tei_att.type): &lt;div type="preface"&gt;. This element is part of the element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html).  
### How should I encode the argumentum or perioche?
The argumentum or perioche should be encoded using the element [&lt;argument&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-argument.html). This element is part of the element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html).  
### How should I encode the list of the dramatis personae?
The list of the dramatis personae should be encoded using the element [&lt;div&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-div.html) and adding the attribute [&lt;type&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.typed.html#tei_att.type): &lt;div type="Dramatis_Personae"&gt;. This element is part of the element [&lt;front&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html).  
Within the element &lt;div type="Dramatis_Personae"&gt;, the list of the dramatis personae should be encoded using the element [&lt;castList&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-castList.html).  
An example from Macropedius’ *Hecastus*:  
&lt;div type="Dramatis_Personae"&gt;  
  &lt;castList&gt;  
    &lt;pb n="fol. b4r"/&gt;  
    &lt;head&gt;  
    &lt;l&gt;PERSONAE DRAMATIS,&lt;/l&gt;  
    &lt;l&gt;seu fabulae interlocutores.&lt;/l&gt;  
    &lt;/head&gt;  
    &lt;castItem&gt;  
      &lt;role&gt;Hecastus,&lt;/role&gt;  
      &lt;roleDesc&gt;maritus.&lt;/roleDesc&gt;  
    &lt;/castItem&gt;  
[…]
  &lt;/castList&gt;
&lt;/div&gt;
### How should I encode the role and the role description provided in the list of the dramatis personae?
The information should be encoded using the elements [&lt;role&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-role.html) and [&lt;roleDesc&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/examples-roleDesc.html) respectively. These elements are part of the element [&lt;castItem&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-castItem.html) which is part of the element [&lt;castList&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-castList.html).  
An example from Macropedius’ *Hecastus*:  
&lt;castItem&gt;  
  &lt;role&gt;Hecastus,&lt;/role&gt;  
  &lt;roleDesc&gt;maritus.&lt;/roleDesc&gt;  
&lt;/castItem&gt;  
### What is the difference between the elements &lt;castList&gt; and &lt;listPerson&gt;?
The element [&lt;castList&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-castList.html) contains the list of the dramatis personae as printed in the text. The element [&lt;listPerson&gt;](https://tei-c.org/release/doc/tei-p5-doc/en/html/ref-listPerson.html) contains all the speaking characters in the drama. Consequently, the information in both elements may differ. For illustration, if the list of the dramatis personae includes characters that do not speak in the drama, those will be excluded from the element &lt;listPerson&gt;. The distinction between the two elements may also be discerned through their respective attributions. The element &lt;listPerson&gt; is part of the element [&lt;teiHeader&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-teiHeader.html), which encompasses metadata and similar information, the element &lt;castList&gt; is part of the element [&lt;front&gt;] (https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html), which encompasses paratexts preceding the dramatic text.  
Moreover, a speaker ID is assigned to all speaking characters included in the element &lt;listPerson&gt;. When encoding the dramatic text itself, this ID is used to link the character speeches to the respective character. This ensures that the character speech is always assigned to the correct character, regardless of whether the speaker information in the text is missing, misspelt, or similar.  
### How should I encode the prologue?
The prologue should be encoded using the element [&lt;div&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-div.html) and adding the attribute [&lt;type&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.typed.html#tei_att.type): &lt;div type="prologue"&gt;.
## FAQs on Encoding the Dramatic Text
The questions and answers in this subsection pertain to the superordinated element [&lt;body&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-front.html).  
### How should I encode stage directions?
Stage directions should be encoded using the element [&lt;stage&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/de/html/ref-stage.html).  
### How should I encode the text passage at the beginning of each scene which lists all the characters appearing in the respective scene?
The information should be encoded using the element [&lt;stage&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/de/html/ref-stage.html).  
### How should I encode the information about the metre at the beginning of a scene?
The information should be encoded using the element [&lt;stage&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/de/html/ref-stage.html).  
### How should I encode illustrations and sheets of music interspersed in the dramatic text?
Illustrations and sheets of music are not included in the TEI file. Their omission is indicated using the element [&lt;gap&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-gap.html) and adding the attribute [reason](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-gap.html#tei_att.reason).  
An example from Macropedius’ *Hecastus*:  
&lt;gap reason="figure"&gt;[muziekbalken]&lt;/gap&gt;  
### How should I encode page numbers of the text edition or the editio princeps?
The page numbers should be encoded using the element [&lt;pb&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-pb.html) at the page beginning.  
### How should I encode a verse spoken by more than one character (i.e., an antilabe)?
Encode an antilabe by adding the attribute [part](https://tei-c.org/release/doc/tei-p5-doc/de/html/ref-att.fragmentable.html) to the element [&lt;l&gt;](https://tei-c.org/release/doc/tei-p5-doc/de/html/ref-l.html).  
An example from Macropedius’ *Hecastus*:  
&lt;sp who="#fides"&gt;  
  &lt;speaker&gt;Fid.&lt;/speaker&gt;  
  &lt;l part="F"&gt;Adest&lt;/l&gt;  
  &lt;l&gt;Nec est superbia haec vel arrogantia,&lt;/l&gt;  
  &lt;l&gt;Sed in Deum fidei bonae constantia.&lt;/l&gt;  
  &lt;l n="1835" part="I"&gt;En tibi hominem.&lt;/l&gt;  
&lt;/sp&gt;  
&lt;sp who="#mors"&gt;  
  &lt;speaker&gt;Mor.&lt;/speaker&gt;  
  &lt;l part="M"&gt;Moriturus es.&lt;/l&gt;  
&lt;/sp&gt;  
&lt;sp who="#hecastus"&gt;  
  &lt;speaker&gt;Heca.&lt;/speaker&gt;  
  &lt;l part="F"&gt;Et id expeto.&lt;/l&gt;  
&lt;/sp&gt;  
### Should the dash that indicates a half-line of verse at the beginning or end of a scene be retained in the TEI file?
This type of dash should be deleted in the TEI file. The half-line of verse is encoded as such by adding the attribute [part](https://tei-c.org/release/doc/tei-p5-doc/de/html/ref-att.fragmentable.html) to the element [&lt;l&gt;](https://tei-c.org/release/doc/tei-p5-doc/de/html/ref-l.html).  
### How should I encode a speech which cannot be assigned to a specific character?
In this case, the element [&lt;sp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sp.html) should be left without the attribute [who](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.ascribed.html).  
### How should a speech be encoded and attributed when the speaker cannot be clearly identified? 
In this case, the speech should be linked to all the characters that might be the speaker, adding the attribute [who](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.ascribed.html) to the element [&lt;sp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sp.html).  
An example from Macropedius’ *Hecastus*:  
&lt;sp who="#epicuria"&gt;  
  &lt;speaker&gt;Ep.&lt;/speaker&gt;  
  &lt;l part="F"&gt;Puella, vade, &amp; evoca&lt;/l&gt;  
  &lt;l part="I"&gt;Nostra ex familia quempiam.&lt;/l&gt;  
&lt;/sp&gt;  
&lt;sp who="#ancilla_a #ancilla_b"&gt;  
  &lt;speaker&gt;Pu.&lt;/speaker&gt;  
  &lt;l part="F"&gt;Evocavero.&lt;/l&gt;  
&lt;/sp&gt;  
Note: In this passage, Epicuria gives orders to one of her two female servants or slaves who is referred to as “Pu.[ella]”. It is unclear whether the dialogue involves ancilla A or ancilla B, both of whom appear in the list of the dramatis personae.
### How should a speech be attributed when it is spoken by more than one character?
All speakers should be linked to the speech. To do so, use and add the attribute [who](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.ascribed.html) to the element [&lt;sp&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sp.html).  
An example from Macropedius’ *Rebelles*:  
&lt;sp who =“#aristippus“&gt;  
  &lt;speaker&gt;Did.&lt;/speaker&gt;  
  &lt;l part=“I“&gt;Heus vos, adeste.&lt;/l&gt;  
&lt;/sp&gt;  
&lt;sp who =“#dyscolus #clopicus“&gt;  
  &lt;speaker&gt;Libe.&lt;/speaker&gt;  
  &lt;l part=“M“&gt;hem.&lt;/l&gt;  
&lt;/sp&gt;  
&lt;sp who =“#aristippus“&gt;  
  &lt;speaker&gt;Didas.&lt;/speaker&gt;  
  &lt;l part=“F“&gt;quidnam ad haec promittitis?&lt;/l&gt;  
&lt;/sp&gt;  
Note: “Libe.” is the abbreviation for “Liberi”, children, both of which are tagged with their speaker ID.  
### How should I encode the verse number?
Encode the verse number by adding the attribute [n](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.global.html#tei_att.n) to the element [&lt;l&gt;](https://tei-c.org/release/doc/tei-p5-doc/de/html/ref-l.html).  
### If one element has more than one attribute, which of these should be mentioned first?
The attributes should be sorted alphabetically, e.g.:  
&lt;l n="140" part="I"&gt;Tractandi erunt.&lt;/l&gt;  
## FAQs on Encoding Information Added by the Editor of a Critical Edition
Note that the TEI files in DraCor do not include a critical apparatus. However, the dramatic text given in a (printed) text edition itself might include critical indicators or comments added by the editor. In this case, the information is included in the TEI file. Further details can be found below.
### How should I encode information inserted into the text by the editor(s) of the text edition on which the TEI file is based?
The information should be encoded using the element [&lt;note&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-note.html). This element is part of the element [&lt;gap&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-gap.html).  
An example from Menander’s *Dyskolos*:  
&lt;gap&gt;&lt;note&gt;(desunt uersus fere iv)&lt;/note&gt;&lt;/gap&gt;  
### How should I encode a passage in the text that is corrupt as indicated by *obeli*?
The passage should be encoded using the element [&lt;sic&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sic.html). This markup substitutes the *obeli*.  
### How should I encode a conjecture?
The conjecture should be encoded using the element [&lt;corr&gt;](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/examples-corr.html). This markup substitutes the angle brackets found in the text edition.  

*written by Julia Jennifer Beine*