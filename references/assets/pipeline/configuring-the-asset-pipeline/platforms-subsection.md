# Configuring the Asset Pipeline: Platforms Subsection, Jobs Section, MetaDataTypes Section

<a id="source-platforms-subsection"></a> <a id="source-jobs-section"></a> <a id="source-metadatatypes-section"></a>

The `Platforms` subsection is where you turn operating systems on and off for the whole project. Keep in mind that "disabling" means the game project leaves the named operating system out. Disable an operating system and its related assets get stripped out, freeing the disk space they took up.

In the example below, PC is on while the other operating systems sit commented out.

```
[Platforms]
pc=enabled
;es3=enabled
;ios=enabled
;osx_gl=enabled
```

Since an operating system defaults to `disabled`, the commented-out ones in the example stay off.

To switch on an operating system that's already in the `[Platforms]` subsection, delete the semicolon so its line is no longer commented out.

When an operating system you want isn't in the list, you can add it — but you'll also have to deal with OS-related differences such as image formats. That means changing the asset processor's code (and possibly the image compiler and other builders).

If you're on the `rc.exe` pipeline, the operating systems you name are passed along as parameters to the `rc.exe` program.

The operating system Lumberyard itself runs on is on by default, so that line can stay commented out. For instance, when Lumberyard is running on Mac, the `osx_gl=enabled` line can be left commented out.

Running `AssetProcessor.exe` or `AssetProcessorBatch.exe` on a build server lets you pick which operating systems to enable through this command-line parameter: `/platforms=comma-separated-list`

This command-line parameter switches on only the operating systems you list, no matter which host platform is running the tools.

The `platforms` command-line parameter accepts tags as well, for instance: `AssetProcessorBatch.exe /platforms=tools,es3`

### Jobs Section

Reach for the `Jobs` section to govern how many jobs run in parallel, as the example below shows.

```
; ---- The number of worker jobs, 0 means use the number of logical cores
[Jobs]
minJobs=1
maxJobs=0
```

A `maxJobs` value of zero means use as many cores as you've got. Set it to anything else and the cores in play are capped at the number you give.

### MetaDataTypes Section

Use the `MetaDataTypes` section to let the asset system know that certain file types are bound to other files sharing their folder. These declarations steer how side-by-side assets get compiled, as the example below shows.

```
[MetaDataTypes]
exportsettings=
animsettings=i_caf
Animations/SkeletonList.xml=i_caf
cbc=abc
fbx.assetinfo=fbx
```

The entries on each side of the equals sign name the file extensions of asset files living in the same folder. When a file bearing the left-hand extension changes, the file with the right-hand extension has to be rebuilt as well, provided it shares the same filename. Take the line `animsettings=i_caf`: it means a change to a file called `example.animsettings` triggers a recompile of `example.i_caf`.

Take the line `exportsettings=`: whenever any file ending in `.exportsettings` changes, every asset file whose name matches that `.exportsettings` file gets invalidated. For instance, a change to `MyImage.TIF.exportsettings` invalidates `MyImage.TIF`.

In the `Animations/SkeletonList.xml=i_caf` example, the left side isn't an extension but a particular file. Each time `Animations/SkeletonList.xml` changes (note that the forward slash signals a directory path), all files carrying the `.i_caf` extension are invalidated.

**Note**
With the Asset Builder SDK, you can spell out your dependencies on other files directly. That reduces how much the `[MetaDataTypes]` section matters.


Prerequisites: [owning Configuring the Asset Pipeline context](platforms-section.md).
