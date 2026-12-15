# HL7 Switzerland IG template for IG Publisher 

This is a basic FHIR implementation guide template based on the
[fhir.base.template](https://github.com/HL7/ig-template-base) for the [IG Publisher](https://confluence.hl7.org/display/FHIR/IG+Publisher+Documentation).

## Features
* Custom logos (see [note](#note-on-hl7fhir-logos) below)
* Propose a change link with is routed through Google Forms to GitHub

## Using the IG template

Refer to the IG template in your implementation guide (ig.ini) with:
```
template = ch.fhir.ig.template#current
```

* Provide [packages-list.json](https://wiki.hl7.org/index.php?title=FHIR_IG_PackageList_doco) in www directory

## Examples
* [Swiss FHIR Implementation Guide Github Template](https://github.com/ahdis/ch-ig)
* [Swiss CH Core Implementation Guide](http://build.fhir.org/ig/hl7ch/ch-core/index.html)

## Note on HL7/FHIR Logos
This template does not use the HL7/FHIR logo, however you can include them by providing logo.html and fhirlogo.html in input/includes directory and logos in input/images, check rules on [zulip](https://chat.fhir.org/#narrow/stream/179294-committers.2Fannounce/topic/HL7.20Trademark.20Issues).

## Add a feedback form for your IG

In your IG add (or create) to input/data/features.yml the following properties

```yaml
---
feedback:
    active: true
```

1. The feedback URL is the same for all IGs: https://fhir.ch/feedback/
2. The feedback relies on proper configuration in https://github.com/hl7ch/hl7ch.github.io/blob/main/js/load-data.js. 
   To allow feedback in an IG, that IG shall be defined in load-data.js, and its GitHub repository shall be filled; 
   otherwise, the feedback form will report an error.
3. That's it.
4. If your configuration still includes `feedback.formUrl`, you can remove it (it was for the previous feedback system).

## Google analytics

```yaml
---
analytics:
    active: true
    tagId: G-ED8VLFMEVY
```

`tagId` must be a Google Analytics id (`G-` followed by upper case letters and digits). Any other id, such as a Google Tag
Manager container (`GTM-...`), is ignored and no analytics are added.

## CSS adjustments

```yaml
css:
    navbar: "ffffff"
    hover: "ffffff"
    title: "ffffff"
```

you can change the navigation bar color. The values are hex colours without the `#` (3, 4, 6 or 8 hex digits): put them
in quotes, so that a value like `000000` isn't read as a number. A value that isn't a hex colour is ignored.