## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Information Artifact Ontology (IAO)

[Explore in WebVOWL](https://webvowl.thompsonaxiomata.com/#iao-official) · [Atlas record](https://thompsonaxiomata.com/atlas/record/iao/) · [Learn](https://learn.thompsonaxiomata.com/) · [Ontology services](https://thompsonaxiomata.com/services/ontology-development)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Information Artifact Ontology (IAO) architecture: top level, information, parts and symbols"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

This fork is maintained by Brent Alexander Thompson, [Thompson Axiomata LLC](https://thompsonaxiomata.com/). The map and starter kit are independent additions. The ontology is the work of its original authors, whose README and license follow.

---

## Information Artifact Ontology · Independent study guide

[Explore Information Artifact Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#information-artifact-ontology) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/iao/) · [Publisher resource](https://github.com/information-artifact-ontology/IAO)

v2026-03-30 · 2026-04-10 · IAO contributors. Main IAO OWL distribution. [Publisher download](https://raw.githubusercontent.com/information-artifact-ontology/IAO/v2026-03-30/iao.owl)

<p align="center"><a href="https://thompson-axiomata.github.io/IAO/"><img src="https://raw.githubusercontent.com/thompson-axiomata/IAO/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Information Artifact Ontology, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/IAO/) · 194 classes, 53 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/iao.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/iao> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/iao/> |
| **License** | [CC BY 4.0](https://obofoundry.org/ontology/iao.html) |

IAO models information entities. Distinguish a test report from the physical module it describes.

```mermaid
flowchart LR
    A["Test report"] -->|"is about"| B["Solar module"]
    B -->|"described by"| C["Data sheet"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [information-artifact-ontology/IAO](https://github.com/information-artifact-ontology/IAO) at [`3006aedacb`](https://github.com/information-artifact-ontology/IAO/commit/3006aedacbf813ffd1d2ac15cda10766ca9ed388). The diagram, documentation and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/IAO/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=IAO">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=IAO">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=IAO">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=IAO">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=IAO">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=IAO">Book a call</a></p>

---

[![Powered by the ROBOT](https://img.shields.io/static/v1?label=Powered%20by&message=ROBOT&color=green&style=flat)](http://robot.obolibrary.org/)
<a href="http://dashboard.obofoundry.org/dashboard/iao/dashboard.html"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FOBOFoundry%2Fobo-dash.github.io%2Fgh-pages%2Fdashboard%2Fcl%2Fdashboard-qc-badge.json" /></a>
<a href="http://dashboard.obofoundry.org/dashboard/iao/dashboard.html"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FOBOFoundry%2Fobo-dash.github.io%2Fgh-pages%2Fdashboard%2Fcl%2Fdashboard-score-badge.json" /></a>

# information artifact ontology (IAO)

The Information Artifact Ontology (IAO) is a new ontology of information entities, originally driven by work by the [OBI](http://obi-ontology.org/) digital entity and realizable information entity branch.

The IAO mailing-list is available at http://groups.google.com/group/information-ontology

### Files

|Version|Filename|PURL Link|
|---|---|---|
|Release|iao.owl|http://purl.obolibrary.org/obo/iao.owl| 
|Development|iao-edit.owl|http://purl.obolibrary.org/obo/iao/dev/iao-edit.owl| 

The development version IAO (iao-edit.owl) imports all ontologies/files needed for the full version of the IAO ontology:
 - [Basic Formal Ontology](http://purl.obolibrary.org/obo/bfo.owl): latest release
 - [OBO Metadata Ontology](http://purl.obolibrary.org/obo/omo.owl): latest release
 - [Relation Ontology Core subset](http://purl.obolibrary.org/obo/ro/core.owl): latest release
 - [import-OBO.owl](http://purl.obolibrary.org/obo/iao/dev/import-OBO.owl): reused terms in external ontologies, retrieved using ontoFox tool
 - [externalByHand.owl](http://purl.obolibrary.org/obo/iao/dev/externalByHand.owl): terms or axioms associated with terms in external ontologies, added manually
 - [obsolete.owl](http://purl.obolibrary.org/obo/iao/dev/obsolete.owl): obsolete classes and properties

OBO Metadata Ontology (OMO) was part of the IAO, developed in a separate OWL file. It contains [metadata properties](https://github.com/information-artifact-ontology/IAO/wiki/OntologyMetadata) that have been widely used by many OBO Foundry ontologies. In early 2020, it was registered as an indepentent ontology. Please check the OBO Metadata Ontology (OMO) on the [ontology-metadata repository](https://github.com/information-artifact-ontology/ontology-metadata).

A reasonable place to start browsing the IAO is at the terms [information content entity](http://purl.obolibrary.org/obo/IAO_0000030) or [data item](http://purl.obolibrary.org/obo/IAO_0000027) or the property [is about](http://purl.obolibrary.org/obo/IAO_0000136).

### Conference calls

IAO conference calls take place on an occasional basis, usually via Skype. Information about those is posted on our [mailing-list](http://groups.google.com/group/information-ontology), and agenda and minutes are available [here](https://github.com/information-artifact-ontology/IAO/wiki/Meeting_notes).
Anybody is welcome to join at any time.

### Credits

The IAO is a descendant of the [DENRIE branch](http://ashby.csail.mit.edu/presentations/DenrieReport.pdf) of the [OBI Project](http://obi-ontology.org/), edited by [Chris Stoeckert](http://www.cbil.upenn.edu/~stoeckrt/home.html) and other [IAO team members](https://github.com/information-artifact-ontology/IAO/wiki/AdditionalCredits). 

### Presentations and Meetings

The [first workshop](https://web.archive.org/web/20170712204335/http://neurocommons.org/page/First_IAO_workshop) on the IAO took place in Boston at the MIT Stata Center, June 9, 2008. 

In July 2009, a tutorial [From Basic Formal Ontology to the Information Artifact Ontology](http://www.bioontology.org/wiki/index.php/From_BFO_to_IAO) was presented, colocated at the [ICBO: International Conference on Biomedical Ontology](http://icbo.buffalo.edu/). Slides that include a section on topics in the IAO are [here](http://icbo.buffalo.edu/Presentations/Ruttenberg.pdf). Other [presentations may be of interest](http://icbo.buffalo.edu/Presentations/).

In July 2011, a workshop was held co-located with ICBO, dealing with adverse event representation based on IAO and [OGMS](http://purl.obolibrary.org/obo/ogms). See http://purl.org/net/aeicbo2011. A [working session](https://github.com/information-artifact-ontology/IAO/wiki/WorkingSessionICBO2011) was organized on Friday July 29th 2011.

In May 2012, [a meeting discussing a signature discovery ontology](http://ncorwiki.buffalo.edu/index.php/Basic_Formal_Ontology_and_the_Signature_Discovery_Ontology), much of which was concerned with future development of IAO.

A [working session on IAO](https://github.com/information-artifact-ontology/IAO/wiki/WorkingSessionICBO2012) was held on Saturday July 21st, 2012, 6-8pm during the ICBO 2012 conference.

### Projects known to be using IAO

 - [The Ontology for Biomedical Investigations](http://ob-ontology.org)
 - [The Oral Health and Disease Ontology](http://code.google.com/p/ohd-ontology)
 - [The OWL format for OBO ontologies](http://code.google.com/p/oboformat/)
 - [KIAO](http://bio-ontologies.knowledgeblog.org/149)
 - [the Ontology for General Medical Science](https://github.com/OGMS/ogms)

and as listed on IAO's [BioPortal](http://bioportal.bioontology.org/ontologies/1393) page:
 - [An Ontology for Drug Discovery Investigations (DDI)](http://purl.org/ddi/home)
 - [Adverse Event Reporting Ontology (AERO)  ](http://purl.obolibrary.org/obo/aero)
 - [ISA software suite ](http://isa-tools.org/)
 - [NCBO Resource Index ](http://www.bioontology.org/resources-index)
 - [Ontology of Data Mining (OntoDM) ](http://kt.ijs.si/panovp/OntoDM/)
 - [Neural ElectroMagnetic Ontologies (NEMO) ](http://nemo.nic.uoregon.edu/)
 - [Influenza Research Database (IRD) ](http://bioportal.bioontology.org/ontologies/www.fludb.org)
 - [OntoCAT ](http://www.ontocat.org/)
 - [eagle-i ](https://www.eagle-i.org/home/)
