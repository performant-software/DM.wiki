@prefix dm: http://dm.drew.edu/ns/ .

### dm:lastOpenedProject
A user may have one and only one dm:lastOpenedProject triple with the user as the subject, and the uri of a dm:Project as its subject. The project should be the last project opened by that user in the interface.

### dm:Project
This rdf:type describes a DM Project. The project should also have the type foaf:Project.