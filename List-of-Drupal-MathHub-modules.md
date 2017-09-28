This page contains a list of currently relevant Drupal Modules used in MathHub. 

**Legend:**

* `Name` Name of the module
* `Version` Version of the module
* `State` Is the module currently enabled on production?
* `Direct?` Is the module activated directly or as a dependency of another module?
* `Rethink?` Should we rethink to include this module?
* `Notes` Comments on the module

## Drupal Core (Version 7.56)
| Name              | Direct? | Rethink? |
|-------------------|---------|----------|
| Block             | no      |          |
| Comment           | yes     | yes      |
| Contextual Links  | yes     | yes      |
| Dashboard         | yes     |          |
| Database Logging  | no      |          |
| Field             | no      |          |
| Field SQL Storage | no      |          |
| Field UI          | yes     |          |
| File              | no      |          |
| Filter            | no      |          |
| Help              | yes     |          |
| Image             | no      |          |
| List              | yes     | yes      |
| Menu              | yes     |          |
| Node              | no      |          |
| Number            | yes     | yes      |
| Options           | no      |          |
| Path              | yes     |          |
| RDF               | yes     | yes      |
| Search            | yes     | yes      |
| Shortcut          | yes     | yes      |
| System            | no      |          |
| Taxonomy          | no      |          |
| Text              | no      |          |
| Toolbar           | yes     |          |
| Update Manager    | yes     |          |
| User              | no      |          |

## External Modules

| Name                  | Version       | Direct? |
|-----------------------|---------------|---------|
| OpenID Connect GitHub | 7.x-1.0-beta4 | yes     |
| Views UI              | 7.x-3.18      | yes     |

### Libraries
| Name           | Version       | Direct? |
|----------------|---------------|---------|
| Chaos Tools    | 7.x-1.12      | no      |
| Entity API     | 7.x-1.8       | no      |
| Libraries      | 7.x-2.3       | no      |
| OpenID Connect | 7.x-1.0-beta8 | no      |
| Captcha        | 7.x-1.5       | no      |
| Views          | 7.x-3.18      | no      |


### Utilities
| Name              | Version       | Direct? | Rethink? |
|-------------------|---------------|---------|----------|
| Devel             | 7.x-1.5       | yes     | on prod? |
| xhprof            | 7.x-1.0-beta3 | yes     | yes      |

## KWARC Modules

### MathHub
| Name                          | State | Direct? | Rethink? | Notes         |
|-------------------------------|-------|---------|----------|---------------|
| Logo Footer                   | on    | yes     |          | update needed |
| Mathhub Admin Menu            | on    | no      |          |               |
| MathHub CAPTCHA               | on    | yes     | yes      |               |
| Mathhub Public Escrow License | off   | yes     |          | update needed |
| Mathhub User                  | on    | yes     | yes      |               |

### MathHubWorkers
| Name                          | State | Direct? | Rethink? | Notes   |
|-------------------------------|-------|---------|----------|---------|
| MathHub Worker Configurations | off   | yes     |          | status? |

### OAFF
| Name                      | State | Direct? | Rethink? | Notes |
|---------------------------|-------|---------|----------|-------|
| JOBAD                     | on    | no      |          |       |
| LateXML Integration       | on    | no      |          |       |
| MathHub Mailer            | on    | yes     |          |       |
| Localized Discussions     | off   | yes     |          |       |
| MathHub Mailer            | on    | yes     |          | hacky |
| MathWebSearch Integration | off   | yes     |          |       |
| MMT Integration           | on    | no      |          |       |
| OAFF Base                 | on    | no      |          |       |

### Planetary
A clear distinction between Planetary and MathHub should be made and the modules should either be integrated or removed. 

| Name                 | Version     | Direct? | Rethink? | Notes         |
|----------------------|-------------|---------|----------|---------------|
| Planetary Libs       | 7.x-1.x-dev | no      |          |               |
| Planetary Repository |             | no      |          | needs version |