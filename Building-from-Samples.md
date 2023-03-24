# Overview
Sample module to be used to build new modules. 
We have added a sample module to the smart! platform there are 2 variations of the sample
* simple CRUD
* simple CRUD with workflow

the sample is spread across the 3 different areas of the application
* packages/smarti-shared/src/_sample
* server/src/_sample
* app/src/_sample

## Use
After you have done your design for the new module or extension to an existing module see [[Component Development Checklist]], you can copy the sections of the sample at are applicable. By using the samples it will greatly reduce the time required to add a new module, you will also be following best practice.

The sample files are excluded during a build and contain replacement strings to make the process easier.

### Example: Risk Control Entity
In this example we are adding a new entity to the risk module called RiskControl
We will add the following
- smarti-shared DTO objects
- backend files
- frontend CRUD files and store
- menu items

Replacement Strings
@(entityName) = RiskControl

After copying the sample files do a search and replace for @(entityName) and replace it with "RiskControl"
Once done you will have 
* smarti-shared | RiskControlDto
* server | RiskControlFindOptions
* server | RiskControlJoiSchema
* server | RiskControlEntity
* server | RiskControlSchema
* server | RiskControlService
* server | RiskControlGateway
* server | RiskControlController
* app | RiskControlStore
* app | RiskControlView
* app | RiskControlList 
* app | RiskControlAddEditForm
* app | RiskControl.feature and spec file
Follow the directions for backend module configuration and menu configuration.