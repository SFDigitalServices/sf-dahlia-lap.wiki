### 

ATTENTION: As of 8/24/2018, we are now using release tags to document our releases. Please go to [https://github.com/Exygy/sf-dahlia-lap/releases](https://github.com/Exygy/sf-dahlia-lap/releases)

## Release History
* [(7-11-18) LAP V1.1 Release](https://github.com/Exygy/sf-dahlia-lap/wiki/Release-Notes#7-11-18-lap-v11-release)
* [(8-6-18/8-7-18) Lease Up Release](https://github.com/Exygy/sf-dahlia-lap/wiki/Release-Notes#tbd-lease-up-release)


***


## 8-6-18/8-7-18 Lease Up Release
Release Testing URL: https://dahlia-lap-preprod.herokuapp.com/

This release includes features including the lease up application's table and some of the supplemental application sections. (Chris to update with more details of the release in layman's terms.)

### Features:
- Adding Certificate Number as field in paper application
  - Features/add cert number field to application #154777600
- Implementing basic lease up applications table
  - Features/single-lease-up-applications-table-#154064968
- Implement Page Header
  - Features/page header integration #154064861
- Update page layout of LAP
  - Features/page layout #157673726 
- Applications Table Status Change
  - Features/apps table status change #154064901
- Implement Supplemental Applications tab
  - Features/supplemental applications #155206093 
- Lease up status history on Supp apps
  - Features/single lease up status history #154072850
- Supplemental Applications: Confirmed Demographics section
  - Features/confirmed demographics #155196549
- Sign user out of salesforce when signing out of LAP
  - Features/Signs user out of Salesforce and LAP application #157983608
- Decrease loading time for application index page in LAP
  - Features/decrease loading time application #157663604
- Updating Applications Table filter
  - Features/application table filter #158477512
- Display a row per preference for all applications on lease up applications table
  - Features/application table content update #159507940

### Chores:
- Component Prep for Lease Up 
  - Features/component prep for lease ip #154062910
- Setup basic testing framework for the stack
  - Chores/setup basic testing framework for the stack #156934719 
- Update the short form API endpoint
  - Chores/Leasing Agent shortForm endpoint #155602623
- Create additional components for the pattern library
  - Chores/additional components #157021054
  - Chores/table columns #156586034
- Refactoring controllers
  - Chores/refactor controller #157578818 
- Adding overcommit gem to the repo
  - Chores/add overcommit #157123836
- Implement ability to hide and show the lease up nav item
  - Chores/lease up nav toggle #157661530
- Refactor navigation code
  - Chores/refactor navigation #155053050 
- Create centralized place to map salesforce values
  - Chores/centralized mapping #154747783

### Patterns: (These don't need release testing as they are used in Features)
- Features/page-header-component-#154784173
- Features/dropdown button component #154784997
- Features/react-model-component-#154785312 
- Features/tab navigation #154785586 

### Bugs: 
- Lease up release testing bugs
 - Bugs/lease up release bugs #159153309 

---------------------

## 7-11-18 LAP V1.1 Release
Release Testing URL: https://dahlia-lapv1-full.herokuapp.com/
### Features
   - Implement alice griffith preference on short form application
      - Features/add alice griffith preference #15782057

### Chores
   - [#158495929] - Update sprockets gem
