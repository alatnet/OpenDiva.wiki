This page explains how to create a new song that will be loaded into Open Diva.  
First off is the folder structure.
```
Songs/
└── <group name>/
    ├── GroupInfo/ (optional)
    │   ├── <language>.xml
    │   └── art.dds (optional)
    └── <song name>/
        ├── Fonts/ (optional for lyric subtexts, font files themselves are in the Fonts folder at game data root, i.e. "OpenDiva/Fonts".)
        │   └── <font>.xml
        ├── Lyrics/
        │   ├── default.xml (required)
        │   └── <lanugage>.xml (optional)
        ├── NoteMaps/
        │   └── <notemap name>.xml
        ├── SongInfo/
        │   ├── global.xml (required)
        │   ├── <language>.xml (optional)
        │   └── art.dds (optional)
        ├── vocal.<audio> (required/prefered)
        ├── melody.<audio> (required/prefered)
        ├── song.<audio> (required/if no vocal&melody)
        └── bg.dds (optional)
Notes:
<language> refers to the two character ISO 639-1 language code specification.
<audio> refers to the audio type that will be used and is supported by an audio library.
For music, either vocal+melody (prefered) or song will be used.
```
### GroupInfo Folder
```xml
<group lang="en">
  <name>Test Group</name>
  <desc>Test</desc>
</group>
```
For the groups of songs, a GroupInfo folder in the group folder can have a way of translating the group itself.  
For that, an xml file with the 2 character ISO 639-1 language code as it's file name will be used to translate a group if a menu supports the feature.  
The format above is required to be able to translate a group.  
The \"lang\" attribute should be the same ISO 639-1 language code as it's file name.  
The \"\<name\>\" tag refers to the group name to be translated.  
The \"\<desc\>\" tag refers to a description of the group in the language refered to the lang attribute if a menu supports the feature.  
The \"art.dds\" file is an optional \"album art\" for the group if a menu supports the feature.

### SongInfo Folder
**Global.xml:**
```xml
<song>
  <!-- Total length of the song in seconds --> <!-- required -->
  <length>9</length>
  
  <!-- bpm --> <!-- required -->
  <bpm>
    <start>60</start>
    <end>120</end>
  </bpm>
  <!-- <bpm>120</bpm> -->

  <!-- Music files -->
  <!-- vocal and melody (prefered) or song for music -->
  <!--if lib is provided, will use that library to load music, otherwise defaults to libsndfile-->
  <!-- overrider -->
  <!--
  file system check:
  - vocal.<extension>
  - melody.<extension>
  - song.<extension>
  will use libsndfile unless specified below
  -->

  <!--<music lib="libsndfile">
    <vocal>file</vocal>
    <melody>file</melody>
    <song>file</song>
  </music>-->
</song>
```
To have a song listed, you need to describe the song itself.  
The \"\<length\>\" tag refers to how long the song is in total seconds.  This is important as this is used to determine when a song should end and fade out to grading.  
The \"\<bpm\>\" tag can come in two flavors, just bpm or with a \"\<start\>\" and \"\<end\>\" tag in it.  If it's just the bpm tag itself, it will report to the menu that it is that bpm.  Otherwise if it used start and end tags, they report to the menu the start and ending bpm ranges of the song as \"start-end\".  
An optional feature for global.xml is to tell which audio library to use and/or which files to use for playback.  
A \"\<music\>\" tag will allow for this override feature to be used.  
With an attribute of \"lib\" in the music tab allow for the song to use that particular library, assuming that said library is available.  
Within the music tag are tags representing overrides for which music file to use with vocal & melody preferred over song.

**Song Translation xml:**
```xml
<song lang="en">
  <!-- song name -->
  <name>Test</name>
  
  <!-- creators of song -->
  <authors>
    <author>Test</author>
    <lyrics>Test</lyrics>
    <arranger>Test</arranger>
    <manipulator>Test</manipulator>
  </authors>
  
  <!-- description of song (optional) -->
  <desc>Test</desc>
</song>
```
To translate a song name and it's data along with describing more about the song itself an xml file with ISO 639-1 language code as it's file name is used.  
Like with the GroupInfo translation, the \"lang\" attribute, \"\<name\>\", and \"\<desc\>\" tags function the same.  
The addition is the authors tag group.
This tag group represents the translated names of the authors of the song itself, not the song created for Open Diva.  
Each tag within the tag group is customizable and the list above only represents an example.  You can have a tag of garblebloc and it will be valid for the authors group.

Finally, you can have song art for the song using an \"art.dds\" file within the SongInfo folder if a menu supports this feature.

### Lyrics
Refer to the [Lyrics](../How-to-create-Lyrics-for-a-song.) page.
### NoteMaps
Refer to the [NoteMaps](../How-to-create-Notemaps-for-a-song.) page.
### Misc
The \"bg.dds\" is an optional feature to have a background for the song to play if there is no 3D PV or video used for the song.  Please note that this will cover the ENTIRE background so if you do have a 3D PV or video, it will cover it.

More information will be added as more features are added.