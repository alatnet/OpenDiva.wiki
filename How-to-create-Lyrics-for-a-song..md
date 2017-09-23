All lyrics for a song reside in its Lyrics folder at the root of the song itself (Refer to \"[How to create a song](How-to-create-a-new-song.)\" for the folder structure).

A default.xml lyrics file is required which is the lyrics of the song in its native language, i.e. if it's a japanese song then the lyrics in default.xml are in japanese.

For translations, the file name requirements are relaxed more than the GroupInfo or SongInfo translations referred in \"[How to create a song](How-to-create-a-new-song.)\".

All lyrics file structure are the same except for which language they are in for translation purposes.

```xml
<lyrics lang="ja" author="Test" version="1">
  <desc>TEST DESCRIPTION</desc> <!--- (optional) -->
  <setup>
    <font xml="tituscbz.xml" />
    <black rgba="0.0,0.0,0.0,1.0" />
    <white rgba="1.0,1.0,1.0,1.0" />
  </setup>
  
  <line time="2">TEST1</line>
  <subtext start="3" end="5" pos="10,10" rot="0.0" font="font" effect="0" color="white" size="16.0">Test</subtext>
</lyrics>
```
The \"lang\" attribute refers to the ISO 639-1 language code.  
The \"author\" attribute is used to show who authored the lyrics file.  
The \"version\" attribute is used to show versioning of the lyrics file.  
The \"\<desc\>\" tag is optional and is used for describing the lyrics itself.  
The \"\<setup\>\" tag is required if using subtext.  
Within the setup tag is alias tags and the attributes of these tags control what the alias refers to.  
For each alias tag, if it has an \"xml\" attribute, it will refer to the font xml file within the Fonts folder at the root of the song itself where as, if it has an \"rgba\" attribute it will be used as an alias for colors.

For lyrics themselves, you use the \"\<line\>\" tag.  
Its contents is the lyrics to be displayed where as the \"time\" attribute represents when the lyric should be displayed in seconds.  
You can have no text within the line tag to clear out the lyric that is currently displayed.

Subtext is a feature that allows for translations of objects within a 3D PV or video but can also be used for lyrics as well.  
To start off you use a \"\<subtext\>\" tag with its content being the translated object or lyric.  
The attributes, \"start\" and \"end\", are when the subtext should be displayed and when it should stop being displayed in seconds.  
The \"pos\" attribute refers to where on the screen should the subtext be displayed.  
Do note that the display area is 1280 x 720 and that the text is centered on that position.  
The \"rot\" attribute refers to the rotation of of the text in degrees.  
The \"font\" attribute refers to the font alias that is used in the setup tags where the \"effect\" attribute refers to the effect index within the font's xml file.  
The \"color\" attribute refers to the color alias that is used in the setup tags.  
The \"size\" attribute refers to the the point size used for the subtext's font.