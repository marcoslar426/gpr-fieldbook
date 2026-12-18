# GPR Fieldbook

Created by Marcos Larson

Open index.html in a current desktop Chrome or Edge browser. To deploy as a static site, extract only this package into the published directory with index.html at the root. No build step or API key is needed. Keep survey exports, project HTML files and reports outside the public repository. This app has no authentication or shared database. Use access-controlled hosting for restricted audiences.

## Field use
- Download the standalone HTML before leaving the office. The guide PDF is also embedded.
- Choose New survey. Select one GNSS-enabled Leica DS4000 Survey folder matching the tested format. Keep all original files. The reader expects Web Mercator .path records, paired 200/900 MHz Array01/02 .data and .index files, 576 stored samples, 0.25 ns sampling and 2 to 16,000 traces per channel per pass. Check swath counts and inspect tracks. It does not validate RTK fix throughout.
- Open the downloaded HTML in a browser. Save project copy before leaving. The original raw radar files are separate. Project copies contain location data and reviewer information. Open only trusted HTML files.
- Online aerial maps request the viewed area from Indiana Geographic Information Office or USGS (USDA NAIP or USGS base). Check imagery coverage in report preview. Other functions work offline.
- Features accepts individual observations or CSV with name,type,latitude,longitude. Use signed decimal degrees with matching datum. Supply simple values without commas. No elevation is inferred.
- Export ArcGIS GeoJSON as separate layers. Use JSON To Features with Point or Polyline. DXF R12 and coordinate CSV use local survey units by default or the grid selected under Coordinate system. DXF R12 has no embedded drawing units. Set units in the destination. The optional matching .prj describes the selected State Plane system.
- PDF report uses the browser print dialog. Choose Save as PDF and disable browser headers and footers.
- All interpretations and depths require verification. Do not use this software as excavation clearance.

## References
- https://shop.leica-geosystems.com/sites/default/files/2025-06/1031237_Leica_DS4000_UM_v1-0-0_en.pdf
- https://www.epa.gov/environmental-geophysics/ground-penetrating-radar-gpr
- https://basemap.nationalmap.gov/arcgis/rest/services/USGSImageryOnly/MapServer
- https://portal.listech.com/liscad/help/cad/topics/FileImport.htm
- https://pro.arcgis.com/en/pro-app/latest/tool-reference/conversion/json-to-features.htm

## State Plane
Choose the zone, datum realization and units shown on the job control sheet. Save a project copy to retain them. Available in Settings, New survey, Features and Export. For older projects use Open a saved survey in the updated app. Legacy Telecom lines are orange Communication cables.

State Plane 1983 projection only, assuming geographic input in the same NAD83 realization. No horizontal datum shift, epoch adjustment, grid-to-ground factor, site calibration or vertical conversion. A bounds check cannot identify the correct zone. Validate independent control against the CS20. Geographic KML and GeoJSON use the input geographic coordinates as WGS84-compatible. Choose display units in Settings.
Indiana East and West offer US survey feet (ftUS) and metres. Michigan North, Central and South offer international feet (ft) and metres. Includes NAD83(2011) options for other supported US zones. Only listed zones are supported.
Feature CSV supports name,type,easting,northing when State Plane input is selected. Use the exact grid and units shown. No thousands separators.
Projection parameters and WKT derived from the EPSG Dataset using PROJ / pyproj. https://epsg.org/ and https://proj.org/


## Depth tools
Settings selects international feet, US survey feet or meters. A State Plane grid keeps its published units. Legacy ft and ft/ns CSV fields use international feet. Use the display_units, distance and estimated_depth fields for chosen units.
Open Calibrate depth on a swath. Set both channel time zeros. Choose verified cover, fit an isolated arch, use a soil example or enter a speed. Estimated cover is half the velocity times corrected two-way travel time. Fit uses a fixed apex and minimizes time residuals over the marked arms of a point-target hyperbola. The same uniform velocity applies to both channels. An apparent velocity is sensitive to offset, target radius, crossing angle, layering and time zero. Check independently. Soil values are illustrative only.
A map rectangle overrides swath, which overrides project. The newest matching rule wins within each level. Remove overrides under Saved calibrations. The seven-page guide and interactive guide explain these controls.
Select map markers or notebook rows in order to connect reference points, field shots and radar picks. Each point belongs to one named line at a time. Save project copy to retain all points, links and depth settings. Picks CSV is for radar picks only.
https://www.pure.ed.ac.uk/ws/files/289289959/Hyperbola_Fitting_Revised.pdf

## Phones
Open https://marcoslar426.github.io/gpr-fieldbook/ and choose Open a saved survey. Transfer project JSON or HTML privately from your computer. Switch views with Map, Radar, Picks and Files. Enlarge profiles and swipe across the image for precise picks. Save JSON under Files before leaving or refreshing. There is no cloud sync. Use desktop Chrome or Edge for raw folder imports.

