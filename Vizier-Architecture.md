# Vizier Architecture

The Vizier system consists of the components shown in the architecture diagram shown below.

- *Web-UI*: The [Web-UI](https://github.com/VizierDB/web-ui) is a React application. It communicates with the workflow layer through a REST API.
- *Workflow Layer*: The [Workflow layer](https://github.com/VizierDB/vizier-scala) handles versioning and execution of workflows. Vizier notebooks are workflows that are versioned at every edit of a user. The workflow layer deligates execution of operations on data to the Mimir system. Non-declarative cell code (e.g., Python cells) is executed in sandboxed environments. This is done by the workflow layer directly. Programming language cells (e.g., Python and Scala) access Vizier datasets through a language-specific library (which goes through the Mimir layer).
- *Mimir*: Mimir is a system for tracking caveats and provenance of SQL queries. Any request for declarative access to a dataaset from the workflow layer goes through Mimir which uses Spark for storage and execution of data flows. Mimir also implements lenses, the data curation operations build into Vizier.
- *Spark*: Vizier uses Spark as a backend for query execution and dataset storage.
