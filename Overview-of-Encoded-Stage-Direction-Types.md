Encoders may specify `<stage>` elements through type attributes, but they do not have to do so.

The TEI P5 guidelines suggest the following [type values](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-stage.html#tei_att.type):
* setting
  * describes a setting.
* entrance
  * describes an entrance.
* exit
  * describes an exit.
* business
  * describes stage business.
* novelistic
  * is a narrative, motivating stage direction.
* delivery
  * describes how a character speaks.
* modifier
  * gives some detail about a character.
* location
  * describes a location.
* mixed
  * more than one of the above

In NeoLatDraCor, `<stage type="delivery">` may be used to encode any information on the way a text part is spoken, including information on metrics or musical accompaniment. 

For NeoLatDraCor, `<stage type="time">` has been added, indicating that the stage direction states when a speech is delivered.  

The new value `<stage type="ref">` indicates that the stage direction gives the model of a scene, e.g.  
`<stage type="ref">Ex capite secundo Sapientiae Salomonis.</stage>`

Moreover, in some dramas, the characters participating in a scene are listed at the beginning of a scene, not necessarily indicating their entrance. These text parts are encoded with `<stage type="characters">`. 

For an illustration of how to use the various type values mentioned above, see Aler’s [_Innocentia victrix sive Genovefa_](https://github.com/dracor-org/neolatdracor/blob/main/tei/aler-innocentia-victrix.xml).

_written by Julia Jennifer Beine_