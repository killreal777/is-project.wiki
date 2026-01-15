# Domain: Space Station

[RU version](https://github.com/killreal777/is-project/wiki/Domain-RU)

The domain represents a space station. The station's purpose is resource production, storage, and trading. Resources are the central concept of the system, and all station activities revolve around them.

---

## Table of Contents

- [Resources](#resources)
- [Station Modules](#station-modules)
  - [Production Modules](#production-modules)
  - [Storage Modules](#storage-modules)
  - [Dock Modules](#dock-modules)
  - [Module Construction](#module-construction)
- [Users and Roles](#users-and-roles)
  - [Owner](#owner)
  - [Manager](#manager)
  - [Engineer](#engineer)
  - [Pilot](#pilot)
  - [User Registration](#user-registration)
- [Financial System](#financial-system)
  - [Financial Accounts](#financial-accounts)
  - [Spaceships](#spaceships)
- [Trading System](#trading-system)
  - [Trade Policies](#trade-policies)
  - [Trade Offers](#trade-offers)
  - [Trade Execution](#trade-execution)

---

## Resources

Resources are materials and goods that the station operates with. Each resource has a unique name and represents a specific type of material (metals, fuel, components, etc.).

Resources:
- Are produced in production modules
- Are stored in storage modules
- Are used for constructing new modules
- Are bought and sold through the trading system

---

## Station Modules

The station consists of three types of modules. Each module is built from a specific blueprint that defines its characteristics and the resources required for construction.

### Production Modules

**Purpose:** Converting some resources into others through a manufacturing cycle.

**Module Characteristics:**
- Blueprint defines which resources are consumed and produced per cycle
- The quantity of consumed and produced resources is fixed by the blueprint
- Module can have an assigned engineer

**Module States:**
- **Off** — module is not working
- **Ready** — module is on, engineer is assigned, ready to start production
- **Manufacturing** — manufacturing cycle is in progress

**Manufacturing Process:**
1. Engineer can start a manufacturing cycle in a module with Ready status
2. When starting the cycle, required resources are automatically unloaded from storage modules
3. Module transitions to Manufacturing state
4. Engineer completes the cycle when manufacturing is finished
5. Produced resources are automatically loaded into storage modules
6. Module returns to Ready state

**Management:**
- Owner and Managers can turn the module on/off (Off ↔ Ready/Manufacturing)
- Owner and Managers can assign and remove Engineer
- Engineer starts and completes manufacturing cycles
- Module can be in Ready or Manufacturing state only when Engineer is assigned

### Storage Modules

**Purpose:** Storing station resources.

**Module Characteristics:**
- Capacity — maximum number of resource units the module can store
- Current contents — list of resources with quantities

**Functionality:**
- Resources are loaded into storage modules after production
- Resources are unloaded from storage to start manufacturing cycles
- Resources are used from storage when constructing new modules
- Resources are bought/sold through storage modules

**Capacity Management:**
- Each resource in storage occupies a certain number of capacity units
- System automatically tracks remaining capacity
- Operations are blocked if there's not enough space

**Management:**
- Owner and Managers can view all stored resources
- Owner and Managers can track resource distribution across storage modules
- Owner and Managers can monitor remaining capacity of each storage

### Dock Modules

**Purpose:** Enabling pilot spaceships to dock with the station.

**Module Characteristics:**
- Number of landing spots for size S (small) ships
- Number of landing spots for size M (medium) ships
- Number of landing spots for size L (large) ships

**Docking Process:**
1. Pilot sends a docking request with their spaceship
2. System checks for available landing spot of appropriate size
3. If spot is available, it's reserved for the pilot
4. Pilot receives confirmation of successful docking
5. Pilot can trade while ship is docked
6. Pilot can undock at any moment, freeing the landing spot

**Restrictions:**
- Pilot can trade only when ship is docked
- Cannot dock if no free spots of appropriate size are available
- Cannot change ship size while docked

**Management:**
- Pilots independently manage docking/undocking
- Owner and Managers can view dock module occupancy

### Module Construction

**Module Blueprints:**
- System provides a fixed set of blueprints for each module type
- Each blueprint defines module characteristics and construction cost in resources

**Construction Process:**
1. Owner or Manager selects a blueprint for construction
2. System checks availability of required resources in storage modules
3. If resources are sufficient, they're deducted from storage
4. New module is created and added to the station
5. Module is immediately ready for use

**Management:**
- Owner and Managers can view available blueprints
- Owner and Managers can initiate module construction
- Owner and Managers can view the state of all station modules

---

## Users and Roles

The system supports four user roles with different access levels and functionality.

### Owner

**The only** station owner with maximum rights:

**Station Management:**
- Full access to all station modules
- Management of production, storage, and dock modules
- Construction of new modules
- Assignment and removal of Engineers on production modules

**User Management:**
- Review and approval/rejection of Manager registration requests
- Review and approval/rejection of Engineer registration requests
- View all system users

**Trade Management:**
- Create and modify trade policies for each resource
- Set buy and sell prices
- Set quantity limits
- View all trade operations

**Finance:**
- Manage station's financial account
- Receive funds from selling resources to pilots
- Spend funds on buying resources from pilots
- Deposit and withdraw funds from account

### Manager

Owner's assistant with broad but limited rights:

**Station Management:**
- Full access to all station modules (except finances)
- Management of production, storage, and dock modules
- Construction of new modules
- Assignment and removal of Engineers on production modules

**User Management:**
- Review and approval/rejection of Engineer registration requests
- View users (except financial information)

**Trade Management:**
- Create and modify trade policies
- Set prices and limits
- View all trade operations

**Restrictions:**
- No access to financial accounts
- Cannot approve Manager registration requests

### Engineer

Production management specialist:

**Production Management:**
- Assigned by Owner or Manager to a specific production module
- Start manufacturing cycle in assigned module
- Complete manufacturing cycle
- Can be assigned to only one module at a time

**Restrictions:**
- Works only with the module they're assigned to
- No access to station module management
- No access to trading
- No access to finances

### Pilot

External station client:

**Spaceship:**
- Registers personal spaceship with specified size (S, M, L)
- Can change spaceship characteristics
- Owns a single spaceship

**Docking:**
- Requests docking to the station
- Receives landing spot of appropriate size
- Can undock at any moment

**Trading:**
- Views current station trade offers
- Buys resources from the station (station sells)
- Sells resources to the station (station buys)
- Trading is available only when ship is docked

**Finance:**
- Manages personal financial account
- Deposits and withdraws funds
- Pays for resource purchases
- Receives funds from selling resources

### User Registration

**Direct Registration:**
- **Owner** — registered once during system initialization
- **Pilot** — can register independently at any time

**Registration via Requests:**
- **Manager** — submits request reviewed by Owner
- **Engineer** — submits request reviewed by Owner or Manager

**Authentication:**
- After successful registration, user receives JWT token for system access
- Token is used for authentication with each API request
- System checks user's role and allows access only to permitted operations

---

## Financial System

### Financial Accounts

A financial account is automatically created when registering Owner or Pilot.

**Owner's Account:**
- Single station account
- Receives funds from selling resources to pilots
- Spends funds on buying resources from pilots
- Owner can deposit and withdraw funds

**Pilot's Account:**
- Personal account for each pilot
- Spends funds on buying resources from station
- Receives funds from selling resources to station
- Pilot can deposit and withdraw funds

**Account Operations:**
- **Deposit** — account owner adds funds
- **Withdraw** — account owner withdraws funds
- **Transfer** — automatic during trade between pilot and station

**Account Viewing:**
- Owner and Managers can view all accounts in the system
- Pilot sees only their own account

### Spaceships

**Spaceship Registration:**
- Each Pilot can register a single spaceship
- Size is specified during registration: S (small), M (medium), L (large)

**Spaceship Management:**
- Pilot can change spaceship size
- Size change is unavailable while ship is docked
- Spaceship is a mandatory requirement for docking and trading

---

## Trading System

The trading system allows pilots to buy and sell resources with the station.

### Trade Policies

Owner and Managers configure trade policy for each resource.

**Policy Parameters:**

**Trading Modes:**
- **Buying** — station buys this resource from pilots
- **Selling** — station sells this resource to pilots
- Both buying and selling can be active simultaneously
- Trading for a resource can be completely deactivated

**Prices:**
- **Buy price** — the price at which station buys the resource
- **Sell price** — the price at which station sells the resource
- Usually sell price is higher than buy price (station's margin)

**Quantity Limits:**
- **Retention limit** — how many resource units the station always keeps in storage
- **Purchase limit** — up to how many units the station is willing to accumulate

### Trade Offers

The system automatically calculates current trade offers based on:
- Trade policies (prices, limits, modes)
- Current resource quantities in storage modules

**Sell Offer (station sells):**
- Created if Selling mode is enabled in policy
- Available quantity = current quantity - retention limit
- Price is taken from sell price in trade policy
- If available quantity ≤ 0, offer is not displayed

**Buy Offer (station buys):**
- Created if Buying mode is enabled in policy
- Available quantity = purchase limit - current quantity
- Price is taken from buy price in trade policy
- If available quantity ≤ 0, offer is not displayed

**Viewing Offers:**
- All users can view current trade offers
- Offers update automatically when resource quantities or policies change

### Trade Execution

**Trading Conditions:**
- Pilot must have registered spaceship
- Pilot's ship must be docked to the station
- Trade offer must exist and have available quantity
- Pilot/station must have sufficient funds for purchase

**Trade Process (pilot buys from station):**
1. Pilot selects sell offer and specifies quantity
2. System checks resource availability and pilot's funds
3. Resources are deducted from station's storage modules
4. Funds are transferred from pilot's account to owner's account
5. Trade is saved in trade operations history

**Trade Process (pilot sells to station):**
1. Pilot selects buy offer and specifies quantity
2. System checks limits and station's funds
3. Resources are loaded into station's storage modules
4. Funds are transferred from owner's account to pilot's account
5. Trade is saved in trade operations history

**Trade History:**
- System saves information about each completed trade
- Records: resource, quantity, price, participants, date and time
- Owner and Managers can view all history
- Pilot sees only their own trades
