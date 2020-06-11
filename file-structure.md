Supported File structure

1. Files with .groovy or .dsl  extensions are supported equally.
2. Named sub-directories under an object are evaluated in alphabetical order
3. the order below for the objects applies

- *.groovy: any groovy file at the top will be evaluated
- tags
  - TAG1
    - tag.dsl
- personaPages
  - personaPage1
    - personaPage.dsl
- personaCategories
  - personaCategory1
    - personaCategory.dsl  
- personas
  - persona1
    - persona.dsl  
- users
  - john
    - user.dsl 
- groups
  - developers
    - group.dsl 
- reportObjectTypes
  - reportObjectType1
    - reportObjectType.dsl 
- resources
  - win-build1
    - resource.dsl 
- resourcePools
  - windows-pool
    - resourcePool.dsl 
- projects (or Projects)
  - PROJ1 
  - PROJ2
    - project.dsl
    - procedures
      - PROC1
        - procedure.groovy (read commands from steps typically)
    - resourceTemplates
    - workflowDefinition
    - environmentTemplate 
    - environments
      - ENV1
        - environment.groovy
    - components (componentTemplates)
      - COMP1
        - component.groovy
    - applications
      - APP1
        - application.groovy
    - services
      - SERV1
        - service.groovy
    - pipelines
      - PIPE1
        - pipeline.groovy
    - releases
      - REL1
        - release.groovy
    - pipelines
      - PIPELINE1
        - pipeline.groovy
    - releases
      - release1
        - release.groovy
    - schedules 
      - schedule1
        - schedule.groovy
    - catalogs
      - CAT1
        - catalog.groovy
    - reports
      - REP1
        - report.groovy
    - dashboards
      - DASH1
        - dashboard.groovy

   
 