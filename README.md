# APIs.json

**The human-readable TXT file is the source of truth for the specification.**

## What is APIs.json? 
It is a machine readable JSON specification, that anyone can use to define their API operations. APIs.json does not describe your APIs like [OpenAPI Spec](https://github.com/OAI/OpenAPI-Specification) do, but it describes your surrounding API operations, with entries that can reference your OpenAPI, or any other format that you desire.

**APIs.json Is An Index For API Operations**  
APIs.json provides a machine readable approach that API providers can put work in describing their API operations, similar to how web site providers describe their websites using [sitemap.xml](https://www.xml-sitemaps.com/). 

**APIs.json Indexes Can Be Created By 3rd Parties**  
One important thing to add, is that these APIs.json files can also be crafted, and published by external parties. We regularly are creating APIs.json and then coordinate with providers to get published under their own domain, making it an authoritative APIs.json file.

**APIs.json Can Be Used To Describe API Collections**  
Beyond describing a single API, within a single domain, APIs.json can also be used to describe entire collections of APIs, providing a machine readable way to organize, and share valuable collections of API resources. Here are a few examples of projects that are producing APIs.json driven collections.

**APIs.json Can Be Used To Describe Collections of Collections**  
Then taking things up another rung up the chain, APIs.json can also provide a collection of collections, something I do with my own APIs. Each Github organization on my network has a master APIs.json, providing include links to all other APIs.json within the organization. 

**The First Open Source Tooling For APIs.json**  
Up until now, this post is all about APIs.json, where in reality the format is useless without their being any tooling built on top of the specification, bringing value to the table. This is why the 3Scale team got to work building an open source APIs.json driven search engine:

*   [APIs.io](http://apis.io/) as an open source API search engine using APis.json.

**APIs.json Driving Other Open Tooling**  
APIs.io is just the beginning. It won't be enough to convince all API providers that they should be producing APIs.json index of their site operations, just for the API discovery boost. We are going to need APIs.json driven tooling that will service every other stop along the life cycle, including:

*  *   *HTTP Client / Hub / Workbenches**
*  *   *Documentation**
*  *   *Testing**
*  *   *Monitoring**
*  *   *Virtualization**
*  *   *Visualization**

**APIs.json Integrated Into Existing Platforms**  
What areas would you like to see served? Personally, I would like to have the ability to load / unload my APIs.json collections into any service that I use. Allowing me to organize my internal, public, and 3rd party APIs I depend within any platform out there that is servicing the API space.

**APIs.json Linking To The Human Aspects Of API Operations**  
APIs.json is just the scaffolding to hang links to essential aspects of your operations, it doesn't care what you link to. You can start by referencing essential links for your API operations like:

*  *   *Signup** - How to signup for a service.
*  *   *Support** - Where to get support. 
*  *   *Terms of Service** - Where are the terms of service.
*  *   *Pricing** - Where to find the pricing for a service.

**APIs.json Linking to Machine Readable Aspects of API Operations**  
These do not have to be machine readable links, they can reference important things the humans will need first. However, ultimately the goal is to make as much of the APIs.json index as machine readable as possible, using a variety of existing API definition formats, available for a variety of purposes.

*   [OpenAPI Spec](https://github.com/OAI/OpenAPI-Specification), for API description.
*   [API Common](http://apicommons.org/), for API licensing.
*   [AsyncAPI](https://asyncapi.com), for event-driven APIs.
*   [JSON SChema](https://json-schema.org), for defining schema.
*   [Postman](https://www.getpostman.com/docs/collections), for run-time.

**Defining New, Machine Readable Property Elements For APIs.json**  
While the APIs.json spec will evolve, something I talk about below, its real strength lies in its ability to incentivize the development of entirely new, machine readable API definitions, bringing even more value to the API discovery process. Here are a few of the additional specs being crafted independent of, but inspired by APIs.json:

*   [API Plans](http://apievangelist.com/2016/02/13/my-tooling-and-api-for-gathering-and-organizing-the-details-of-the-plans-and-pricing-for-apis/), for pricing, plans & rate limits.
*   API Monitoring, for monitoring & testing.
*   API Changelog, for operational monitoring.
*   API SDK, for SDK reference.
*   API Conversations - for the stream around API operations

I doubt we will see many new additions like commons and country. In the future most of the structural changes to APis.json will be derived from first class property elements (ie. adding documentation or Github), making this the proving ground for defining what are truly the most important aspects of API operations, and what should be machine readable vs human readable.

**The Hard Work That Lies Ahead for APIs.json**  

*   Getting more API providers to <span style="text-decoration: underline;">describe their API operations</span> using APIs.json, and publish in the root of the domain for their API ecosystem.
*   Encourage more API evangelists, brokers & analysts using to <span style="text-decoration: underline;">describe their collections</span>, using APIs.json, building more meaningful indexes and directories of high value APIs.
*   Encourage platforms to <span style="text-decoration: underline;">build APIs.json into their operations</span>, as a storage and organization schema, but also as import / export format.
*   Incentivize the development of more <span style="text-decoration: underline;">meaningful tooling that employs APIs.json</span>, and uses it to better serve the API life cycle.
*   Continue to <span style="text-decoration: underline;">add new API property elements</span>, making sure as many of them as possible evolve to be machine readable, as well as first class citizens in the APIs.json specification.

## Current release: 0.27

The specification text and JSON Schema for each version are in [`spec/`](spec/). The current version is **0.27**: [specification](spec/apisjson_0.27.txt) · [schema](spec/schema_0.27.yml) · [what's new](https://apisjson.org/2026/12/30/whats-new-in-apis-json-027/).

| Version | Highlights | Release post | Diff |
|---|---|---|---|
| 0.27 | publisherType; kind narrowed to scope; Plans for machine-readable pricing; humanURL/baseURL text fixed; Governance, Methodology, MCPDocumentation | [post](https://apisjson.org/2026/12/30/whats-new-in-apis-json-027/) | [0.26 → 0.27](https://github.com/apis-json/diff/compare/v0.26...v0.27) |
| 0.26 | APIsJSON, data, terms and AI-preference types; accessModel and deliveryModel; gRPC and OpenRPC | [post](https://apisjson.org/2026/12/18/whats-new-in-apis-json-026/) | [0.25 → 0.26](https://github.com/apis-json/diff/compare/v0.25...v0.26) |
| 0.25 | Text, examples and schema agree; extensions written; privacy, regulation and agent types | [post](https://apisjson.org/2026/11/07/whats-new-in-apis-json-025/) | [0.24 → 0.25](https://github.com/apis-json/diff/compare/v0.24...v0.25) |
| 0.24 | `/.well-known/apis.json` under RFC 8615 | [post](https://apisjson.org/2026/10/13/whats-new-in-apis-json-024/) | [0.23 → 0.24](https://github.com/apis-json/diff/compare/v0.23...v0.24) |
| 0.23 | Precision vocabulary release | [post](https://apisjson.org/2026/08/19/whats-new-in-apis-json-023/) | [0.22 → 0.23](https://github.com/apis-json/diff/compare/v0.22...v0.23) |
| 0.22 | Coverage release: real-world types promoted | [post](https://apisjson.org/2026/08/11/whats-new-in-apis-json-022/) | [0.21 → 0.22](https://github.com/apis-json/diff/compare/v0.21...v0.22) |
| 0.21 | prompts, rules and workflows collections; kind | [post](https://apisjson.org/2026/06/26/whats-new-in-apis-json-021/) | [0.20 → 0.21](https://github.com/apis-json/diff/compare/v0.20...v0.21) |

Every version is tagged in this repository and published as a [release](https://github.com/apis-json/api-json/releases).

## Validating changes

`scripts/validate_spec.py` runs on every pull request that touches `spec/`. It fails if a schema is not valid JSON Schema, if the newest version's examples do not validate against its schema, or if the reserved-words listing names a type the schema rejects. With `--report` it also reports how the live indexes on the [apisjson.org showcase](https://apisjson.org/) fare.

## Links

* [APIs.json website](https://apisjson.org/) and [about the specification](https://apisjson.org/about/)
* [Reserved words](https://apisjson.org/format/reservedwords)
* [Version diffs](https://github.com/apis-json/diff)
* [APIs.io](https://apis.io/), the search engine built on APIs.json
* [Open an issue](https://github.com/apis-json/api-json/issues/new)
