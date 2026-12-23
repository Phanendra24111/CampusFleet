# CampusFleet -- Complete Product Backlog and User Stories

**Project:** Team 06 -- CampusFleet: Smart Campus Transit & Fleet
Management\
**Institution:** Amrita Vishwa Vidyapeetham, Coimbatore\
**Team:** Tanala Phanendra (CB.SC.P2CSE26029) · Shrundan Reddy Govind
(CB.SC.P2CSE26037)

> **Document status:** Consolidated user-story catalogue aligned with
> the CampusFleet repository scope. This is a planning baseline, not a
> claim that every feature is implemented or that the wording reproduces
> every field in the GitHub Projects board. Review estimates, priorities
> and assignments during sprint planning.

## 1. Product vision

CampusFleet is a proposed cloud-native platform for tracking and
managing authorized university-operated vehicles. It supports passenger
transport, service/logistics and restricted institutional vehicles while
enforcing role- and vehicle-level access controls. It combines GPS
ingestion, live tracking, route-aware ETA, notifications, fleet
administration, reporting and DevOps observability.

## 2. Stakeholders

  -----------------------------------------------------------------------
  Stakeholder                         Main needs
  ----------------------------------- -----------------------------------
  Students, faculty and staff         Passenger routes, stops, schedules,
                                      permitted shuttle locations, ETA
                                      and alerts

  Drivers and vehicle operators       Assigned vehicle/trip details, trip
                                      start/end, GPS submission and
                                      disruption reporting

  Service personnel                   Visibility into assigned service
                                      vehicles and operational trips

  Fleet/transport administrators      Vehicle, operator, route, schedule,
                                      trip and authorized fleet reporting

  System/DevOps administrators        Deployment, service health, logs,
                                      metrics, alerts and auditability

  Security/emergency personnel        Restricted vehicle visibility only
                                      when explicitly authorized
  -----------------------------------------------------------------------

## 3. Scope and access principles

-   Passenger vehicles include campus shuttles and buses.
-   Service vehicles may include food transit, maintenance and logistics
    vehicles.
-   Restricted vehicles may include security, emergency and sensitive
    administrative vehicles.
-   General commuters see only permitted passenger-vehicle information.
-   Service personnel see only vehicles and trips assigned to their
    duties.
-   Restricted vehicle locations are not exposed to general users;
    fleet-wide visibility is limited to explicitly authorized
    administrators.
-   GPS data must be authenticated, validated and timestamped. Stale
    data must never be presented as current.

## 4. Backlog summary

  Epic                           Stories
  ---------------------------- ---------
  Access and Identity                  4
  Fleet Management                     5
  Routes and Schedules                 5
  Trip Operations                      4
  GPS and Tracking                     6
  Live Map and ETA                     3
  Notifications                        4
  Administration and Reports           4
  DevOps and Reliability               4
  Security and Audit                   1
  **Total**                       **40**

**Planning estimate:** 159 story points across 40 stories. Story points
are relative effort estimates, not hours or calendar days. Priorities
are initial recommendations.

## 5. User stories and acceptance criteria

### US01 -- Secure sign-in

**Epic:** Access and Identity\
**Priority:** Must\
**Estimate:** 5 story points

> As a campus user, I want to sign in securely so that I can access my
> authorized dashboard.

**Acceptance criteria** - Valid credentials open the authorized
dashboard - invalid credentials show a generic error - expired tokens
are rejected.

### US02 -- Role-based permissions

**Epic:** Access and Identity\
**Priority:** Must\
**Estimate:** 5 story points

> As a administrator, I want to assign permissions by role so that I can
> users access only authorized functions.

**Acceptance criteria** - Roles have explicit permissions - protected
actions are checked server-side - client-side changes cannot grant
privileges.

### US03 -- Manage user accounts

**Epic:** Access and Identity\
**Priority:** Should\
**Estimate:** 3 story points

> As a system administrator, I want to create, update and deactivate
> accounts so that I can keep access records current.

**Acceptance criteria** - Authorized admins can manage accounts -
required fields are validated - deactivated accounts cannot start new
sessions.

### US04 -- Vehicle-level access control

**Epic:** Access and Identity\
**Priority:** Must\
**Estimate:** 5 story points

> As a fleet administrator, I want to restrict access by vehicle
> category and assignment so that I can keep sensitive vehicle
> information private.

