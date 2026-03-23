# General Notes
Most dramatic texts provide an act-scene division. The network analysis evaluates the co-occurrences of the speaking characters in a scene. However, some dramas have a one-level structure, only providing acts, not scenes. Other dramas have a three-level structure, including scenes within scenes. This structure influences the network data. Depending on your research question, you may consider adapting the structure in the TEI files which is encoded via `<div>` elements.
# Dramas with a One-level Structure
* Lummenaeus’ dramas: The dramatic texts by Lummenaeus are structured into acts, not explicitly into scenes, with _Iephte_ being an exception. Four of the five acts end with a chorus, respectively. To better assess co-occurrences, the character speech and the chorus parts have been encoded as scenes within the acts.
* Eusebius’ _Plausus luctificae Mortis_ consists of one act. However, the different characters or dancers approach death one after another (see Jozef IJsewijn: A Latin Death-dance play of 1532. In: Humanistica Lovaniensia 18(1969). pp. 77–94. 77f.). Based on this performance practice, a scene division has been added to better assess the co-occurrences in the play.
# Dramas with a Three-level Structure
tba
# Stage Directions
Sometimes, the speaker attribution line may include a stage direction. TEI P5 does not allow `<stage>` elements in `<speaker>` elements. Thus, these passages are currently only encoded as `<speaker>` elements. For illustration, see Lummenaeus’ _Carcer Babylonius_:  
```xml
<speaker>CHORVS ISRAELIT. PLANGENTIVM.</speaker>
```  

However, if the stage direction has been separated from the speaker attribution typographically, e.g., by adding a paragraph break, the speaker attribution and stage direction are encoded separately. For example, see Knuyt de Slyterhoven’s _Scornetta_:  
```xml
<speaker>Codrus</speaker>
<stage>ad spectantes.</stage>
```

_written by Julia Jennifer Beine_
 