<table>
<thead>
<tr>
<th>Metadata type</th>
<th>XPath<br/>TEI markup</th>
<th>Comment</th>
</tr>
</thead>
<tbody>
<tr>
<td>
  Author surname<br/>
  <code>authors[].surname</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/author/persName/surname</code></p>
  <pre>&lt;persName xml:lang="lat"&gt;
  &lt;forename&gt;Georgius&lt;/forename&gt;
  &lt;surname&gt;Macropedius&lt;/surname&gt;
&lt;/persName&gt;</pre>
</td>
<td>
  <p>Give the Latin name version.</p>
  <p>The <code>authors</code> property in YAML is a list and can contain multiple entries.</p>
</td>
</tr>
<tr>
<td>
  Author forename<br/>
  <code>authors[].forename</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/author/persName/forname</code></p>
  <pre>&lt;persName xml:lang="lat"&gt;
  &lt;forename&gt;Georgius&lt;/forename&gt;
  &lt;surname&gt;Macropedius&lt;/surname&gt;
&lt;/persName&gt;</pre>
</td>
<td>Give the Latin name version.</td>
</tr>
<tr>
<td>
  Author Wikidata ID<br/>
  <code>authors[].qid</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/author/idno</code></p>
  <pre>&lt;idno type=”wikidata”&gt;XXX&lt;/idno&gt;</pre>
</td>
<td></td>
</tr>
<tr>
<td>
  Author GND<br/>
  <code>authors[].gnd</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/author/idno</code></p>
  <pre>&lt;idno type=”pnd”&gt;XXX&lt;/idno&gt;</pre>
</td>
<td></td>
</tr>
<tr>
<td>
  Work main title<br/>
  <code>title</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/title</code></p>
  <pre>&lt;title type="main"&gt;XXX&lt;/title&gt;</pre>
</td>
<td></td>
</tr>
<tr>
<td>
  Work subtitle<br/>
  <code>subtitle</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/title</code></p>
  <pre>&lt;title type="sub"&gt;XXX&lt;/title&gt;</pre>
</td>
<td></td>
</tr>
<tr>
<td>
  Work Wikidata ID<br/>
  <code>qid</code>
</td>
<td>
  <p><code>standOff/listRelation/relation</code></p>
  <pre>&lt;listRelation&gt;
  &lt;relation name="wikidata"
    active="https://dracor.org/entity/neolatXXXXXX"
    passive="https://www.wikidata.org/wiki/<b>YYY</b>"/&gt;
&lt;/listRelation&gt;</pre>
</td>
<td>If applicable.</td>
</tr>
<tr>
<td>
  Printed<br/>
  <code>yearPrinted</code>
</td>
<td>
  <p><code>standOff/listEvent/event</code></p>
  <pre>&lt;listEvent&gt;
  &lt;event type="print" when="XXXX"&gt; &lt;desc/&gt; &lt;/event&gt;
  &lt;event type="premiere" when="YYYY"&gt; &lt;desc/&gt; &lt;/event&gt;
  &lt;event type="written" when="ZZZZ"&gt;&lt;/desc&gt; &lt;/event&gt;
&lt;/listEvent&gt;</pre>
</td>
<td>
  Give the year of the first print of this author’s version.<br>
  If the date is not clear, you may specify as follows: “not before AAAA, not after BBBB”.
</td>
</tr>
<tr>
<td>
  Written<br/>
  <code>yearWritten</code>
</td>
<td>
  <p><code>standOff/listEvent/event</code></p>
  <pre>&lt;listEvent&gt;
  &lt;event type="print" when="XXXX"&gt; &lt;desc/&gt; &lt;/event&gt;
  &lt;event type="premiere" when="YYYY"&gt; &lt;desc/&gt; &lt;/event&gt;
  &lt;event type="written" when="ZZZZ"&gt;&lt;/desc&gt; &lt;/event&gt;