**Acceptance criteria** - Vehicle access is checked for every API and
live subscription - restricted vehicles are hidden from unauthorized
users - permission changes apply to later requests.

### US05 -- Register a vehicle

**Epic:** Fleet Management\
**Priority:** Must\
**Estimate:** 5 story points

> As a fleet administrator, I want to register a vehicle with its
> category and details so that I can include it in fleet management.

**Acceptance criteria** - An authorized admin can add a uniquely
identified vehicle - required details and category are validated -
duplicate identifiers are rejected.

### US06 -- Update vehicle status

**Epic:** Fleet Management\
**Priority:** Must\
**Estimate:** 3 story points

> As a fleet administrator, I want to update a vehicle's operational
> status so that I can avoid assigning unavailable vehicles.

**Acceptance criteria** - Only supported statuses can be saved -
unavailable vehicles cannot receive new trips - authorized fleet views
show the updated status.

### US07 -- Manage operator profiles

**Epic:** Fleet Management\
**Priority:** Should\
**Estimate:** 3 story points

> As a fleet administrator, I want to maintain driver and operator
> profiles so that I can assign trips to eligible personnel.

**Acceptance criteria** - Admins can create and update profiles -
required details are validated - inactive operators cannot be assigned.

### US08 -- Assign vehicle and operator

**Epic:** Fleet Management\
**Priority:** Must\
**Estimate:** 5 story points

> As a fleet administrator, I want to assign an approved vehicle and
> operator to a trip so that I can make trip responsibility clear.

**Acceptance criteria** - Assignments use eligible records - conflicting
assignments are rejected - the assignment is visible to authorized
users.

### US09 -- Classify vehicle categories

**Epic:** Fleet Management\
**Priority:** Must\
**Estimate:** 3 story points

> As a fleet administrator, I want to classify vehicles as passenger,
> service or restricted so that I can apply the correct access rules.

**Acceptance criteria** - Only supported categories are accepted -
category controls visibility policy - category changes do not bypass
authorization.

### US10 -- Create a route

**Epic:** Routes and Schedules\
**Priority:** Must\
**Estimate:** 5 story points

> As a transport administrator, I want to create and update approved
> routes so that I can define vehicle journeys.

**Acceptance criteria** - Admins can create/edit routes - required route
details are validated - incomplete routes cannot be activated.

### US11 -- Manage stops and destinations

**Epic:** Routes and Schedules\
**Priority:** Must\
**Estimate:** 5 story points

> As a transport administrator, I want to define ordered stops and
> service destinations so that I can represent routes accurately.

**Acceptance criteria** - Stops can be added, edited, ordered and
removed - route stop order is consistent - invalid coordinates are
rejected or flagged.

### US12 -- Configure schedules

**Epic:** Routes and Schedules\
**Priority:** Must\
**Estimate:** 5 story points

> As a transport administrator, I want to configure route schedules so
> that I can publish planned service times.

**Acceptance criteria** - Schedules reference valid routes - required
dates/times are validated - incomplete or conflicting records are
flagged.

### US13 -- View passenger routes

**Epic:** Routes and Schedules\
**Priority:** Must\
**Estimate:** 3 story points

> As a student or staff member, I want to view available passenger
> routes and stops so that I can choose a suitable shuttle.

**Acceptance criteria** - Users can view active passenger routes -
restricted service routes are not exposed - displayed records reflect
approved routes.

### US14 -- View schedules

**Epic:** Routes and Schedules\
**Priority:** Must\
**Estimate:** 3 story points

> As a student or staff member, I want to view current shuttle schedules
> so that I can plan my journey.

**Acceptance criteria** - Users can view schedules for available
routes - inactive schedules are identified or hidden - updates appear
after administrator changes.

### US15 -- Start an assigned trip

**Epic:** Trip Operations\
**Priority:** Must\
**Estimate:** 3 story points

> As a driver, I want to start an assigned trip so that I can make the
> vehicle journey active.

**Acceptance criteria** - Only the assigned eligible operator can start
a trip - start time/status are recorded - unavailable vehicles cannot
start trips.

### US16 -- End an assigned trip

**Epic:** Trip Operations\
**Priority:** Must\
**Estimate:** 2 story points

> As a driver, I want to end an active trip so that I can update trip
> history and vehicle status.

**Acceptance criteria** - Authorized operator/admin can end a trip - end
time/status are recorded - a completed trip cannot be ended twice.

