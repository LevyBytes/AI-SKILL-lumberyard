# Customizing a Lightning Arc Preset: Customizing a Lightning Arc Preset

<a id="source-customizing-a-lightning-arc-preset"></a> <a id="source-customizing-a-lightning-arc-preset-1"></a>

Your lightning arc entity can be tailored through the presets in the `lightningarceffects.xml` file. You're also free to duplicate an existing preset and tweak the copy to build presets of your own.

**To use a lightning arc preset**

1. Inside Lumberyard Editor, grab the **Select** tool and click the lightning arc entity you want to customize.

1. Within a text editor, open `\dev\Gems\LightningArc\Assets\libs\lightningarc\lightningarceffects.xml`, found under the Lumberyard root directory (`lumberyard_version\dev`).

1. Pick one of the presets already in the `lightningarceffects.xml` file (the part after **Arc name** in the example) and, back in Lumberyard Editor under **Entity Properties**, type that **Arc name** into the **ArcPreset** field.

For instance, type **ExtendedArc** or **KickSparks** — both existing preset names shown in the `lightningarceffects.xml` file below. Only part of the file appears here; open it on your own machine to read the whole thing.

```xml
      <LightningArc>

<Arc name="Default">
   		<param name="lightningDeviation" value="0.2" />
   		<param name="lightningFuzzyness" value="0.1" />
   		<param name="branchMaxLevel" value="1" />
   		<param name="branchProbability" value="2.0" />
   		<param name="lightningVelocity" value="0.6" />
   		<param name="strikeTimeMin" value="0.35" />
   		<param name="strikeTimeMax" value="0.35" />
   		<param name="strikeFadeOut" value="0.6" />
   		<param name="strikeNumSegments" value="6" /> 
   		<param name="strikeNumPoints" value="5" />
   		<param name="maxNumStrikes" value="6" />
   		<param name="beamSize" value="0.2" />
   		<param name="beamTexTiling" value="0.25" />
   		<param name="beamTexShift" value="0.05" />
   		<param name="beamTexFrames" value="4.0" />
   		<param name="beamTexFPS" value="15.0" />
   	</Arc>

<Arc name="ExtendedArc">
   		<param name="lightningDeviation" value="0.1" />
   		<param name="lightningFuzzyness" value="0.05" />
   		<param name="branchMaxLevel" value="1" />
   		<param name="branchProbability" value="10.0" />
   		<param name="lightningVelocity" value="0.25" />
   		<param name="strikeTimeMin" value="2.0" />
   		<param name="strikeTimeMax" value="2.0" />
   		<param name="strikeFadeOut" value="1.0" />
   		<param name="strikeNumSegments" value="6" /> 
   		<param name="strikeNumPoints" value="6" />
   		<param name="maxNumStrikes" value="5" />
   		<param name="beamSize" value="0.18" />
   		<param name="beamTexTiling" value="0.25" />
   		<param name="beamTexShift" value="0.05" />
   		<param name="beamTexFrames" value="4.0" />
   		<param name="beamTexFPS" value="18.0" />
   	</Arc>

<Arc name="KickSparks">
   		<param name="lightningDeviation" value="0.2" />
   		<param name="lightningFuzzyness" value="0.1" />
   		<param name="branchMaxLevel" value="1" />
   		<param name="branchProbability" value="3.0" />
   		<param name="lightningVelocity" value="16.0" />
   		<param name="strikeTimeMin" value="0.0" />
   		<param name="strikeTimeMax" value="0.05" />
   		<param name="strikeFadeOut" value="0.05" />
   		<param name="strikeNumSegments" value="6" /> 
   		<param name="strikeNumPoints" value="5" />
   		<param name="maxNumStrikes" value="6" />
   		<param name="beamSize" value="0.1" />
   		<param name="beamTexTiling" value="0.75" />
   		<param name="beamTexShift" value="0.15" />
   		<param name="beamTexFrames" value="4.0" />
   		<param name="beamTexFPS" value="15.0" />
   	</Arc>
</LightningArc>
```
