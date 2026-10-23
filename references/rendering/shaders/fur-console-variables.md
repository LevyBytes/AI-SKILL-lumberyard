# Fur Console Variables: Fur Console Variables

<a id="source-fur-console-variables"></a> <a id="source-fur-console-variables-1"></a>

****

| Console Variable Name | Value Range | Description |
| --- | --- | --- |
| r_Fur | [0,2] | Specifies how fur draws: `0` skips fur drawing, so the result looks much like Illum; `1` uses transparent alpha-blended passes; `2` uses opaque alpha-tested passes. |
| r_FurDebug | [0,8] | Toggles various visual debug information for fur rendering: `1` shows base/tip sample validity, with red marking a valid base, green a valid tip and yellow both; `2` shows the base/tip choice, with red for base and green for tip; `3` offscreen UVs for the base deferred sample (gray = onscreen); `4` offscreen UVs for the tip deferred sample (gray = onscreen); `5` final lighting with all base lighting selected; `6` final lighting with all tip lighting selected; `7` fur length scaling; `8` fur animation bending velocity. |
| r_FurDebugOneShell | [0, ∞ ) | When the given shell number is present, draws that shell alone, for extra fur-rendering debugging. |
| r_FurFinPass | [0,1] | Toggles whether an opaque, alpha-tested silhouette fin pass is drawn for fur rendering. |
| r_FurFinShadowPass | [0,1] | Toggles whether alpha-tested silhouette fins are drawn during shadow passes. |
| r_FurMaxViewDist | [0.0, ∞ ) | Sets the farthest distance at which fur shells still get drawn. |
| r_FurMovementBendingBias | [0.0, 1.0] | Sets the motion bending bias for fur. The nearer to 0, the stronger the fur's motion bending appears. |
| r_FurShellPassCount | [0, ∞ ) | Largest number of fur shell passes drawn per object. |
| r_FurShowBending | [0, 1] | While on, draws debug lines that show the normals and fur combing vectors over a mesh. |
