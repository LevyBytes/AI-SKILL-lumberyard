# Using Delta Compression in Lumberyard Networking: AZ::Vector3 Values

<a id="source-azvector3-values"></a>

How compressed float datasets behave carries over to delta compression of `AZ::Vector3` values too. The difference is that each of the vector's coordinate values packs into one byte, for at least three bytes total. That stacks up well against the twelve bytes an uncompressed `AZ::Vector3` value demands.


Prerequisites: [owning command, object or section context](delta-compression-overview.md).
