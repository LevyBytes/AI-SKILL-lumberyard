# Texture Settings Editor: Migrate RC.ini Settings to the Texture Settings Editor

<a id="source-migrate-rcini-settings-to-the-texture-settings-editor"></a>

Your default texture presets are kept by the Resource Compiler inside the `rc.ini` file. As of Lumberyard 1.18, the Texture Settings Editor relies on `ImageBuilderDefaultPresets.settings` in its place.

Carrying your settings over from the Resource Compiler to the Texture Settings Editor is something you have to do by hand.

**Example**
Inside `rc.ini`, the settings are grouped by preset, and each preset carries the format for every device. The `Albedo` preset, for example, is stored like this.

```
[Albedo]
pixelformat=BC1
pixelformat:es3=ETC2
pixelformat:ios=PVRTC4
maxtexturesize:es3=512
rgbweights=ciexyz
powof2=1
mipmaps=1
colorspace=sRGB,auto
filemasks=*_diff*
```
The `ImageBuilderDefaultPresets.settings` file uses a format Lumberyard is able to serialize.
The next example holds the PC `Albedo` preset, trimmed to just the parts matching the settings used in `rc.ini`. When you edit the PC `Albedo` preset, apply the same edit to the other platforms as well so the change reaches every platform.

```
<ObjectStream version="3">
...
    <Class name="AZStd::string" field="value1" value="pc" type="{03AAAB3F-5C47-5A66-9EBC-D5FA4DB353C9}"/>
    ...
        <Class name="PresetSettings" field="value2" version="1" type="{935BCE3F-9E76-494E-9408-47C5937D7288}">
            <Class name="AZ::Uuid" field="UUID" value="{08A95286-ADB2-41E4-96EB-DB48F4726D6A}" type="{E152C105-A133-4D03-BBF8-3D4B2FBA3E2A}"/>
            <Class name="AZStd::string" field="Name" value="Albedo" type="{03AAAB3F-5C47-5A66-9EBC-D5FA4DB353C9}"/>
            <Class name="unsigned int" field="RGB_Weight" value="2" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
            <Class name="unsigned int" field="SourceColor" value="1" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
            <Class name="unsigned int" field="DestColor" value="2" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
            <Class name="AZStd::vector" field="FileMasks" type="{99DAD0BC-740E-5E82-826B-8FC7968CC02C}">
                <Class name="AZStd::string" field="element" value="_diff" type="{03AAAB3F-5C47-5A66-9EBC-D5FA4DB353C9}"/>
            </Class>
            <Class name="AZStd::string" field="PixelFormat" value="BC1" type="{03AAAB3F-5C47-5A66-9EBC-D5FA4DB353C9}"/>
            <Class name="bool" field="IsPowerOf2" value="true" type="{A0CA880C-AFE4-43CB-926C-59AC48496112}"/>
            <Class name="AZStd::unique_ptr" field="MipMapSetting" type="{2CB9DED6-5513-5BB1-A4EC-8E92A591BB81}">
            <Class name="MipmapSettings" field="element" version="1" type="{9239618E-23A6-43C8-9B87-50528CBFA6FF}">
                <Class name="unsigned int" field="MipGenType" value="5" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
                <Class name="Color" field="BorderColor" value="0.0000000 0.0000000 0.0000000 0.0000000" type="{7894072A-9050-4F0F-901B-34B1A0D29417}"/>
                <Class name="unsigned int" field="StreamableMips" value="0" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
            </Class>
        </Class>
...
```

Prerequisites: [owning command, object or section context](overview.md).
