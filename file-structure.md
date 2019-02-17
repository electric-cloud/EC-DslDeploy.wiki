Supported File structure

1. Files with .groovy or .dsl  extensions are supported equally.
2. Named sub-directories under an object are evaluated in alphabetical order
3. the order below for the objects applies

- *.groovy: any groovy file at the top will be evaluated
- projects (or Projects)
  - PROJ1 
  - PROJ2
    - project.groovy
    - procedures
      - PROC1
        - procedure.groovy (read commands from steps typically)
    - environments
    - componentTemplates
    - applications
      - APP1
        - application.groovy
    - services
    - pipelines
    - releases
    - catalogs
    - reports
    - dashboards

   
 