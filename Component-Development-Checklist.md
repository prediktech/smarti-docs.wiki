Developing new features and components within the smart! platform requires a number of items to be considered and designed for.
Using this checklist will ensure key elements are not forgotten, choose the sections that apply to your development requirments.
# Design
- [ ] create a design document that includes ER diagram and wireframes (TODO: add link to design template)
- [ ] RESTful sequence diagram (of most interest is if there are lots of records or big objects how are you going to make sure they perform well)
  - summary endpoint where a reduced number of fields are passed via the `getByOptions(opts: moduleNameFindOptions)`
  - detailed endpoints with paging enabled 
- [ ] Do you need socket communication? Add socket communication sequence diagram for how the front end will use sockets
  - are the user specific responses (generally on specific components) or system wide events (generally in the store)
  - define all the events and how they will be used
  - are the events available to webhooks? what data will be exposed
- [ ] Authorisation design what system and company roles are required to manage this module
  - does the module need workflows?
  - [ ] provide a flow diagram of the workflow with each status
  - [ ] for each status provide a permissions matrix for the user roles (Accountable, Informed, Responsible, Consulted, Assessor)
  - [ ] are there socket events that need to be captured on change of status or will the EVENTS.updateModuleName be enough 
# Back End
## New entity
- [ ] Create a DTO in the packages/smarti-shared/src/moduleName/newEntityName.ts
    * define the DTO interface, the search options and search fields enum
- [ ] Define the statuses and permissions
- [ ] Define the new workflow
- [ ] Update the AppSettings to make sure the new module can be enabled
- [ ] Create a new folder under server/src/core(v2)/moduleName/
- [ ] Copy the sample backend files from `server/sample/base` or `server/sample/workflow`, this contains
  There are two samples one is a basic module without workflow and the other has workflow enabled, the key difference is that the workflow needs to know 
  who is asking for information so that the result permissions can be generated.
    * x.schema.ts - to define the JOI schema, Entity and Schema
    * x.service.ts - service extending the BaseService that handles most crud operations and paged requests
    * x.gateway.ts - socket communication (EVENTS need to be defined)
    * x.controller.ts - RESTful endpoints
- [ ] if you have workflows make sure you add the `ResultPermissions` to returned records so the frontend can apply permissions correctly
- [ ] register you new files in the core.module.ts or corev2.module.ts
- [ ] Update the export and import scripts
- [ ] if this is affecting existing data write an upgrade script, the upgrade script will also seed the required statuses and workflows
 
# Front End
- [ ] add the API endpoints
- [ ] copy required files from the `app/sample` folder (TODO)
- [ ] create a new store based on the sample
- [ ] setup store sockets
- [ ] if there is data that needs to be setup during login add it to `async function companyChanged() {...}` on the companyStore
- [ ] copy the sample view and CRUD components files to use as a starting point
- [ ] register the new RouteNames and Routes
- [ ] register the new Menu Items
- [ ] create the UI components needed to manage and use the new module
  - before creating a component make sure there isn't already a similar component that can be used. (check the `shared` folder)
- [ ] create e2e tests for the new module