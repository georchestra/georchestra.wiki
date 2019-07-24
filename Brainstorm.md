# Project brainstorming space

This page is a place for the team to gather ideas for project improvements, whether they are technical debt, new feature ideas, or anything else that's in a too early stage to become an actionable issue.

### Remove geotools 9.2 submodule
I _think_ the only thing precluding us from removing the geotools 9.2 submodule used by extractorapp is that it uses the `MIFDataStore` that's gone in newer versions. Yet having the whole gt codebase as a submodule for such an old version of the library (2013-05-15) resonates as a maintenance nightmare. 