### US17 -- Report delay or disruption

**Epic:** Trip Operations\
**Priority:** Should\
**Estimate:** 3 story points

> As a driver, I want to report a delay or service disruption so that I
> can inform affected users and administrators.

**Acceptance criteria** - Reports link to a trip and include
category/time - authorized users can view them - configured alerts can
be triggered.

### US18 -- View assigned trip details

**Epic:** Trip Operations\
**Priority:** Must\
**Estimate:** 2 story points

> As a driver or operator, I want to view my assigned vehicle, route and
> trip details so that I can perform the correct service.

**Acceptance criteria** - Operators see their own assignments - details
include vehicle, route/destination and status - unassigned trips are
denied.

### US19 -- Submit authenticated GPS events

**Epic:** GPS and Tracking\
**Priority:** Must\
**Estimate:** 8 story points

> As a vehicle operator/device, I want to submit authenticated GPS
> events so that I can update vehicle positions.

**Acceptance criteria** - GPS submissions require valid credentials -
events map to an authorized vehicle - rejected events are not treated as
current location.

### US20 -- Validate GPS event data

**Epic:** GPS and Tracking\
**Priority:** Must\
**Estimate:** 5 story points

> As a system, I want to validate GPS coordinates, timestamps and
> vehicle identity so that I can reject invalid location data.

**Acceptance criteria** - Coordinates are within valid ranges - required
identifiers/timestamps are checked - malformed events are rejected or
quarantined.

### US21 -- Handle duplicate and out-of-order events

**Epic:** GPS and Tracking\
**Priority:** Must\
**Estimate:** 5 story points

> As a system, I want to detect duplicate and out-of-order GPS events so
> that I can protect vehicle state consistency.

**Acceptance criteria** - Duplicate events are not processed twice -
older events cannot overwrite newer state - processing outcomes are
logged.

### US22 -- Show latest vehicle location

**Epic:** GPS and Tracking\
**Priority:** Must\
**Estimate:** 5 story points

> As a authorized user, I want to see the latest permitted vehicle
> location so that I can understand where the vehicle is.

**Acceptance criteria** - Latest permitted position is displayed with
timestamp - unauthorized positions are not returned - unavailable data
is clearly indicated.

### US23 -- Indicate GPS freshness

**Epic:** GPS and Tracking\
**Priority:** Must\
**Estimate:** 3 story points

> As a commuter or operator, I want to see when a vehicle location was
> last updated so that I can recognize stale or unavailable data.

**Acceptance criteria** - Fresh, stale and unavailable states are
distinguishable - last-update time is visible - stale data is never
labelled live.

### US24 -- Protect restricted vehicle locations

**Epic:** GPS and Tracking\
**Priority:** Must\
**Estimate:** 5 story points

> As a authorized security/fleet user, I want to view restricted vehicle
> locations only with approval so that I can protect sensitive
> operations.

**Acceptance criteria** - Restricted data requires explicit permission -
unauthorized API/WebSocket requests are denied - restricted coordinates
are excluded from commuter maps.

### US25 -- View vehicle on campus map

**Epic:** Live Map and ETA\
**Priority:** Must\
**Estimate:** 5 story points

> As a student or staff member, I want to view permitted passenger
> vehicles on a map so that I can locate my shuttle.

**Acceptance criteria** - Map shows authorized passenger vehicles and
route context - vehicle selection shows status/freshness - map errors do
not reveal protected data.

### US26 -- Calculate route-aware ETA

**Epic:** Live Map and ETA\
**Priority:** Must\
**Estimate:** 8 story points

> As a commuter, I want to see an estimated arrival time for a selected
> stop so that I can plan when to leave.

**Acceptance criteria** - ETA uses configured route and stop - valid
location updates refresh the estimate - stale or missing inputs produce
an unavailable state.

### US27 -- Handle unavailable ETA

**Epic:** Live Map and ETA\
**Priority:** Must\
**Estimate:** 3 story points

> As a commuter, I want to see when an ETA is unavailable or
> low-confidence so that I can avoid being misled.

**Acceptance criteria** - Insufficient/stale GPS produces unavailable or
low-confidence status - no fabricated precise time is shown - last
update/reason is displayed where practical.

### US28 -- Subscribe to stop alerts

**Epic:** Notifications\
**Priority:** Should\
**Estimate:** 3 story points

> As a student or staff member, I want to subscribe to arrival alerts
> for a stop so that I can receive useful updates.

