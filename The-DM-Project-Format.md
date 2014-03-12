### The Basics
In order to group resources into distinct groups and allow for users to share their work, DM defines a Project resource. The basic structure of a project looks like this.

```n3
<project uri> a dm:Project,
        dctypes:Collection,
        ore:Aggregation,
        foaf:Project ;
    rdfs:label "Project Name" ;
    dcterms:description "Project Description" ;
    ore:aggregates
        <top level resource 1>,
        <top level resource 2>,
        <top level resource 3> .
```

All resources which are to appear in the Project Viewer interface of DM must be aggregated by the project. Ordering is permitted, but not required, by also making the project an rdf:List instance, and using the appropriate RDF list structure.

In order to specify that a user has a permission over the project, RDF data like this is also included:
```n3
<user uri> a foaf:Agent ;
    rdfs:label "username" ;
    perm:hasPermissionOver <project uri> ;
    perm:mayAdminister <project uri> ;
    perm:mayRead <project uri> ;
    perm:mayUpdate <project uri> ;
    foaf:mbox <mailto:person@example.com> .
```

In order to smoothly import RDF data into a project from the command line or via an HTTP PUT to the project import url, this data about the project and user which owns it should be included. If you can't input the user information at the time of importing, you can grant ownership of a project to a user using the shell with the `grant_full_project_permissions` management command.

### More Details
The following is excerpted from a draft of Tim Andres's undergraduate thesis on DM.

> In order for users to organize their work into logically separable collections, DM defines the concept of a project which contains canvases, manuscripts, texts, and annotations. I chose to implement a data model for DM’s projects based on the ore:Aggregation specification, while making use of the Oxford University permission ontology for describing the levels of access users are granted to the project. Within this self defined data model, projects are defined to have both the types dm:Project and foaf:Project, which define that the resource is specifically a project created with DM but which also conforms to the more general RDF community idea of a project, and ore:Aggregation, which indicates that it aggregates resources into a distinct collection. Because projects also contain a large mass of data which may be specific to that project, they are also treated as named RDF graphs within this data model, meaning that the RDF data within the project will not unintentionally pollute other projects.

> All of the “top level” resources which a user sees when they open the project viewing tool of the DM interface are required to be aggregated by the project, i.e., triples must exist stating that the project ore:aggregates that resource. Because the ore:aggregates relationship is inherently unordered, projects may also be instances of rdf:Lists to define an order in which the resources should be displayed. In order for a project to contain resources which are not seen in the “top level” view by the users, such as annotative texts, the RDF triples which describe these resources must be members of the project’s named RDF graph, whose identifier is derived from the URI of the project. This model allows users to have multiple projects which share references to unique resources, such as canvases from archival libraries, while still generating annotation data that can be separated between projects.

> Project sharing is enabled through the use of the Oxford University RDF Permissions Ontology, which defines fine grained levels of access to a resource. DM uses only a subset of these permission levels: perm:mayRead, perm:mayUpdate, and perm:mayAdminister. The read permission level is self explanatory, and the update permission level allows a user to create and modify resources and annotations within the project. The administration level permission allows users to perform tasks like changing the title of a project or deleting it entirely. These permission levels are hierarchical, i.e., a user with administrator privileges must also have update and read permissions, and a user with update permissions must also have read permissions. Following the Permissions Ontology specification, these RDF permission properties are defined upon RDF user resources, which have the type foaf:Agent. These permissions need not be declared specifically within the context of the project’s named graph, as they are considered to be universally true.