# Entity Search and Integration

## Resource and Materials

* Demo:
  * @text+: https://tppssi-demo.saw-leipzig.de/
    * Enable Entity Search in settings
    * Switch to _Advanced Search_ (Only supported there)
      * Trigger entity suggestions by typing `@` in the query input field (uses [lobid-API](https://lobid.org/gnd) for [GND](https://www.dnb.de/EN/Professionell/Standardisierung/GND/gnd_node.html) entities IDs)
    * Switch to _Results View_, enable _annotation layer view_
      * Tokens or Spans may be underlined where Entities can be annotated, by hovering an info box will pop up that uses the GND to fetch meta information about an entity by using its ID

## Motivation

Searching using an entity ID
* cover alternative forms (spelling mistakes, historical forms)
* synonyms, synsets
* co-references/mentions: "he"/"she"/"they", "the person", ...
* disambiguation (homonyms; same spelling but different person or different word usage based on context)

## Questions

* Which IDs to support
* Entity ID resolution (due to different vocabularies)
  * on endpoint or client (FCS Aggregator, search support) side
* Idea: FCS client (FCS Aggregator) with keyword expansion using entity ID to generate list of word forms for native search

## Implementation and Extension of FCS

* _Advanced Search_ with new _Layer Type Identifier_ of `entity` that can be used to annotate tokens/spans with entity IDs (prefixed or full URIs)
  * _FCS-QL_ can then search with the `entity` field type, custom identifier may be used to distinguish between different entity layers
  * Q: Should entity IDs be fully resolved URIs or can then be short identifiers?  
    Q: If short identifiers (e.g., a number or string) should they be prefixed with the knowledge base identifier (e.g., `wikidata:`, `gnd:`, `geonames:`) or are they distinguishable using the layer with its ID? Searching in the generic `entity` layer would make using prefixed entity IDs better for disambiguation.
    Q: Are prefixed variants easier for users for searching? (also for input support?)
* in [Vuetify FCS Frontend (demo)](https://tppssi-demo.saw-leipzig.de/) with custom search input support (ID suggestions) and visualization (see [section _Resource and Materials_](#resource-and-materials))
* Entity search "mode" in [FCS Aggregator](https://github.com/clarin-eric/fcs-sru-aggregator) to generate search queries (using IDs) for both _Advanced Search_ and _Lexical Search_ (see [LexFCS - FCS for Lexical Resources](Extension%3A-LexFCS)) for aggregated results over multiple search query types