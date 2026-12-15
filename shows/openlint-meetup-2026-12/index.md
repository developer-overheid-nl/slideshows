---
marp: true
theme: don
paginate: true
---

<!-- _class: title -->
<!-- _paginate: skip -->

![OpenLint](./img/openlint-icon.svg)

# OpenLint

## Een open specificatie voor API-linting

Joost Farla · Implementatie-adviseur developer.overheid.nl

Utrecht · 15 december 2026

---

<!-- _class: columns code-right -->

## Wat is API-linting?

<div>

Een **linter** toetst je API-beschrijving tegen een reeks aan **rules** (afspraken).

Een **ruleset** legt die vast:

- **given**: waar?
- **then**: welke check?
- **severity**: hoe erg?

</div>

<div>

```yaml
# ADR-ruleset (ingekort)
nlgov:servers-use-https:
  severity: warn
  given: $.servers[*]
  then:
    field: url
    function: pattern
    functionOptions:
      match: "^https://.*"
```

```yaml
# gemeenten.yaml
servers:
  - url: http://api.example.org # ✗
```

</div>

---

<!-- _class: columns code-right -->

## Wat voegt linting toe aan JSON Schema?

<div>

- **Waar**: `given` over het hele document, ook achter `$ref`
- **Samenhang**: bv. unieke operationId's
- **Duiding**: severity, melding, exacte plek
- **Compositie**: extends, overrides

</div>

<div>

```yaml
# ADR-ruleset (ingekort)
nlgov:use-problem-schema:
  # waar: elke 4xx/5xx-response, overal
  given: $..[responses][?(@property.match(/(4|5)\d\d/))].content
  then:
    function: schema
    functionOptions:
      schema: # wat: gewoon JSON Schema
        anyOf:
          - required: [application/problem+json]
          - required: [application/problem+xml]
  severity: error
  message: Error responses should use problem+json (RFC 9457).
```

</div>

---

## De DON Checker: de ADR in je browser

![DON Checker in de browser](./img/don-checker.png)

- **API Design Rules** (2.0 t/m 2.2, werkversie) en **publiccode.yml**
- Draait **volledig in de browser**, op OpenLint

[https://developer-overheid-nl.github.io/don-checker/](https://developer-overheid-nl.github.io/don-checker/)

---

## De DON Checker: in je pipeline

```console
$ npx @developer-overheid-nl/don-checker@latest validate --standard adr --input ./gemeenten.yaml

Ruleset: adr@2.2.0

Errors (3)
  1. nlgov:include-major-version-in-uri
  2. nlgov:paths-kebab-case
  3. nlgov:missing-header
Warnings (1)
  4. nlgov:servers-use-https
```

- Werkt in elke pipeline met Node.js, ook via Docker
- Build faalt bij errors; met `--fail-on warn` ook bij warnings

---

<!-- _class: roomy -->

## Het begon met Spectral

- Linter van **Stoplight** (open source), nu **SmartBear**
- Werd hét formaat voor API-regels, ook voor de **ADR**
- Eigenlijk **twee dingen**: een **formaat** en een **tool**

<div class="highlight warning">
Het formaat was nooit los beschreven. Het was wat Spectral deed.
</div>

---

<!-- _class: roomy -->

## Spectral onder vuur

- **14 juli**: supply-chain-aanval **Miasma** raakt dependency `@asyncapi/specs`
- Het issue bleef **twee weken** onbeantwoord
- **241** open issues, VS Code-plugin **een jaar** achter
- Telemetrie bij installatie

<div class="highlight warning">
Het echte probleem: niemand reageerde.
</div>

https://developer.overheid.nl/blog/2026/07/31/spectral-onder-vuur

---

<!-- _class: roomy -->

## OpenLint: open en leveranciersonafhankelijk

- **Community-fork** van Spectral: rulesets werken ongewijzigd
- Geen eigenaar: **Open Source Europe** als fiscal host
- **Wekelijkse office hours**, open voor iedereen
- Officieel gelanceerd op **apidays Paris**, 3 december

---

## Drie losse onderdelen

![OpenLint: specificatie, toolbox en community](./img/drie-onderdelen.svg)

---

<!-- _class: columns roomy -->

## De specificatie

<div>

- **Formaat**, **toepassing** en **resultaten**
- **90+ eisen** en een **JSON Schema**
- **Conformancetests** per eis
- **Versie 1**: wat linters nu doen

[https://spec.openlint.org](https://spec.openlint.org)

</div>

<div>

<div class="req">

`/req/functions/truthy`

`truthy` MUST fail when the value is absent, `false`, `""`, `0`, or `null`, and MUST pass otherwise,
**including for an empty array and an empty object**.

</div>

</div>

---

## Op weg naar v2

|                          | v1 (nu)                                | v2 (in discussie)    |
| ------------------------ | -------------------------------------- | -------------------- |
| **Reguliere expressies** | JavaScript-dialect                     | taalonafhankelijk    |
| **Paden**                | JSONPath-Plus                          | standaard JSONPath   |
| **Versie**               | geen                                   | `openlint: 2.0.0`    |
| **Validatie**            | onbekende waarden geaccepteerd         | strenger             |
| **Documenttypes**        | OpenAPI, AsyncAPI, Arazzo, JSON Schema | ook Markdown, RDF, … |

<div class="emphasis">

### v1: niets breekt · v2: los van JavaScript

</div>

---

## Waar werken we aan?

| Wat                      | Stand        | Waarom                               |
| ------------------------ | ------------ | ------------------------------------ |
| **Specificatie 1.0**     | Draft        | De spec stuurt de toolbox            |
| **Specificatie 2.0**     | In discussie | Los van JavaScript                   |
| **Toolbox**              | Versie 1.3   | Spec-conform, veilige dependencies   |
| **Nieuwe documenttypes** | Gepland      | Ook Markdown, agent skills en MCP    |
| **Industrierulesets**    | In opbouw    | Kant-en-klaar voor OGC, FHIR, CAMARA |
| **Language server**      | Prototype    | Elke editor, ook VS Code             |
| **MCP-server**           | Op npm       | AI-agents linten mee                 |

---

<!-- _class: title -->
<!-- _paginate: skip -->

# Vragen?

https://openlint.org
