There are several efforts to use JSON-LD for the enablement of software discovery and reuse. Afron Smith has a nice blog post on "[JSON-LD for software discovery and, reuse and credit](http://www.arfon.org/json-ld-for-software-discovery-reuse-and-credit)". There is a followup discussion in the mozillascience github repo [issues](https://github.com/mozillascience/code-research-object/issues/15). Mozilla science has extended Afron Smith's existing work with "[Code as a research object](https://mozillascience.org/code-as-as-research-object-new-phase)" and has a [github repository](https://github.com/codemeta/codemeta) with the JSON-LD schema. They have attempted to do some code alignment against other [ontologies](https://github.com/codemeta/codemeta/blob/master/codemeta-crosswalk.md).
His minimum form is:

```json
{
  "@context": "http://schema.org",
  "@type": "Code",
  "name": "Fidgit",
  "codeRepository": "https://github.com/arfon/fidgit",
  "citation": "http://dx.doi.org/10.6084/m9.figshare.828487",
  "description": "An ungodly union of GitHub and Figshare http://fidgit.arfon.org",
  "dateCreated": "2013-10-19",
  "license": "http://opensource.org/licenses/MIT",
  "author": {
    "@type": "Person",
    "name": "Arfon Smith",
    "@id": "http://orcid.org/0000-0002-3957-2474",
    "email": "arfon@github.com"
  }
}
```

This is based on schema.org [Code](https://schema.org/Code) vocabulary but there has been a suggestion to use [SoftwareApplication](https://schema.org/SoftwareApplication) instead of Code.

There is a RDF vocabulary for describing software projects called [DOAP](https://github.com/edumbill/doap) that has had some [discussion](https://github.com/edumbill/doap/wiki/JSON-LD-@context-for-package.json) and [github issue](https://github.com/digitalbazaar/jsonld.js/issues/39) about a JSON-LD context for DOAP. It looks somewhat incomplete at this stage of development. The also include language for dependencies.

The npm dcat package [dcat](https://github.com/scienceai/dcat) allows publication of JSON-LD documents using the dcat.io context extending schema.org with terms to preserve data integrity like filePath and Checksum.

The npm package management system has a [discussion](https://github.com/digitalbazaar/jsonld.js/issues/39) on making a JSON-LD context for their package.json.

The "Python Packaging Authority" has created a [issue](https://github.com/pypa/interoperability-peps/issues/31) in their interoperability-peps github repository to define a JSON-LD for the [PEP 0426](https://www.python.org/dev/peps/pep-0426/#metadata-format) python package metadata format.  This issue has an extended discussion about python dependencies and logs captured by pip using a JSON-LD vocabulary. There is a draft python standard [pep-XXX-linked-data-json-ld-rdf-rdfa.rst](https://github.com/westurner/interoperability-peps/blob/linkeddata/unpublished/linkeddata/pep-XXX-linked-data-json-ld-rdf-rdfa.rst).

[Code for America](https://github.com/codeforamerica/cfapi) API has an [issue](https://github.com/codeforamerica/cfapi/issues/118) for extending their civil json schema to JSON-LD and include Hydra Core Vocabulary. 