&lt;/listEvent&gt;</pre>
</td>
<td>If the date is not clear, you may specify as follows: “not before AAAA, not after BBBB”.</td>
</tr>
<tr>
<td>
  Premiered<br/>
  <code>premiered</code>
</td>
<td>
  <p><code>standOff/listEvent/event</code></p>
  <pre>&lt;listEvent&gt;
  &lt;event type="print" when="XXXX"&gt; &lt;desc/&gt; &lt;/event&gt;
  &lt;event type="premiere" when="YYYY"&gt; &lt;desc/&gt; &lt;/event&gt;
  &lt;event type="written" when="ZZZZ"&gt;&lt;/desc&gt; &lt;/event&gt;
&lt;/listEvent&gt;</pre>
</td>
<td>If the date is not clear, you may specify as follows: “not before AAAA, not after BBBB”.</td>
</tr>
<tr>
<td>
  Prose/verse<br/>
  <code>form</code>
</td>
<td></td>
<td>Accepted values are “prose”, “verse”, or “mixed”.</td>
</tr>
<tr>
<td>
  Genre<br/>
  <code>genre</code>
</td>
<td>
  <p><code>teiHeader/profileDesc/textClass/keywords/term</code></p>
  <pre>&lt;textClass&gt;
  &lt;keywords&gt;
    &lt;term type="genreTitle"&gt;<b>XXX</b>&lt;/term&gt;
  &lt;/keywords&gt;
  &lt;classCode scheme="http://www.wikidata.org/entity/"&gt;
    YYY
  &lt;/classCode&gt;
&lt;/textClass&gt;</pre>
</td>
<td></td>
</tr>
<tr>
<td>
  Genre Wikidata ID<br/>
  <code>genreQid</code>
</td>
<td>
  <p><code>teiHeader/profileDesc/textClass/classCode</code></p>
  <pre>&lt;textClass&gt;
  &lt;keywords&gt;
    &lt;term type="genreTitle"&gt;XXX&lt;/term&gt;
  &lt;/keywords&gt;
  &lt;classCode scheme="http://www.wikidata.org/entity/"&gt;
    <b>YYY</b>
  &lt;/classCode&gt;
&lt;/textClass&gt;</pre>
</td>
<td></td>
</tr>
<tr>
<td>
  Region<br/>
  <code>region</code>
</td>
<td>
  <pre>&lt;creation&gt;
  &lt;region&gt;
    &lt;ref target="https://www.wikidata.org/wiki/YYY"&gt;
      <b>XXX</b>
    &lt;/ref&gt;
  &lt;/region&gt;
&lt;/creation&gt;</pre></td>
<td>
  Give the (historical) region at the time of creation.<br>
  It should have a Wikidata ID.
</td>
</tr>
<tr>
<td>
  Region Wikidata ID<br/>
  <code>regionQid</code>
</td>
<td>
  <p><code>teiHeader/profileDesc/creation/region/ref</code></p>
  <pre>&lt;creation&gt;
  &lt;region&gt;
    &lt;ref target="https://www.wikidata.org/wiki/<b>YYY</b>"&gt;
      XXX
    &lt;/ref&gt;
  &lt;/region&gt;
&lt;/creation&gt;</pre>
</td>
<td></td>
</tr>
<tr>
<td>
  Associated project in NeoLatDraCor<br/>
  <code>project</code>
</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Source manuscript</td>
<td>
  <p><code>teiHeader/fileDesc/publicationStmt/availability/p</code></p>
  <pre>&lt;bibl type="originalSource"&gt;YYY&lt;/bibl&gt;
&lt;p&gt;
  Copyright of the manuscript (c) XXX. Cf. 
  &lt;title&gt;YYYY&lt;/title&gt;
&lt;/p&gt;</pre>
</td>
<td>If applicable, give the bibliographical information of the source manuscript.</td>
</tr>
<tr>
<td>Manuscript date</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Copyright of manuscript</td>
<td>
  <p><code>teiHeader/fileDesc/publicationStmt/availability/p</code></p>
  <pre>&lt;p&gt;
  Copyright of manuscript (c) XXX. Cf. 
  &lt;title&gt;YYYY&lt;/title&gt;