**Acceptance criteria** - Users can subscribe to eligible stops/routes -
duplicate subscriptions are handled - users can remove subscriptions.

### US29 -- Receive arrival and delay notifications

**Epic:** Notifications\
**Priority:** Should\
**Estimate:** 5 story points

> As a subscribed commuter, I want to receive arrival and delay
> notifications so that I can respond to service changes.

**Acceptance criteria** - Configured conditions generate alerts - only
eligible recipients receive them - repeated events do not create
uncontrolled duplicate alerts.

### US30 -- Manage notification preferences

**Epic:** Notifications\
**Priority:** Could\
**Estimate:** 2 story points

> As a user, I want to manage notification preferences so that I can
> receive relevant updates.

**Acceptance criteria** - Users can enable/disable supported
categories - preferences persist - disabled categories do not generate
user-facing alerts.

### US31 -- View notification history

**Epic:** Notifications\
**Priority:** Could\
**Estimate:** 2 story points

> As a user, I want to review recent notifications so that I can check
> previously received updates.

**Acceptance criteria** - Users see their own notification history -
records show message/time/status where available - other users' records
are inaccessible.

### US32 -- View fleet status dashboard

**Epic:** Administration and Reports\
**Priority:** Must\
**Estimate:** 5 story points

> As a fleet administrator, I want to view authorized fleet status and
> active trips so that I can monitor operations.

**Acceptance criteria** - Dashboard summarizes
active/inactive/unavailable fleet - data respects access permissions -
freshness and error states are visible.

### US33 -- Generate trip and route reports

**Epic:** Administration and Reports\
**Priority:** Should\
**Estimate:** 3 story points

> As a transport administrator, I want to review trip and route
> summaries so that I can analyse service activity and delays.

**Acceptance criteria** - Admins can filter supported reports -
summaries include available trip/delay data - values derive from stored
trip records.

### US34 -- Review GPS data quality

**Epic:** Administration and Reports\
**Priority:** Should\
**Estimate:** 3 story points

> As a fleet administrator, I want to review valid, invalid, duplicate
> and stale GPS events so that I can investigate data quality.

**Acceptance criteria** - Report distinguishes event categories - time
and vehicle filters work - restricted coordinates are not unnecessarily
exposed.

### US35 -- Export authorized reports

**Epic:** Administration and Reports\
**Priority:** Could\
**Estimate:** 2 story points

> As a administrator, I want to export filtered reports so that I can
> share operational summaries with approved stakeholders.

**Acceptance criteria** - Only authorized users export - exports respect
filters/permissions - files include headings and generation time.

### US36 -- Run automated tests in CI

**Epic:** DevOps and Reliability\
**Priority:** Must\
**Estimate:** 5 story points

> As a developer, I want to run automated tests on code changes so that
> I can detect regressions before merging.

**Acceptance criteria** - CI runs configured tests on pull requests -
failed required checks block validation - results are visible to
reviewers.

### US37 -- Build and publish container images

**Epic:** DevOps and Reliability\
**Priority:** Should\
**Estimate:** 3 story points

> As a developer, I want to build and publish versioned container images
> so that I can make releases traceable.

**Acceptance criteria** - Images are built from reviewed source - tags
identify version/commit - failed build or scan is not published as a
successful release.

### US38 -- Deploy and verify application

**Epic:** DevOps and Reliability\
**Priority:** Should\
**Estimate:** 5 story points

> As a devops operator, I want to deploy releases and run health checks
> so that I can verify and recover deployments.

**Acceptance criteria** - Deployment uses versioned artifacts -
readiness/smoke checks run - failed health checks are reported and
recovery path is documented.

### US39 -- Monitor service health

**Epic:** DevOps and Reliability\
**Priority:** Should\
**Estimate:** 5 story points

> As a devops operator, I want to view dashboards and alerts for service
> health, latency and errors so that I can detect operational issues.

**Acceptance criteria** - Metrics/logs are collected - dashboards show
availability/latency/errors - configured alerts notify authorized
operators.

### US40 -- Maintain audit records

**Epic:** Security and Audit\
**Priority:** Should\
**Estimate:** 1 story points

> As a administrator, I want to review important administrative and
> access events so that I can trace changes and access.

**Acceptance criteria** - Events record actor/action/time - ordinary
users cannot modify audit records - only authorized roles can review
them.