## Dense surveys
Open older HTML or JSON projects with Open a saved survey. In Swaths mode, click a track to move the approximate orange guide. At overlaps choose the pass. Radar position uses forward progress and can be wrong on reversals, curved paths or GNSS gaps. Review original files as needed.
- Build line includes new picks in selection order. Locate and Select work with survey references and imported features. With two points, View projects the last segment to nearby tracks up to 65 ft ahead. Unassigned points within 2 ft of that direction can be selected. Check every vertex. Extend continues a saved line. A point can belong to one line.
- Suggest hyperbolas scores bilateral curved bands against flat bands in current background-removed channel previews. It uses example velocities independent of depth calibration. Sensitivity changes the threshold and number shown. It can miss crossings and match unrelated patterns. No utility classification or depth is inferred. Only accepted picks are exported. Reset dismissed affects the active pass.
- Remove swath excludes its track and parks picks in project backups. Remaining line vertices may bridge a gap. Review them and any shared calibrations. Restore under Removed. A skipped unreadable file requires a new import. Keep raw files.
- Turn off track inclusion in the KML/DXF or report controls to emphasize interpretations. GeoJSON offers separate tracks and lines.
- Features accepts signed decimal degrees or packed DD.MMSS and optional reversed values. Confirm format and coordinate frame with control before use.
- Auto aerial uses [Indiana orthoimagery](https://di-ingov.img.arcgis.com/arcgis/rest/services/DynamicWebMercator/Indiana_Current_Imagery/ImageServer) near Indiana and [USDA NAIP via USGS](https://imagery.nationalmap.gov/arcgis/rest/services/USGSNAIPImagery/ImageServer) elsewhere in the contiguous US at detailed zooms. Switch providers manually near borders or gaps. Image alignment and detail vary.

## GPS review and alignment

Import one raw survey folder including the .nmea and .swath files. Review the fixed, mixed, float, standalone, differential, no-fix and unverified results. Fieldbook uses GGA messages within the estimated radar recording interval when timing is available, otherwise the full log. Gaps over two seconds within that interval flag a swath. A fixed status cannot establish accuracy or alignment. Older saved files without logs appear unverified. Reimport raw files in a separate project to assess them.

Select flagged and exclude to park those swaths and picks outside view and exports. Restore them from Removed. Unreadable profiles and missing paths are listed separately and require reimport. The RTK-only switch filters map tracks only. Interpretations remain visible. Check lines and calibration regions after any exclusion or move.

Import known points through Features. Under Align choose the selected swath, all swaths or the aerial. Pick a known destination, then tap the same physical feature on the highlighted profile path or image. Repeat with independent controls. All-swath mode allows choosing a different source swath per pair. The mean east and north shift is applied without rotation or rescaling. Inspect residuals and verify against a held-out control. Manual entries are additional shifts. Individual offsets add to the all-swath offset. Reset acts on the selected scope only.

Save a project copy to retain raw coordinates and adjustments. Track GeoJSON includes quality and total shifts in international feet. Background shifts affect display and report imagery only. Always verify survey control before relying on alignment.

## Interpretation workspace

Profiles keeps the usual two-channel view. Turn on Magnifier to inspect a return. Both indicates a second shape candidate within 0.6 international feet along the same pass and 4 ns after channel time-zero adjustment. Timing thresholds and evidence labels are exploratory heuristics. They have not been validated for identifying utilities.

- Compare centers up to four active profiles on the closest location to a selected station. Use Set center, then click the main profile. Review the physical separation. The sections use the same displayed distance span, with opposite passes flipped. Processing pair compares two normalized dual-gain previews.
- Signal check reads raw trace flags saved at import and optionally flags abrupt preview changes and weak deeper returns. Run Check all active swaths before exporting the flag log. Unmapped skipped files have no footprint. Older projects without raw checks need raw reimport for full analysis. Coverage is an approximate convex outline of visible active scan paths. Verify the true boundary and gaps manually.
- Trace starts with selected observations or features. Two points constrain the search direction. Inspect nearby saved points and up to six nearby passes. Reject hides a proposal, Modify lets you place a new apex, Add to draft stages the connection, and Finish draft names the line. Accepted picks can be exported as observations before finishing a route. No suggestion establishes continuity. A change of time can reflect changing depth, calibration or soil. Inferred map routes are dashed. Only enter a verification source for an independently checked entire line. The verification field is an operator statement.
- Depth slice uses local estimated depths and enables depth display. It filters saved picks on the map and profiles. It is not a continuous subsurface image. Routes are hidden during slicing. Switch to Profiles to resume editing. Exports include all active picks.

Review raw traces and independent evidence before relying on any interpretation. Never use these screens for excavation clearance.
