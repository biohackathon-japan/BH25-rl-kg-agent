---
title: 'DBCLS BioHackathon 2025 report: AI question answering over Unified Life Science KGs'
title_short: 'BioHackJP25: AI QA over Unified Life Science KGs'
tags:
  - Knowledge graphs
  - AI
  - Question answering
authors:
  - name: Vincent Emonet
    affiliation: 2
  - name: Evan Bolton
    affiliation: 1
  - name: Jose Emilio Labra Gayo
    affiliation: 6
  - name: Mark Streer
    affiliation: 4
  - name: David Steinberg
    affiliation: 3
  - name: Andra Waagmeester
    affiliation: 5
affiliations:
  - name: NCBI National Center for Biotechnology Information
    index: 1
  - name: SIB Swiss Institute of Bioinformatics
    index: 2
  - name: CamberCloud
    index: 3
  - name: Elsevier
    index: 4
  - name: Maastricht University
    index: 5
  - name: WESO
    index: 6
date: 19 September 2025
cito-bibliography: paper.bib
event: BH25JP
biohackathon_name: "DBCLS BioHackathon 2025"
biohackathon_url:   "https://2025.biohackathon.org/"
biohackathon_location: "Mie, Japan, 2025"
group: rl-kg-agent
# URL to project git repo --- should contain the actual paper.md:
git_url: https://github.com/biohackathon-japan/bh25-bhxiv-template
# This is the short authors description that is used at the
# bottom of the generated paper (typically the first two authors):
# authors_short: First Author \emph{et al.}
---

# Introduction

The project explored approaches to improve question answering over diverse life science knowledge graphs, through SPARQL query generation from natural language.

The initial project plan was broad, overlapping with other BioHackathon efforts. The main ideas were:

- Improving **access to endpoints metadata**: schemas and examples (DBCLS, PubChem, SIB), ideally reusing existing available information.
- Exploring the use of **Reinforcement Learning** (RL) for tool calling agents, which are popular for SPARQL query generation and navigation over unified knowledge graphs. Especially regarding the rapid adoption of the Model Context Protocol (MCP) tools for complex task resolution.

# Results

Although the scope was broad, we achieved progress along several directions, and collaborated with other groups at the BioHackathon:

- Discussion on **Reinforcement Learning** (RL) for query agents: explored how RL could be used for tool-calling agents that generate SPARQL queries. Experiments toward this goal have been initiated during the hackathon:
  - [rl-kg-agent](https://github.com/david4096/rl-kg-agent), a reinforcement learning model that learns when it needs to retrieve more context, answer the question, ask clarifying questions.
  - [mcp-rl-agent](https://github.com/david4096/mcp-rl-agent) an agent that will discover the MCP tool at runtime and learn which one to use through an action loop and a reward 

- **PubChem RDF** metadata improvements: collaborated with PubChem to improve their endpoint description, improving the endpoint schema quality, and curated SPARQL query examples. A GitHub repository for publishing SPARQL examples in a structured manner has been created: [pubchem-sparql-examples](https://github.com/need47/pubchem-sparql-examples)
- Worked with the **SPARQL examples group** to streamline contributions via GitHub issues, making it easier for community members to submit new query examples.  An automated validation process was also put in place, reducing the effort for maintainers and ensuring consistent quality of contributions.
- Interfacing with **RDF shapes project**: Iterated with the MCP server for RDF shapes group, aligning on how DBCLS rdf-config could be converted into a common schema within the [Rudof](https://github.com/rudof-project/rudof) library.


# Discussion

This BioHackathon project was intentionally exploratory and intersected with several related efforts. The key takeaways are:

- **LLM + RL for SPARQL agents** is a promising direction but requires substantial design around action spaces, reward signals, and training data. BioHackathon discussions clarified possible pathways for prototyping. Such approach could be a good solution to reduce cost of tool calling, and reduce hallucinations.
- **Publishing structured SPARQL examples and VoID descriptions** significantly improves the usability of endpoints, both for humans and machines. This shared convention (SIB, DBCLS, PubChem) provides a foundation for training LLMs and benchmarking query generation systems.
- **Community workflows** (e.g., GitHub issue templates for query examples) lower barriers for contributions and ensure high quality metadata across endpoints.
- **Interoperability tools** such as Rudof help bridge endpoint-specific configurations (DBCLS rdf-config) with standardized schemas (VoID), enabling unified access and query translation.

Overall, the project strengthened collaborations across groups and clarified next steps toward building an interoperable AI-driven question answering system over federated biomedical knowledge graphs.  

In particular, this work initiated a concrete collaboration with the **PubChem RDF team**, laying the groundwork for breaking down barriers in normalizing knowledge graphs and making RDF querying more accessible to researchers through LLMs, reinforcement learning, and related approaches.  

The project also fostered a **multi-way collaboration between DBCLS, NCBI, WESO, and SIB**, aligning efforts on schema harmonization and contributing to making data more FAIR by leveraging AI agents. This cross-institute synergy is a key outcome of the BioHackathon and provides a strong foundation for future joint developments.