## 6. Cross-cutting non-functional requirements

  -----------------------------------------------------------------------
  Area                                Requirement
  ----------------------------------- -----------------------------------
  Security                            Enforce server-side authentication
                                      and role/vehicle-level
                                      authorization on APIs, WebSockets,
                                      reports and exports.

  Privacy                             Do not expose restricted vehicle
                                      locations to unauthorized users;
                                      minimize sensitive data in logs and
                                      exports.

  Reliability                         Handle unavailable services, stale
                                      GPS, duplicate events and failed
                                      notifications without presenting
                                      false live information.

  Performance                         Measure API latency, GPS processing
                                      latency, live update delay and
                                      dashboard response under
                                      representative test loads.

  Data integrity                      Validate GPS coordinates and
                                      timestamps; prevent inconsistent
                                      trip state and duplicate event
                                      processing.

  Usability                           Provide clear loading, empty,
                                      error, stale-data and
                                      permission-denied states.

  Maintainability                     Use modular services, documented
                                      API contracts, code review and
                                      automated tests.

  Observability                       Collect service metrics, structured
                                      logs and actionable alerts without
                                      leaking sensitive location data.
  -----------------------------------------------------------------------

## 7. Suggested release grouping

  -----------------------------------------------------------------------
  Release                 Suggested scope         Stories
  ----------------------- ----------------------- -----------------------
  Release 1 -- Core       Identity, permissions,  US01--US18
  foundation              fleet records, routes,  
                          schedules and trip      
                          operations              

  Release 2 -- Tracking   GPS ingestion,          US19--US27
                          validation, live        
                          tracking, access        
                          controls and ETA        

  Release 3 --            Alerts, dashboard and   US28--US35
  Communication and       reports                 
  administration                                  

  Release 4 -- DevOps and CI/CD, deployment,      US36--US40
  operational readiness   monitoring and audit    
                          records                 
  -----------------------------------------------------------------------

Testing, security and observability should begin early and continue
throughout development, not wait until the final release.

## 8. Important dependencies

-   US01 and US02 underpin authenticated workflows; US04 enforces
    vehicle-level visibility.
-   US05 and US09 provide vehicle records and categories for assignments
    and access rules.
-   US10 and US11 provide route/stop data used by US12, US25 and US26.
-   US07 and US08 support operator and vehicle assignment before trip
    operations.
-   US15 and US19 enable active-trip GPS ingestion; US20 and US21
    protect event quality.
-   US22 and US23 provide location and freshness data to US25 and US26.
-   US26 supports arrival alerts in US28 and US29.
-   US36--US39 apply across services and should be introduced
    incrementally.

## 9. Definition of Done

A story is done when its acceptance criteria are met and demonstrated;
relevant automated tests pass; authorization and input validation are
covered where applicable; errors and stale data are handled clearly;
code is reviewed and merged; relevant documentation is updated; and the
feature is demonstrable in the agreed test environment.

## 10. Suggested GitHub Projects fields

Track each story with: **ID, title, user story, epic, priority, story
points, status, assignee, iteration/sprint, release, acceptance
criteria, dependencies and evidence/link**. Keep story-point estimates
separate from elapsed days.

## 11. Constraints and assumptions

-   Real campus fleet inventory, approved routes, GPS hardware access
    and production hosting depend on institutional approval and
    availability.
-   Initial demonstrations may use synthetic vehicle routes and GPS
    events.
-   ETA is an estimate and depends on route quality, GPS freshness and
    movement data.
-   External map, messaging and cloud services may impose usage limits
    or costs.
-   The first release targets a defined campus scope; multi-campus scale
    and advanced predictive optimization are future enhancements.
-   This document describes planned requirements. It does not assert
    that the listed functionality has already been implemented, tested
    or deployed.

## 12. Team

  -----------------------------------------------------------------------
  Member                  Roll number             Primary technical
                                                  contribution
  ----------------------- ----------------------- -----------------------
  Tanala Phanendra        CB.SC.P2CSE26029        ETA calculation and
                                                  route/stop data model

  Shrundan Reddy Govind   CB.SC.P2CSE26037        GPS ingestion API,
                                                  location validation and
                                                  event handling
  -----------------------------------------------------------------------

Both members collaborate on integration, testing, documentation and
DevOps implementation.

------------------------------------------------------------------------

**CampusFleet -- Every Vehicle. Every Route. In Real Time.**
