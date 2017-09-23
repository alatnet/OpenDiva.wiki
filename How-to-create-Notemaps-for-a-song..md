### Song Timeline
```
start|--fade--|--> notemap <--|-delay-|--fade--|end
```
Every song has a fade in and fade out at the beginning and ending of the song, respectively.  
The fade's speed is 1 second.  
After the fade in is completed is when the notemap begins its run.  
At the end of a song , the fade out is delayed for up to 2 seconds.  
Transitions to/from tech/chance are notified 2 seconds before the sections are entered.

### Format
```xml
<notemap author="test" difficulty="1" version="1">
  <desc>TEST</desc>
  
  <bpm id="0" val="60" time="0" />
  
  <note id="1" time="5" type="cross">
    <line pos="200,200" angle="0" />
  </note>
  
  <note id="2" time="6" type="cross">
    <line pos="210,210" angle="10" />
  </note>
  
  <note id="3" time="7" type="cross" section="chance" >
    <line pos="220,220" angle="20" />
  </note>

  <bpm id="4" val="120" time="8" />

  <note id="5" time="8" type="cross" >
    <bcurve pos="230,230" angle="30" ctrDist1="0.5" ctrDist2="-200.0"/>
  </note>

  <hold id="6" time1="9" time2="12" type="cross">
    <bcurve pos="260,260" angle="60" ctrDist1="0.5" ctrDist2="-200.0" />
  </hold>
</notemap>
```
The \"author\" attribute is the author of the notemap.  
The \"difficulty\" attribute is the difficulty of the notemap from a scale of 0 to 10.  
The \"version\" attribute is used for versioning of the notemap.  
The \"\<desc\>\" tag is used to describe the notemap and is optional.  

Now to create a notemap is quite easy.  
Each tag requires an \"id\" attribute and \"time\" attribute.  
While id is flexible in that you can have duplicates, it is recommended that they be incremental.  
Time attributes are always in seconds.  
**NOTE!** The system currently does not allow for notes to have the same time at all and will cause problems. The system executes each note sequentially.  

The \"\<bpm\>\" tag is used to set the speed of the notes that follow it using the \"val\" attribute.  
**IMPORTANT!** There should be a \"\<bpm\>\" tag at the beginning of every notemap with an id of 0 and time of 0.  
This sets the initial note speed of the notemap.

The \"\<note\>\" tag is used for a single hit note where as the \"\<hold\>\" tag is used for hold notes.  
\"type\" attribute is used to describe what type of note it is which are as followed:
- \"cross\"/\"x\"/\"X\" - cross note
- \"circle\"/\"o\"/\"O\" - circle note
- \"square\"/\"[]\" - square note
- \"triangle\"/\"/\\\" - triangle note  
More note types are implemented but the system cannot read the type attributes for them at the moment.

An optional \"section\" attribute is to describe if that note belongs to a tech or chance time section with \"tech\" or \"chance\" used for it respectively.  

The \"\<hold\>\" tag requires a \"time1\" and \"time2\" attribute which refers to when the hold should start and end where as the \"\<note\>\" tag just requires a \"time\" tag.

In each note tag, there is a tag of either \"\<line\>\" or \"\<bcurve\>\" that describes the path the note should take.  
Each path tag requires a \"pos\" and \"angle\" attribute where pos is where the note is to be when it's hit and angle is the angle the path should take when heading to pos in degrees.  
Do note that the display area is 1280 x 720 and that the note is centered on that position.  
The \"\<line\>\" tag is used for straight lines where as the \"\<bcurve\>\" is used for bezier curve paths.  
While the line tag doesnt need additional data to function, the bcurve tag requires \"ctrDist1\" and \"ctrDist2\".  
ctrDist1 is the distance between the start position (which is automatically calculated) and ending position (which is given with the pos attribute) from a scale of 0.0 and 1.0, but can go beyond the bounds of the scale, which is not recommended.  
ctrDist2 is the distance away, perpendicular, to the line that is inbetween the beginning and ending positions.  
At the moment, it is not scaled between 0.0 and 1.0 and requires it to be a high number to correctly \"bend\" the path.

**Note!** Should two or more notemap tags have the same time, the system is set so that the bpm tag takes precedent where as the id attribute is used for the rest for sorting based on time.

### Misc
This page will be updated as new features come out.