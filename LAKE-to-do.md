# TODO Items

1. Construct a high-graded COVID-19 corpus that is more focal than our original xdd-covid-19 set

2. Begin work on citation linking. Here are some code bases to start with:

Libraries that extract references
* https://github.com/inspirehep/refextract
* https://github.com/inukshuk/anystyle

Database of citation networks. Investigate if we can import this to xDD.
* https://opencitations.net/

3. Update website with all our supported functionality (unify everything as an xDD API)

4. Ingest local report documents into xDD COVID-19 set (mentioned in Mitre starter kit, data section: https://wiki.codev.mitre.org/display/ASKEM/Data)

5. Write extractor for datasets (links to files, GitHub repos, supplemental docs, etc.); identify and tabulate frequency of occurrence in corpus. Reproduce/use https://wiki.codev.mitre.org/display/ASKEM/Data
   - It seems that most of the CDC datasets utilize [Socrata](https://dev.socrata.com/).  If we can ingest one, we can ingest most of the datasets.
   - Reproducing the dataset and reproducing the table are two important but perhaps independent tasks.

6. Simple authorization model for pushing documents into a xDD set.

7. Setup / participate in a working group to define an "ASKEM dataset" so we can ingest datasets from other groups.

8. Swagger schema for xDD.  (Student task!)

9. Read the CHIME model from AZ and generate examples of API calls to xDD for obtaining relevant metadata from the literature.

9a. Ingest GROMet metadata/data from Clay.

10. Iterative fetching of documents, including COSMOS into the pipeline.

11. ASKE-ID - Extend based on needs of other TA1 teams (or other TAs)

12. Automation/generalization improvements:
  12a. Processing of sets
  12b. Ingestion of results
  12c. Spin-up of endpoints

# Ideas / thoughts

- What level of search do we need for a dataset.  Can we ask for a dataset that includes information for Dane County, Wisconsin?

- Small python library that downloads an xDD table as a Pandas dataframe into the local python session.  Copy/paste code snippets from xDD set visualizer.