&lt;/p&gt;</pre>
</td>
<td>
  If applicable, give the copyright holder(s) of the manuscript.<br>
  This may be the archive(s) that hold(s) the manuscript.<br>
  Multiple copyright holders must be separated by a semicolon.</td>
</tr>
<tr>
<td>URL of manuscript</td>
<td>
  <pre>&lt;bibl type="originalSource"&gt;
  [...]
  XXX
&lt;/bibl&gt;</pre></td>
<td>If applicable.</td>
</tr>
<tr>
<td>Source text edition</td>
<td>
  <p><code>teiHeader/fileDesc/publicationStmt/availability/p</code></p>
  <pre>&lt;bibl type="originalSource"&gt;YYY&lt;/bibl&gt;

&lt;p&gt;
  Copyright of the text edition (c) XXX. Cf.
  &lt;title&gt;YYYY&lt;/title&gt;
&lt;/p&gt;</pre>
</td>
<td>
  If applicable, give the bibliographical information of the source text edition.<br>
  This may also be the source edition of the digital source you use.
</td>
</tr>
<tr>
<td>Editor of source text edition</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/editor</code></p>
  <pre>&lt;editor&gt;UUU&lt;/editor&gt;
&lt;editor&gt;VVV&lt;/editor&gt;</pre>
</td>
<td>
  If applicable, give the editor(s) of the source text edition.<br>
  Give the information as follows: forename surname.<br>
  Multiple editors must be separated by a semicolon.
</td>
</tr>
<tr>
<td>Publication date of source text edition</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Copyright of source text edition</td>
<td>
  <p><code>teiHeader/fileDesc/publicationStmt/availability/p</code></p>
  <pre>&lt;p&gt;
  Copyright of the text edition (c) XXX. Cf.
  &lt;title&gt;YYYY&lt;/title&gt;
&lt;/p&gt;</pre>
</td>
<td>
  If applicable, give the copyright holder(s) of the source text edition.<br>
  This may also be the source edition of the digital source you use.<br>
  Multiple copyright holders must be separated by a semicolon.
</td>
</tr>
<tr>
<td>URL of source text edition</td>
<td>
  <p><code>teiHeader/fileDesc/sourceDesc/bibl</code></p>
  <pre>&lt;bibl type="originalSource"&gt;
  [...]
  XXX
&lt;/bibl&gt;</pre>
</td>
<td>If applicable.</td>
</tr>
<tr>
<td>Source critical edition</td>
<td>
  <p><code>teiHeader/fileDesc/publicationStmt/availability/p</code></p>
  <pre>&lt;bibl type="originalSource"&gt;YYY&lt;/bibl&gt;
&lt;p&gt;
  Copyright of the critical edition (c) XXX. Cf.
  &lt;title&gt;YYYY&lt;/title&gt;
&lt;/p&gt;</pre>
</td>
<td>
  If applicable, give the bibliographical information of the source critical edition.<br>
  This may also be the source edition of the digital source you use.
</td>
</tr>
<tr>
<td>Editor of source critical edition</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/editor</code></p>
  <pre>&lt;editor&gt;WWW&lt;/editor&gt;
&lt;editor&gt; XXX&lt;/editor&gt;</pre>
</td>
<td>
  If applicable, give the editor(s) of the source critical edition.<br>
  Give the information as follows: forename surname.<br>
  Multiple editors must be separated by a semicolon.
</td>
</tr>
<tr>
<td>Publication date of source critical edition</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Copyright of source critical edition</td>
<td>
  <p><code>teiHeader/fileDesc/publicationStmt/availability/p</code></p>
  <pre>&lt;p&gt;
  Copyright of the critical edition (c) XXX. Cf. 
  &lt;title&gt;YYYY&lt;/title&gt;
