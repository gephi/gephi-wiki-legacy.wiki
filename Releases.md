## Gephi 0.9.0 (Dec 20 2015)

### New features highlight

- Compatibility with Java 7 and 8 on all platforms
- Performance and memory-usage improvements thanks to a redesigned core
- New _Appearance_ module that merges the _Ranking_ and _Partition_ modules
- New palette chooser and generator for partitions. The generator algorithm is designed to find the most suitable color palette
- Multi-graph support, it's now possible to import multiple edges with different relationship types between nodes
- Dynamic graphs can now be represented by a collection of timestamps, in addition of intervals
- Multiple graphs can be imported at the same time, typically a collection of graphs at different timestamps

### Other new or improved features

- Auto-apply on dynamic partition ([#606](https://github.com/gephi/gephi/issues/#606))
- Workspace selection as tabs ([#1105](https://github.com/gephi/gephi/issues/#1105))
- Add Applications shortcut in DMG file ([#1117](https://github.com/gephi/gephi/issues/#1117))
- Implement directional zoom ([#1126](https://github.com/gephi/gephi/issues/#1126))
- Add progress when taking screenshots ([#1133](https://github.com/gephi/gephi/issues/#1133))
- Add support for color names and hex/oct codes in importers ([#1146](https://github.com/gephi/gephi/issues/#1146))
- Add edge color parsing in GML importer ([#1147](https://github.com/gephi/gephi/issues/#1147))
- Add multiple files import support ([#1150](https://github.com/gephi/gephi/issues/#1150))
- GEXF 1.3 support for import/export ([#1152](https://github.com/gephi/gephi/issues/#1152))
- Add Import Spreadsheet option to File menu ([#1155](https://github.com/gephi/gephi/issues/#1155))
- Update ForceAtlas2 adaptive speed to better formula ([#1158](https://github.com/gephi/gephi/issues/#1158))
- Add Noverlap layout ([#1161](https://github.com/gephi/gephi/issues/#1161))
- Add OpenOrd layout ([#1162](https://github.com/gephi/gephi/issues/#1162))
- Add clear UI hook for mouse selection configuration panel ([#1165](https://github.com/gephi/gephi/issues/#1165))
- Bundle JRE in Mac OS App ([#1170](https://github.com/gephi/gephi/issues/#1170))
- Print application log to output window ([#1171](https://github.com/gephi/gephi/issues/#1171))
- Add copy to clipboard context menu on Import's report panel ([#1182](https://github.com/gephi/gephi/issues/#1182))
- Add new edge filter based on edge type ([#1189](https://github.com/gephi/gephi/issues/#1189))
- Add filter that keeps only nodes that have self-loop ([#1203](https://github.com/gephi/gephi/issues/#1203))
- Add import support for TGF graph format ([#1240](https://github.com/gephi/gephi/issues/#1240))

### Removed features
- Remove hierarchical graphs support
- Remove support for 3D graph navigation
- Remove proprietary DB drivers (SQLServer, Teradata)
- Remove pie charts in context and partition modules
- Removed HITS statistics
- Removed Clustering module

### Bugfixes

- graphml `edgedefault` not handled to spec ([#147](https://github.com/gephi/gephi/issues/#147))
- Misleading average edge weights in dynamic networks ([#156](https://github.com/gephi/gephi/issues/#156))
- Color the edge with the opposite node color when selected in Overview ([#292](https://github.com/gephi/gephi/issues/#292))
- ImportController.getFileImporter() should match importer name and extension ([#319](https://github.com/gephi/gephi/issues/#319))
- DOT parser is broken ([#320](https://github.com/gephi/gephi/issues/#320))
- Control Command on Mac ([#327](https://github.com/gephi/gephi/issues/#327))
- Can't import two files on the same time ([#338](https://github.com/gephi/gephi/issues/#338))
- Excessive Redrawing of windows Mac OS X ([#401](https://github.com/gephi/gephi/issues/#401))
- Database edge list UI not remembering settings, and a validation error ([#451](https://github.com/gephi/gephi/issues/#451))
- Partition colors generated at each workspace switch ([#453](https://github.com/gephi/gephi/issues/#453))
- Colors in partition filter inconsistent with real partition colors Filters ([#455](https://github.com/gephi/gephi/issues/#455))
- Freeze color mappings across graphs ([#461](https://github.com/gephi/gephi/issues/#461))
- Partition not applicable after filtering ([#471](https://github.com/gephi/gephi/issues/#471))
- Change filter button aspect to "Stop" when filtering is active Filters ([#476](https://github.com/gephi/gephi/issues/#476))
- No way to reset workspace layout ([#480](https://github.com/gephi/gephi/issues/#480))
- Picking a second partition colour does not bring up the colour picker, but changes the colour ([#533](https://github.com/gephi/gephi/issues/#533))
- Edge filter reduces displayed thickness of UNfiltered edges ([#538](https://github.com/gephi/gephi/issues/#538))
- Preview outputs margin automatic fitting ([#572](https://github.com/gephi/gephi/issues/#572))
- Node label outlines offset in Preview ([#654](https://github.com/gephi/gephi/issues/#654))
- Appending to exiting graph resets layout ([#657](https://github.com/gephi/gephi/issues/#657))
- Export filter as a true/false column does nothing ([#680](https://github.com/gephi/gephi/issues/#680))
- Reset size option/dialog should default to the current default node size (10.0?) and not 1.0 ([#699](https://github.com/gephi/gephi/issues/#699))
- Catch blank nodes during CSV import ([#723](https://github.com/gephi/gephi/issues/#723))
- NumberFormatException when loading dot file containing "[H,S,V]" colors ([#739](https://github.com/gephi/gephi/issues/#739))
- Gephi isn't compatible with Java 7 and 8 on all platforms (Windows, Mac OS X, Linux) ([#748](https://github.com/gephi/gephi/issues/#748))
- No way to filter out nodes that do not have a particular value? ([#750](https://github.com/gephi/gephi/issues/#750))
- WTF: Gephi deletes my GML file ([#757](https://github.com/gephi/gephi/issues/#757))
- Make partition colors persistent with the attribute column ([#760](https://github.com/gephi/gephi/issues/#760))
- Incorrect average degree on directed graphs ([#767](https://github.com/gephi/gephi/issues/#767))
- Add edge issue: node id not displayed in the GUI Data Laboratory ([#782](https://github.com/gephi/gephi/issues/#782))
- UNION filter does not work ([#809](https://github.com/gephi/gephi/issues/#809))
- Gephi hangs when applying degree filter ([#813](https://github.com/gephi/gephi/issues/#813))
- Networkx gexf parser conflict with gephi ([#818](https://github.com/gephi/gephi/issues/#818))
- Error and file deletion when importing non-gzipped .gexf files ([#835](https://github.com/gephi/gephi/issues/#835))
- Error while exporting a graph as a GML file ([#905](https://github.com/gephi/gephi/issues/#905))
- GDF import defaults to "directed" edge type, should be "undirected" ([#906](https://github.com/gephi/gephi/issues/#906))
- Center on graph is not working on flat graph ([#916](https://github.com/gephi/gephi/issues/#916))
- Cannot open graph files in /tmp ([#918](https://github.com/gephi/gephi/issues/#918))
- Gephi generates invalid GML files ([#919](https://github.com/gephi/gephi/issues/#919))
- File can't have repeated column names ([#921](https://github.com/gephi/gephi/issues/#921))
- Gephi should be DPI-aware or offer a DPI setting ([#961](https://github.com/gephi/gephi/issues/#961))
- Duplicate dynamic attribute value in GEFX causes Gephi to fail silently ([#964](https://github.com/gephi/gephi/issues/#964))
- gephi shouldn't delete files when it can't open them ([#1041](https://github.com/gephi/gephi/issues/#1041))
- fail to parse valid DOT file if no node attribute present ([#1053](https://github.com/gephi/gephi/issues/#1053))
- Edge colors are unnecessarily dark ([#1060](https://github.com/gephi/gephi/issues/#1060))
- GraphML Importer doesn't recognize node attributes ([#1084](https://github.com/gephi/gephi/issues/#1084))
- Add icon to rename workspace action ([#1104](https://github.com/gephi/gephi/issues/#1104))
- Upgrade DBDrivers JDBC dependencies versions ([#1115](https://github.com/gephi/gephi/issues/#1115))
- Error when saving a project file if the file has been deleted ([#1119](https://github.com/gephi/gephi/issues/#1119))
- Gephi.app won't start from case-sensitive filesystem ([#1144](https://github.com/gephi/gephi/issues/#1144))
- ImportGML forces all columns to be string even though Double is parsed ([#1151](https://github.com/gephi/gephi/issues/#1151))
- Window title is truncated in some cases ([#1156](https://github.com/gephi/gephi/issues/#1156))
- Memory leak when closing projects ([#1157](https://github.com/gephi/gephi/issues/#1157))
- Control zoom so it can't move further than viewfield ([#1159](https://github.com/gephi/gephi/issues/#1159))
- Rectangle selection with ctrl key doesn't work on OS X ([#1166](https://github.com/gephi/gephi/issues/#1166))
- Filter duplicate doesn't properly clone properties ([#1190](https://github.com/gephi/gephi/issues/#1190))
- Support quoted attributes in DOT import ([#1195](https://github.com/gephi/gephi/issues/#1195))
- Color undirected edge with mixture of adjacent node colors in Overview ([#1211](https://github.com/gephi/gephi/issues/#1211))
- Preview display with retina display support ([#1222](https://github.com/gephi/gephi/issues/#1222))
- Make data laboratory refresh when the graph is filtered ([#1238](https://github.com/gephi/gephi/issues/#1238))

### API Changes

- The functionalities of `DynamicAPI` have either been replaced by native `GraphAPI` support or added to the `TimelineAPI`, effectively removing `DynamicAPI` from the codebase. The `TimeFormat` can be set via `setTimeFormat()` on `GraphModel`. Estimators are now configurable per column and can directly be set from the `Column`. Obtaining the minimum time bounds can now be obtained from the `TimeIndex` directly from `GraphModel`.
- The `createQuery()` method in `FilterController` now takes a `FilterBuilder` instead of a `Filter`. It allows to track down builders down to the query level.
- The `ImportAPI` now supports importing multiple graphs at the time and supports graph slices through an additional parameter on `ContainerLoader`. The `setTimestamp()` and `setInterval()` allows to define a point or period of existence for the entire graph. The `ImportController` also allow multiple containers to be processed through a new `process()` method. In parallel, `ImporterUI` now takes multiple importers and so does the `Processor` interface that now takes multiple containers.
- The `NodeFilter` and `EdgeFilter` interfaces now inherit from a new `ElementFilter` so it's easier to create filters that work at the element level.
- The `filter()` method in `Operator` now takes an array of `Subgraph` instead of `Graph`. This gives access to operations such as `union` or `not`.
- Remove `ClusteringAPI` from codebase. It needs a complete rewrite.
- Add ability to configure timezone with `setTimeZone()` on `ContainerLoader` in `ImportAPI`.
- Remove standalone `ContainerFactory` class in `ImportAPI` and replace it with `Container.Factory`. Also add the ability to configure the `TimeRepresentation` in `ContainerLoader`. Finally, add color parsing utility in `ImportUtils`. It can be used to parse color names or codes.
- The `AttributeModel` parameter in the `execute()` method of `Statistics` interface in `StatisticsAPI` has been removed as all features are now in `GraphModel`.
- The `ChangeListener` in `WorkspaceInformation` has been replaced with a `PropertyChangeListener`.
- Both `RankingAPI` and `PartitionAPI` have been replaced by a new `AppearanceAPI`, which supports both concepts. The SPI allows to create `Transformer` services, which can support either ranking or partition transformations. `Ranking` and `Partition` instances are defined in the API and gives access to underlying data. The core concept in appearance are functions, which wrap the transformation entirely and can be accessed in `AppearanceModel`.
- The _Processing_ dependency in `PreviewAPI` has been removed and replaced by regular Java2D. Therefore, the `ProcessingTarget` is now the `G2DTarget`. Also add a `resize()` method to facilitate integration.
- Addition of a `EdgeWeightMergeStrategy` enum to control the way parallel edge weights are merged in `ImportAPI`.
- Add ability to create `WorkspacePersistenceProvider` with a new SPI interface: `WorkspaceBytesPersistenceProvider`. The XML-based interface has being renamed into `WorkspaceXMLPersistenceProvider`.
- Importers can now use the `setValueString()` method on `ElementDraft`. This will automatically parse the value based on the declared type reducing parsing code on the importer side. If the type is already in the right type, use the `setValue()` instead.
- Refactoring of the import API. Introduction of a `ColumnDraft` interface which represents a to-be-created column and the method to manipulate them in `ContainerLoader`. The `NodeDraft` and `EdgeDraft` classes now inherits from a new `ElementDraft`, centralizing a lot of the code. The `EdgeDraftGetter` and `NodeDraftGetter` have been removed and their methods moved directly to the node/edge draft. New elements are now created using the `ElementDraft.Factory`, which can be obtained with the `factory()` method on `ContainerLoader`. Previously the `ContainerUnloader` returned an `AttributeModel`. This has been replaced with iterables over column drafts. The `EdgeDefault` enum becomes `EdgeDiretionDefault` and represents a graph-level configuration. The `EdgeDefault` is now edge-level configuration and can be set by `setEdgeDirection()` on `EdgeDraft`. Finally, convenient `setColor()` methods have been added to `ElementDraft`.
- Complete rewrite of the `GraphAPI` and add [GraphStore](http://github.com/gephi/graphstore) as dependency. The new API is entirely defined in the GraphStore project and Gephi makes it available through the `GraphAPI`. The `AttributesAPI` functionalities have been consolidated into the new graph API and therefore has been removed. There is too many API changes to be listed all but notable ones are the following.
    - All attribute features (e.g. add column) are now directly accessible from the `GraphModel`, and there's no more `AttributeModel`.
    - The `AttributeColumn` is renamed into `Column`, the `AttributeTable` is renamed into `Table`, `AttributeOrigin` is renamed into `Origin` and the `AttributeType` has been replaced by the direct usage of `Class` objects. Moreover, the `AttributeUtils` is now entirely static (i.e. no more needed to obtain an instance) and has multiple important additions such as full parse support.
    - The support for hierarchical graphs has been removed, but multi-graph support added. Each edge now can have a relationship type, and is zero by default. These types can be associated with an arbitrary label object, which can be configured in `GraphModel.addEdgeType()`.
    - All node/edge data are now directly accessible from the interface. For instance, attribute values can be retrieved with the `getAttribute()` methods. All properties such as color or position are also accessible directly on the Node/Edge interfaces.
    - Dynamic graphs can now be represented with timestamps as well. Intervals are still supported but the API user must configure the preferred representation through the `Configuration` (must be done at initialization). The way elements' existence overtime has been greatly simplified with the addition of timestamp/interval management methods on `Element`, which both `Node` and `Edge` extends. See for instance `addTimestamp()`, `addInterval()`, `getTimestamps()` or `getIntervals()`. Similarly, each attribute getter or setter in `Element` is available with timestamps and intervals parameters so attribute values over time can be configured. Behind the scenes, the dynamic types used are defined in `org.gephi.graph.api.types`.
    - There's a new `Subgraph` interface that extends `Graph` and is available from `GraphModel.getGraph(GraphView)`. This subgraph interface has additional features such as `union()` or `intersection()`.
    - The graph listening system with `GraphListener` has been entirely replaced with a pull-based system of observers. The system no longer sends events at each update but listeners can create observers, which periodically check if something has changed. There's multiple types of observers: `GraphObserver` for topology changes, `TableObserver` for new/removed columns and `ColumnObserver` for attribute value changes. These observers can obtain diff objects such as `GraphDiff` or `TableDiff` to exactly obtain what has changed.

## Gephi 0.8.2beta (Jan 03 2013)

### New features

- Add Retina Display support to the Mac OS X version
- Data Laboratory's time interval merge strategy now supports custom date format
- Improved parser for dynamic types. Literal strings are now supported.

### Bugfixes

- Filters 'Duplicate' does not work (issue 176)
- Exporting SVG File throws DomException due to invalid stroke-widths (issue 697)
- File name entered is lost when changing folder (issue 463)
- Datalab: can't export all columns (issue 628)
- NullPointerException when importing from database (issue 691)
- Filter on column created with regex causes crash (issue 663)
- "Long cannot be cast to a String" when either exporting a graph or saving a gephi file (issue 679)
- Mapping of Escape Keyboard Shortcut for "Save changes before closing?" dialog box (issue 686)
- DataLab: filling edge weight column doesn't work when dynamic (issue 619)
- Spreadsheet import of dynamic data: support of "infinity" (issue 631)
- Missing license headers (issue 664)
- Spreadsheet import and self-loops (issue 683)
- Timelime interval set in infinite loop (issue 712)
- OutDegreeRange broken (issue 651)
- Shortest path on filtered graphs fails (issue 650)
- Weighted degree computation fails (all values 0) when a filter is applied (issue 636)
- Dot parser fixes (issue 621)
- Filtering leads to Null Pointer exception when saving (issue 617)
- Partition percentages incorrectly composed across filters (issue 637)
- Start/end attributes are always imported using DATETIME format (issue 649)
- HeatMap / Shortest Path on undirected Graph wrongly paints / calculates (issue 630)
- Typo fix connetion to connection (issue 642)
- Timeline sparkline bug (issue 615)
- Fixes calculation of clustering coefficient on graph (issue 625)
- Unix timestamp support (issue 612)
- GML loading cannot accept scientific notation for float-type edge property (issue 300)
- GML export does not respect specs (issue 604)
- GEXF export outputs incorrect files (issue 570)
- Problems with export of PNG files (issue 601)
- Edge pencil: unable to set edge directedness (issue 549)
- Presets of "Preview settings" are incorrectly / not saved (issue 575)
- Option "Time intervals as dates" in Timeline (issue 613)
- 8.1 and 8.0 both freeze at start-up when on network (issue 592)
- Data laboratory max columns unintuitive (issue 590)
- Modularity with Edge Weight Causes Array Out-of-Bounds (issue 577)

### API Changes

- Add support for mouse listeners in Preview plugins. Create a PreviewMouseListener and implement MouseResponsiveRenderer interface in the renderers that use the listener.

## Gephi 0.8.1beta (Mar 29 2012)

### New features

- New Timeline with animation, custom bounds settings, date ticks and embedded sparkline.
- Ranking now supports local and global scale.
- Modularity (Community detection) adds edge weight support and resolution setting.
- Self-loop filter

### New localization

- Russian
- Chinese (China)
- Czech

### Performance

- Better Preview performance when edges hidden

### Bugfixes

- Exception when deserializing a preview preset (issue 554)
- ClassCastException when saving a gephi file after PDF export (bug 553)
- Dynamics: DateTime values are converted to numbers when workspace is duplicated. (issue 552)
- Cannot Preserve Z-Coordinate in GEXF exporter (issue 547)
- Gephi won't start on Mac OS X Lion because of a missing JAWT library (issue 542)
- Add a local/global scale button to Ranking (issue 541)
- Spreadsheet import: edge weight not imported (issue 540)
- NOT operator wrong with topology filters (issue 539)
- Multiple partition filters not named: cannot tell them apart (issue 537)
- AttributeContollerImpl should be renamed to AttributeControllerImpl (issue 530)
- Timeline - Set Custom Bounds does not support DATETIME (issue 529)
- Data Laboratory - Dynamic Attributes Edit function resets values (issue 528)
- DL exporter fix (issue 525)
- Validator of MySQL's "host" field (issue 521)
- Edge/Node attributes don't support datetime format (issue 518)
- Directed Graph cluster coefficient provides incorrect values in certain situations (issue 517)
- NullPointer in GUI when defining range Filters (issue 516)
- datalab: empty column fails edge csv import (issue 515)
- updateDimensions in PreviewController does not take into account node size (issue 514)
- Overview's graph area does not redraw edges automatically (issue 513)
- c+p correction: HITS hub chart was repeated twice in output. (issue 510)
- database import from Postgres does not handle node color attribute (issue 506)
- Incorrect Teradata JDBC url (issue 505)
- [Datalab] Duplicated nodes on import spreadsheet (issue 498)
- [Datalab] Failing silently to load attribute values on import spreadsheet (issue 497)
- Attribute Columns Property editors don't support dynamic numbers (issue 494)
- Arrows not hidden when edges hidden on Preview (issue 493)
- Some text appears garbled when loaded from a project file (issue 488)
- Exception when adding a new Perspective plugin development (issue 486)
- NullPointer Exception with Edge Labels (issue 478)
- Filter range does not filter if min == max (issue 477)
- Heatmap Tool Sometimes Doesn't Work (issue 472)
- deleting a field in data lab yields an error (issue 468)
- Email imports can't be cancelled (issue 466)
- Invalid XML character error when loading a gephi file (issue 465)
- Range Slider writes N/A if the min and max values are the same (issue 464)
- datalab: exception on hiding a column used to sort the table (issue 454)
- Can't build without Netbeans installed (issue 452)
- Auto-refresh not updated after changing the spline (issue 448)
- AttributeRangeFilter returns main graph when nothing matches filter (issue 435)
- Timeline need more precision when dealing with dates (issue 202)
- Degree Filter Not Filtering as Subfilter in Tookit (issue 69)
- UnsatisfiedLinkError on startup on Mac OS X (issue 44)

### API Changes

- Add a needsItemBuilder method to Renderer in Preview API. This helps to avoid building unnecessary items while refreshing preview.
- Preview API changes: Added a getDisplayName to Renderer and support for extending default preview renderers. Added a renderer manager to preview controlled with new methods in PreviewModel and PreviewController.
- Add a local scale flag in Ranking API. The value can be set from theRankingController.
- Add RangeFilter interface in Filters API to help create range filters. The filter system now automatically manages the range values and bounds. The Range object now also supports exclusive intervals.
- Add a new AttributableFilter filter type. This is useful for filters manipulating Attributable objects regardless whether they belong to a node or edge. Also note new useful abstract plugin implementations have been added to the FiltersPlugin module. Use AbstractFilter for any filter and AbstractAttributeFilter for filters based on attributes. Filter builders are also provided.
- Update to Netbeans Platform 7.1 and it's new perspective system. The PerspectiveMember SPI has to go away and will break compatibility. Top components now directly declare the perspective they belong to in the @TopComponent.Registration annotation, for instance roles = {"overview"} for the Overview perspective.
- Add a REPLACE_COLUMN event type in AttributeEvent.
- New Timeline API exposed as a stable API. Th API controls the Timeline UI component and the animation framework.
- Add a new TIME_FORMAT event in DynamicModelEvent. The event is triggered when the time format is initialized.
- Add a getGraphTable() in the AttributeModel. The GraphView elements can also have attributes using the same system as nodes and egdes. The data can be accessed through the Graph.getAttributes() method.

## Gephi 0.8beta (Oct 03 2011)

### New features

- New Preview architecture, one can now write Preview Plugins
- ForceAtlas2 layout algorithm, with multi-thread option
- Dynamic Ranking
- PNG Export
- Dynamic Metrics
- Data Lab node merging
- Node and Edge transparency in Preview
- Edge labels on curved edges
- Text outline now in Preview
- Database importer now supports time columns (start & end)
- Switch off the light in Overview (see the blueprint)
- DL Export (Thanks to Taras Klaskovsky)
- GML Export (Thanks to Taras Klaskovsky)
- NET Export (Thanks to Daniel Bernardes)
- K-core filter
- Inter and Intra partition filter
- Now supports SQLite databases
- Display the number of layout iterations in status bar when ended
- Recent Palette in Ranking
- Weighted degree now also for directed graphs

### New localization

- Portuguese (Brazilian) (Thanks to Célio Faria Jr)
- Japanese (Thanks to Siro Kida and Koji Chono)

### Performance
- Memory starvation manager
- Less memory usage with attributes

### Removed features

- Preview arrow design changes. Arrows now look like in Overview.
- Preview mini-labels have been removed, they might be readded later
- Mutual edges specific options in Preview

### Bugfixes

- Timeline need more precision when dealing with dates (bug 521937)
- Exception on range slider (bug 541808)
- Inconsistent label data from Overview to Preview (bug 660204)
- Statistics: sub-optimal modularity (bug 727701)
- Timeline cann't drag if the two sliders moved to the left (bug 745476)
- Missing Polish characters when exporting to pdf (bug 746740)
- Edge selection color is not correct on OSX (bug 752300)
- Workspace name truncated, hard to read (bug 758578)
- Average degree cannot be switched to directed / undirected (bug 760454)
- Window->Favorites appears in 0.8 alpha (bug 764494)
- Disable 'directed' on metric settings if the graph is undirected (bug 771318)
- Timeline does not work (exception) (bug 774455)
- Layout properties can't be saved in a language and loaded in another language (bug 783637)
- Preview: edge label not shown (bug 783868)
- Possible memory leak on Dynamic Range Filter (bug 784606)
- Edge attributes not saved in .gephi project file (bug 785268)
- Data Lab: Exception when selecting only one column for merging (bug 785269)
- Data Lab Import Spreadsheet should not ignore parallel edges (bug 785635)
- Data Laboratory: wrong edge type created (mutual instead of directed) (bug 787401)
- Data Lab: impossible to edit time intervals in a date format (bug 793163)
- Spelling of Proportionnal (bug 794358)
- Graphics errors when JOGL installed as a JRE/JDK extension (bug 799545)
- NPE if source/target is empty in GEXF import (bug 799574)
- Toolkit can't open .gephi files (bug 802101)
- Resizing edge sizes changes edge weight values (bug 803763)
- Preview does not use node label settings from overview tab (bug 805763)
- Data Lab 'Import Spreadsheet' dialogue should accept other file types than .csv (bug 806798)
- Edge weights not imported from CSV matrix (bug 808078)
- Preview tab: no option to switch off node borders? (bug 808606)
- Gephi runs out of memory without warning the user (bug 811373)
- Counter-intuitive filename in Data export dialog (bug 814178)
- NullPointerException when creating newProjects too quickly (bug 817170)
- Nodes and edges Id attribute dictionary is not properly created when loading a .gephi file (bug 818181)
- Database driver doesn't persist in Edge List Database import UI (bug 822316)
- NodeEqualNumberFilter does not work (bug 823038)
- Gephi does not build on JDK 7 (bug 823543)
- SVG node, edge export should include relevant node IDs as classes (bug 827706)
- Import Spreadsheet: need to trim column names (bug 829956)
- Layout list not sorted by name (bug 830149)
- In/Out degree metric is computed on the main graph instead of the visible graph (bug 830752)
- Layout is not giving the algorithm's number of iterations (bug 831782)
- Banner height issues, need a fixed height (bug 834400)
- NPE when running ClusteringCoefficient on a filtered graph (bug 852799)
- Missing node properties from dot file (bug 855410)
- 'The value column doesn't exist' error when opening a gephi file (bug 857595)
- Import fails for NET (Pajek) file with position/color data (bug 860825)
- GEXF export referes to v1.1 schema, should be v1.2 schema (bug 864484)

### API Changes

- Complete rewrite of the Preview API with a new SPI which allows to extend the Preview with new renderers, item builders or render targets. The API also now offers better customization through a central property system and is optimized for external applications as well. The API is also now considered as stable.
- New DynamicStatistics SPI in the StatisticsAPI module. The interface extends Statistics and implement the calculation of metrics over time.
- Important changes in graph events breaking API compatibility. The ADD_NODES and ADD_EDGES are merged into a ADD_NODES_AND_EDGES event. Similarly REMOVE_NODES and REMOVE_EDGES are merged into a REMOVE_NODES_AND_EDGES event. - GraphEventData remains the same and still contains both added/removed nodes and edges. Users may simply test if arrays returned by addedNodes(), addedEdges(), removedNodes() and removedEdges() are null before using them.
- Add new executeLayout(numIterations) method in LayoutController.
- The StatisticsController now supports synchronous algorithm execution through the execute(Statistics) method.
- Add new startAutoTransform() and stopAutoTransform() in Ranking API to control auto transformations. The model also allows to retrieve the ranking used in the auto transformation. An additional refreshRanking() method has been added in the RankingBuilder SPI for a smoother auto transformation support.
- Added a new AttributeRowsMergeStrategy interface to Data Laboratory API. This is a type of manipulator that defines and strategy for merging values of a row (node or edge) for an specific column. It should be used by other manipulators such as NodesManipulator MergeNodes
- Complete refactoring of the Ranking API to improve modularity and reach a stable version of the API. The API now also has a SPI for ranking builders and transformers. Instead of getNodeRanking() and getEdgeRanking in the model, we introduce the concept of element type and generalize methods to it. Use Ranking.NODE_ELEMENT to obtain a node ranking and Ranking.EDGE_ELEMENT for an edge ranking. Same idea for transformers, which are now defined by a unique name. Default transformers' name can be found in the Transformer interface. A RankingEvent has also been created. API users have to update to their client code to be compatible.
- Add a new interface nodes and edges share: Attributable. That allows to manipulate objects with attributes regardless if the object is a node or an edge. Node, Edge, NodeData and EdgeData now implements this interface, and a getAttributes() method has been added to Node and Edge to make development easier.

## Gephi 0.8alpha (Apr 08 2011)

### New features

- Spanish and French localization (Menu Tools > Languages)
- GEXF 1.2 support (partial)
- Integrate Email Spigot - create network from emails
- Add Neighbour Filter
- Improve support of meta-edges in Statistics and Filters
- Improve usability of Filters
- Edge weight option in PageRank, which can now be used by the algorithm
- Duplicate workspaces (Edit Menu)
- Open Recent menu in File
- Graph files now supports GZ compression
- Better Filters support in .gephi files
- VNA Import (Thanks to Vojtech Bardiovsky)

### Performance

- Label Adjust algorithm 3 times faster
- Saving/Loading projects is faster and use less memory

### Removed features

- Degree Power Law metric. Reason: this is not a metric but a fit on a model. The produced chart is not sufficient to link building service determine if data fits the model correctly.
- Watts-Strogatz generator, a brand new 'Scientific Generators' plugin is about to be released, including Watts-Strogatz and many others
- 'Open project' menu has been merged in simply 'Open'

### Bugfixes

(not copied)

### API Changes

- Add setCurrentQuery() method on FilterController
- Important change how modules save/load data into project files. The WorkspacePersistenceProvider interface from - ProjectAPI now uses StAX instead of DOM. The writeXML() method now uses XMLStreamWriter and readXML() XMLStreamReader. Backward compatibility can't be assured, modules have to use switch to StAX.
- Added support of shortcut keys, availability of items and sub-items creation to Data Laboratory context menu actions (NodesManipulator and EdgesManipulator). Also now Visualization API has an SPI for adding context menu actions (GraphContextMenuItem) to nodes like DataLaboratory does with NodesManipulator. Note that they share the interface ContextMenuItemManipulator from Data Laboratory API, so they are compatible, being able to reuse actions on nodes for Overview and Data Laboratory.
- Add removeMetaEdge(Edge) to manually remove meta edges. Add getTotalEdgeCount() method to globally count the number of edges, regardless if the edge is proper or meta.
- Add methods in Graph API to better combine edges and meta edges features. Add getEdgesAndMetaEdges(Node) and getTotalDegree(Node) methods, as well as their in and out variants for HierarchicalDirectedGraph.

## Gephi 0.7beta (Oct 01 2010)

## Gephi 0.7alpha4 (Apr 30 2010)

## Gephi 0.7alpha3 (Mar 31 2010)

## Gephi 0.7alpha2 (Feb 17 2010)

## Gephi 0.7alpha (Feb 08 2010)