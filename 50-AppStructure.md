# Application Structure
In the following you can see the app structure visulized with class diagramms.

The system is realized with PHP and the framework Laravel.  
PHP is a language that optionally looks at typitization.
For this reason the data type Mixed is used in this diagram.
Behind this data type can hide one or more arbitrary data types.

"Packages" which only occupy a dashed frame are not present in the source code due to given structures, e.g. by a framework, and should only represent the affiliation of their contents.

Classes and packages that are gray are external modules that are only available for better understanding.

## Table of Contents
1. [Overview](#overview)
1. [Database](#database)
1. [Http](#http)
    - [Controller](#controller)
    - [Requests](#requests)
    - [Resources](#resources)
1. [Converters](#converters)
    - [OpenAPI](#openapi)
    - [GraphQL](#graphql)
1. [Enumerations](#enumerations)
1. [Exceptions](#exceptions)
1. [Helpers](#helpers)
1. [Jobs](#jobs)
1. [Commands](#commands)
1. [Migrations](#migrations)

## Overview
| ![overview](./images/class-diagrams/overview.png) | 
|:--:| 
| <small>Figure 50-01: *Class Diagram: Overview*</small> |

## Database
| ![http](./images/class-diagrams/database.png) | 
|:--:| 
| <small>Figure 50-02: *Class Diagram: Database*</small> |

## Http
| ![http](./images/class-diagrams/http.png) | 
|:--:| 
| <small>Figure 50-03: *Class Diagram: Http*</small> |

### Controller
| ![http-controllers](./images/class-diagrams/controllers.png) | 
|:--:| 
| <small>Figure 50-04: *Class Diagram: Controller*</small> |

### Requests
| ![http-requests](./images/class-diagrams/requests.png) | 
|:--:| 
| <small>Figure 50-05: *Class Diagram: Requests*</small> |

### Resources
| ![http-resources](./images/class-diagrams/resources.png) | 
|:--:| 
| <small>Figure 50-06: *Class Diagram: Resources*</small> |

## Converters
| ![converter](./images/class-diagrams/database.png) | 
|:--:| 
| <small>Figure 50-07: *Class Diagram: Converters*</small> |

### OpenAPI
| ![converter-openapi](./images/class-diagrams/openapi.png) | 
|:--:| 
| <small>Figure 50-08: *Class Diagram: OpenAPI*</small> |

### GraphQL
| ![converter-graphql](./images/class-diagrams/graphql.png) | 
|:--:| 
| <small>Figure 50-09: *Class Diagram: GraphQL*</small> |

## Enumerations
| ![enumerations](./images/class-diagrams/enumerations.png) | 
|:--:| 
| <small>Figure 50-10: *Class Diagram: Enumerations*</small> |

## Exceptions
| ![exceptions](./images/class-diagrams/exceptions.png) | 
|:--:| 
| <small>Figure 50-11: *Class Diagram: Exceptions*</small> |

## Helpers
| ![helpers](./images/class-diagrams/helpers.png) | 
|:--:| 
| <small>Figure 50-12: *Class Diagram: Helpers*</small> |

### Optimization
| ![helpers](./images/class-diagrams/optimization.png) | 
|:--:| 
| <small>Figure 50-13: *Class Diagram: Optimization*</small> |

## Jobs
| ![jobs](./images/class-diagrams/jobs.png) | 
|:--:| 
| <small>Figure 50-14: *Class Diagram: Jobs*</small> |

## Commands
| ![console-commands](./images/class-diagrams/commands.png) | 
|:--:| 
| <small>Figure 50-15: *Class Diagram: Commands*</small> |

## Migrations
| ![migrations](./images/class-diagrams/migrations.png) | 
|:--:| 
| <small>Figure 50-16: *Class Diagram: Migrations*</small> |