&lt;/p&gt;</pre>
</td>
<td>
  If applicable, give the copyright holder(s) of the source critical edition.<br>
  This may also be the source edition of the digital source you use.<br>
  Multiple copyright holders must be separated by a semicolon.
</td>
</tr>
<tr>
<td>URL of critical edition</td>
<td>
  <pre>&lt;bibl type="originalSource"&gt;
  [...]
  XXX
&lt;/bibl&gt;</pre></td>
<td>If applicable.</td>
</tr>
<tr>
<td>Digital source</td>
<td>
  <p><code>teiHeader/fileDesc/sourceDesc/bibl/name</code></p>
  <pre>&lt;bibl type="digitalSource"&gt;
  &lt;name&gt;XXX&lt;/name&gt;
  &lt;idno type="URL"&gt;YYY&lt;/idno&gt;
  &lt;availability status="free/restricted"&gt; &lt;/availability&gt;
&lt;/bibl&gt;</pre>
</td>
<td>If applicable.</td>
</tr>
<tr>
<td>Editor of digital source</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/editor</code></p>
  <pre>&lt;editor&gt;WWW&lt;/editor&gt;
&lt;editor&gt; XXX&lt;/editor&gt;</pre>
</td>
<td>
  If applicable, give the editor(s) of the source online edition.<br>
  Give the information as follows: forename surname.<br>
  Multiple editors must be separated by a semicolon.
</td>
</tr>
<tr>
<td>Copyright of digital source</td>
<td>
  <p><code>teiHeader/fileDesc/publicationStmt/availability/p</code></p>
  <pre>&lt;p&gt;Copyright of the digital source (c) XXX&lt;/p&gt;</pre>
</td>
<td>If applicable, give the copyright information of the source online edition.</td>
</tr>
<tr>
<td>URL of digital source</td>
<td>
  <p><code>teiHeader/fileDesc/sourceDesc/bibl/idno</code></p>
  <pre>&lt;bibl type="digitalSource"&gt;
  &lt;name&gt;XXX&lt;/name&gt;
  &lt;idno type="URL"&gt;YYY&lt;/idno&gt;
  &lt;availability status="free/restricted"&gt; &lt;/availability&gt;
&lt;/bibl&gt;</pre>
</td>
<td>If applicable.</td>
</tr>
<tr>
<td>
  Availability status<br/>
  <code>availability.status</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/sourceDesc/bibl/availability</code></p>
  <pre>&lt;bibl type="digitalSource"&gt;
  &lt;name&gt;XXX&lt;/name&gt;
  &lt;idno type="URL"&gt;YYY&lt;/idno&gt;
  &lt;availability status="free/restricted"&gt; &lt;/availability&gt;
&lt;/bibl&gt;</pre>
</td>
<td>
  If you refer to a digital source, you must give its status.<br>
  The status can be either “free” or “restricted”.
</td>
</tr>
<tr>
<td>
  Notes on availability status<br/>
  <code>availability.notes</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/sourceDesc/bibl/availability/p</code></p>
  <pre>&lt;availability status="free/restricted"&gt;
  &lt;p&gt;ZZZ&lt;/p&gt;
&lt;/availability&gt;</pre>
</td>
<td>If applicable.</td>
</tr>
<tr>
<td>Type of digital source</td>
<td></td>
<td></td>
</tr>
<tr>
<td>
  Transcribed under the supervision of<br/>
  <code>transcription.supervisor</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/respStmt/persName</code></p>
  <pre>&lt;respStmt&gt;
  &lt;resp&gt;Transcribed under the supervision of&lt;/resp&gt;
  &lt;persName&gt;XXX&lt;/persName&gt;
  &lt;persName&gt;YYY&lt;/persName&gt;
  &lt;note&gt;using ZZZ&lt;/note&gt;.
&lt;/respStmt&gt;</pre>
</td>
<td>If applicable. Multiple supervisors must be separated by a semicolon.</td>
</tr>
<tr>
<td>
  Transcribed by<br/>
  <code>transcription.by</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/respStmt/persName</code></p>
  <pre>&lt;respStmt&gt;
  &lt;resp&gt;Transcribed by&lt;/resp&gt;
  &lt;persName&gt;XXX&lt;/persName&gt;
  &lt;persName&gt;YYY&lt;/persName&gt;
