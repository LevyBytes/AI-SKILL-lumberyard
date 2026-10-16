# Releasing Lumberyard projects for Android: OBB resource compiler jobs and release-only execution



1. In a text editor, open the file `lumberyard_install_dir\dev\Code\Tools\RC\Config\rc\RCJob_project-name_Android_MakeObb.xml`.

1. Edit the file to create the OBBs you want to build.
   + **If building only a main OBB:** Edit the `<Properties>` values to point at exactly the files you want included in and left out of the main OBB. By default, the whole cache is included while everything the engine needs bundled into the main APK to start up is excluded.
   + **If building only a patch OBB:**

1. Edit the `zip` attribute on the `PakAssets` and `PakUnpackedAssets` jobs so its references go from `${obb_pak}` to `${obb_patch_pak}`.

```
        <PakAssets>
            <Job sourceroot="${src_game}" input="${assets_files}" zip="${obb_patch_pak}" exclude="${assets_files_excludes}" />
        </PakAssets>
        
        <PakUnpackedAssets>
            <Job sourceroot="${tmp_folder}" input="*.*" zip="${obb_patch_pak}" exclude="" />
        </PakUnpackedAssets>
```


1. Edit the `<Properties>` values to point at exactly the files you want included in and left out of the patch OBB. By default, the whole cache is included while everything the engine needs bundled into the main APK to start up is excluded.
   + **If building both patch and main OBBs:**

1. Copy the existing `PakAssets` job to a new job, `PakPatchAssets`. Set this new job's attribute values as follows.
        + Change the `input` value to `${patch_files}`.
        + Change the `zip` value to `${obb_patch_pak}`.
        + Change the `exclude` value to `${patch_files_excludes}`.

```
        <PakPatchAssets>
            <Job sourceroot="${src_game}" input="${patch_files}" zip="${obb_patch_pak}" exclude="${patch_files_excludes}" />
        </PakPatchAssets>
```


1. Add the following new attributes to `<Properties>`.
        + `patch_files` – The files to fold into the patch OBB. Keep anything from the APK **out** of this, and limit it to the main-OBB files that are actually being patched. When the only files you're patching live in your APK, upload a fresh version to the Google Play Store and have users update the main distributable instead.

Give this value as a semicolon (`;`)-separated list of file paths relative to the asset cache. Globbing is supported.
        + `patch_files_excludes` – Whatever in the cache you'd rather leave out of the patch OBB. Unless you're deliberately pulling assets from the APK or the main OBB into your patch, this value should fold in the string `${assets_files};${assets_files_excludes}`.

Format this value as a semicolon (`;`)-separated list of file paths taken relative to the asset cache. Globbing is supported.
**Tip**
 To hold onto the default `assets_files_excludes` list, we suggest renaming it `engine_files_excludes` and pulling that property into both your `patch_files_excludes` and `assets_files_excludes`.

```
        
        <Properties
            assets_files="main-obb-assets"
            patch_files="patch-obb-assets"

engine_files_excludes="*cmakelists.*;editor\*.*;${levels_pak_excludes};${game_data_pak_excludes};${engine_pak_types};${engine_pak_excludes};${gems_pak_types};${gems_pak_excludes};${pak_files};${pak_files_excludes};${basic_types}"
            assets_files_excludes="assets-not-in-main-obb;${engine_files_excludes}"
            patch_files_excludes="assets-not-in-patch-obb;${engine_files_excludes}"
        />
```


The job that creates the APK expansion files only runs during a **release** build. You can always run **debug** or **profile** builds without producing new OBBs.


Prerequisites: [owning Releasing Lumberyard projects for Android context](configure-your-signing-key.md), [OBB version, download and distribution constraints plus project configuration](create-expansion-files-obbs.md).
