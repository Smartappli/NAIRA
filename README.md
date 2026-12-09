# NAIRA

NAIRA is a Django project for organizing knowledge bases, documents and embeddings. A knowledge base groups documents, each document can be split into chunks, and embedding records keep track of the models used to represent text.

## Follow a document through the code

1. Start with the [knowledge-base models](apps/knowledge_bases/models.py) for ownership, tags, access records and versions.
2. Follow the [document and chunk models](apps/documents/models.py) to see how text and processing tasks are represented.
3. Inspect the [embedding models](apps/embeddings/models.py) for document and query vectors and their processing jobs.

The [diagrams](Diagrams/) provide a visual reference. The [Compose configuration](docker-compose.yml) and [Python requirements](requirements.txt) describe the development environment.

## License

The original project code is licensed under [AGPL-3.0-only](LICENSE). Third-party software, imported documents, datasets and model weights keep their original terms.