&lt;/respStmt&gt;</pre>
</td>
<td>If applicable. Multiple transcribers must be separated by a semicolon.</td>
</tr>
<tr>
<td>
  Transcription software<br/>
  <code>transcription.software</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/respStmt/persName</code></p>
  <pre>&lt;respStmt&gt;
  &lt;resp&gt;Transcribed under the supervision of&lt;/resp&gt;
  &lt;persName&gt;XXX&lt;/persName&gt;
  &lt;persName&gt;YYY&lt;/persName&gt;
  &lt;note&gt;using ZZZ&lt;/note&gt;.
&lt;/respStmt&gt;</pre>
</td>
<td>If applicable.</td>
</tr>
<tr>
<td>
  Licence-related notes<br/>
  <code>licenceNotes</code>
</td>
<td></td>
<td></td>
</tr>
<tr>
<td>
  Acknowledgements<br/>
  <code>acknowledgements</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/publicationStmt/availability/p</code></p>
  <pre>&lt;p&gt;XXX&lt;/p&gt;</pre>
</td>
<td>Here you may thank editors or institutions for the authorisation of the digitisation.</td>
</tr>
<tr>
<td>
  DraCor ID<br/>
  <code>id</code>
</td>
<td>
  <pre>&lt;TEI
  xmlns="http://www.tei-c.org/ns/1.0"
  xml:id="neolatXXXXXX"
  xml:lang="lat"&gt;</pre>
</td>
<td>Added by NeoLatDraCor chief editor.</td>
</tr>
<tr>
<td>
  DraCor filename<br/>
  <code>name</code>
</td>
<td></td>
<td>Added by NeoLatDraCor chief editor.</td>
</tr>
<tr>
<td>Converted to TEI under the supervision of</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/respStmt/persName</code></p>
  <pre>&lt;respStmt&gt;
  &lt;resp&gt;Converted to TEI under the supervision of&lt;/resp&gt;
  &lt;persName&gt;XXX&lt;/persName&gt;
  &lt;persName&gt;YYY&lt;/persName&gt;
&lt;/respStmt&gt;</pre>
</td>
<td>If applicable. Multiple supervisors must be separated by a semicolon.</td>
</tr>
<tr>
<td>Converted to TEI by</td>
<td>
  <pre>&lt;respStmt&gt;
  &lt;resp&gt;Converted to TEI by&lt;/resp&gt;
  &lt;persName&gt;XXX&lt;/persName&gt;
  &lt;persName&gt;YYY&lt;/persName&gt;
&lt;/respStmt&gt;</pre></td>
<td>Multiple persons must be separated by a semicolon.</td>
</tr>
<tr>
<td>
  Institution<br/>
  <code>institution</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/publicationStmt/authority</code></p>
  <pre>&lt;authority&gt;XXX&lt;/authority&gt;</pre>
</td>
<td>If applicable.</td>
</tr>
<tr>
<td>
  Funding organisation or institution<br/>
  <code>funding.organization</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/funder/orgName</code></p>
  <pre>&lt;funder&gt;
  &lt;orgName&gt;XXX&lt;/orgName&gt;
  &lt;name&gt;YYY&lt;/name&gt;
&lt;/funder&gt;</pre>
</td>
<td>If applicable.</td>
</tr>
<tr>
<td>
  Funding line<br/>
  <code>funding.line</code>
</td>
<td>
  <p><code>teiHeader/fileDesc/titleStmt/funder/name</code></p>
  <pre>&lt;funder&gt;
  &lt;orgName&gt;XXX&lt;/orgName&gt;
  &lt;name&gt;YYY&lt;/name&gt;
&lt;/funder&gt;</pre>
</td>
<td>If applicable.</td>
</tr>
</tbody>
</table>
