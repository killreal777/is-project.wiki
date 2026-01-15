# Database Schema

[RU version](https://github.com/killreal777/is-project/wiki/Database-Schema-RU)

## PostgreSQL Datalogical Model

![Datalogical Model](https://killreal777.github.io/is-project/database/datalogical-model-dark.png)

## Database Entities

**Production:**
- `production_module` — production modules with states (Off, Ready, Manufacturing)
- `production_module_blueprint` — production module blueprints
- `production` — production cycles
- `consumption` — resource consumption and production in cycles

**Storage:**
- `storage_module` — storage modules with capacity management
- `storage_module_blueprint` — storage module blueprints
- `stored_resource` — stored resources in storage modules with quantities

**Docking:**
- `dock_module` — dock modules with landing spots
- `dock_module_blueprint` — dock module blueprints
- `docking_spot` — landing spots in dock modules with spaceship assignments

**Trade:**
- `trade_policy` — trade policies for each resource with prices and limits
- `trade` — completed trade operations history
- `trade_item` — trade operation items (resources and quantities)

**Users:**
- `users` — system users with roles (Owner, Manager, Engineer, Pilot)
- `account` — financial accounts for owner and pilots
- `spaceship` — pilot spaceships with sizes (S, M, L)

**Resources:**
- `resource` — station resource types

**Modules:**
- `build_cost` — module construction costs
- `build_cost_item` — cost items (resources and quantities)

