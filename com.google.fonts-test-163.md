#### Originally requested at
https://github.com/googlefonts/fontbakery/issues/1488

#### Status
Implementation is a WIP.

Needs confirmation that the issue actually exists, though.

#### test ID
com.google.fonts/test/163

#### Title
"Combined length of family and style name must not exceed 20 characters."

#### Description
"Makes sure the concatenation of familyname and stylename entries in the name table do not exceed a reasonable size of maximum 20 chars."

#### Rationale
According to a Glyphs tutorial (available at https://glyphsapp.com/tutorials/multiple-masters-part-3-setting-up-instances), in order to make sure all versions of Windows recognize it as a valid font file, we must make sure that the total length of the familyname and stylename strings in the name table do not exceed 20 characters.

#### Affects
Some unspecified versions of Windows may be affected.

#### Examples of failures
No actual example is currently known. This test is inspired on recommendations from a Glyphs tutorial.