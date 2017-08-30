The following document describes the various roles in OSEM and their current permissions to handle settings in the admin side of the application. 

## General Info
OSEM comes with role-based administration for the conferences. 

Except for roles, there is also the `is_admin` attribute in User model, which gives the user access everywhere.

### Role Definition

Roles are defined in 
* app/models/ability.rb for users without a role, and in
* app/models/admin_ability.rb for users with role(s)

### User Roles
* You can see a user's roles in `admin/users#show`, if you have the `is_admin` flag enabled.
* You can see all roles, and their users, for a specific conference from `admin/roles#index` and `admin/roles#show` 
(Follow the link _Roles_ found at the bottom of the left sidebar menu in admin area)

## Organization level role

### Organization admin
Organization administrators in OSEM are administrators of a particular organization. Being the administrator of the organization which hosts different conferences, the organization admins have the right to manage their own organization which includes all the conferences hosted by their organization. An organization itself can have multiple organization admins.

Therefore, on the admin side, the organization admins have full access to the following parts of __all conferences within their organization__:

| Features | Create | Update | Show | Destroy |
| :-------- | :-------: | :-------: |:-------:|:-------|
| Organization | :+1:* | :+1:* | :+1: | :+1:* |
| Conferences | :+1: | :+1: | :+1: | :+1: |
| Booths | :+1: | :+1: | :+1: | :+1: |
| Campaigns| :+1: | :+1: |:+1: | :+1: |
| Cfps| :+1: | :+1: |:+1: | :+1: |
| Comments| :+1: | :+1: |:+1: | :+1: |
| Commercials| :+1: | :+1: |:+1: | :+1: |
| Contacts| :+1: | :+1: |:+1: | :+1: |
| Difficulty levels| :+1: | :+1: |:+1: | :+1: |
| Email settings| :+1: | :+1: |:+1: | :+1: |
| Event| :+1: | :+1: |:+1: | :+1: |
| Event types| :+1: | :+1: |:+1: | :+1: |
| Event users| :+1: | :+1: |:+1: | :+1: |
| Events registrations| :+1: | :+1: |:+1: | :+1: |
| Lodgings| :+1: | :+1: |:+1: | :+1: |
| Payments| :+1: | :+1: |:+1: | :+1: |
| Programs| :+1: | :+1: |:+1: ||
| Registrations| :+1: | :+1: |:+1: | :+1: |
| Registration periods| :+1: | :+1: |:+1: | :+1: |
| Resources| :+1: | :+1: |:+1: | :+1: |
| Roles| :+1: | :+1: |:+1: | :+1: |
| Rooms| :+1: | :+1: |:+1: | :+1: |
| Schedules| :+1: | :+1: |:+1: | :+1: |
| Splashpages| :+1: | :+1: |:+1: | :+1: || :+1: | :+1: |:+1: | :+1: |
| Sponsors| :+1: | :+1: |:+1: | :+1: |
| Sponsorship levels| :+1: | :+1: |:+1: | :+1: |
| Subscriptions| :+1: | :+1: |:+1: | :+1: |
| Targets| :+1: | :+1: |:+1: | :+1: |
| Tickets| :+1: | :+1: |:+1: | :+1: |
| Ticket purchases| :+1: | :+1: |:+1: | :+1: |
| Tracks| :+1: | :+1: |:+1: | :+1: |
| Users
| User roles| :+1: | :+1: |:+1: | :+1: |
| Venues| :+1: | :+1: |:+1: | :+1: |
| Visits| :+1: | :+1: |:+1: | :+1: |

:+1:* : Only for the organization(s) the user has the organization_admin role
  
## Conference level role

### Organizers

Organizers are the people who host a particular conference. Organizers are different than organization admin as organizers are restricted to a particular conference only. A conference itself can have multiple organizers.

Organizers of a conference have full access to the following parts within their __own conference__ in the admin side:

| Features | Create | Update | Show | Destroy |
| :-------- | :-------: | :-------:|:-------:|:-------|
| Organization||| :+1: ||
| Conference| :+1: | :+1: | :+1: | :+1: |
| Booths | :+1: | :+1: | :+1: | :+1: |
| Campaigns| :+1: | :+1: |:+1: | :+1: |
| Cfps| :+1: | :+1: |:+1: | :+1: |
| Comments| :+1: | :+1: |:+1: | :+1: |
| Commercials| :+1: | :+1: |:+1: | :+1: |
| Contacts| :+1: | :+1: |:+1: | :+1: |
| Difficulty levels| :+1: | :+1: |:+1: | :+1: |
| Email settings| :+1: | :+1: |:+1: | :+1: |
| Event| :+1: | :+1: |:+1: | :+1: |
| Event schedules| :+1: | :+1: |:+1: | :+1: |
| Event types| :+1: | :+1: |:+1: | :+1: |
| Event users| :+1: | :+1: |:+1: | :+1: |
| Events registrations| :+1: | :+1: |:+1: | :+1: |
| Lodgings| :+1: | :+1: |:+1: | :+1: |
| payments| :+1: | :+1: |:+1: | :+1: |
| Programs| :+1: | :+1: |:+1: | |
| Registrations| :+1: | :+1: |:+1: | :+1: |
| Registration periods| :+1: | :+1: |:+1: | :+1: |
| Resources| :+1: | :+1: |:+1: | :+1: |
| Roles| :+1: | :+1: |:+1: | :+1: |
| Rooms| :+1: | :+1: |:+1: | :+1: |
| Schedules| :+1: | :+1: |:+1: | :+1: |
| Splashpages| :+1: | :+1: |:+1: | :+1: || :+1: | :+1: |:+1: | :+1: |
| Sponsors| :+1: | :+1: |:+1: | :+1: |
| Sponsorship levels| :+1: | :+1: |:+1: | :+1: |
| Subscriptions| :+1: | :+1: |:+1: | :+1: |
| Targets| :+1: | :+1: |:+1: | :+1: |
| Tickets| :+1: | :+1: |:+1: | :+1: |
| Ticket purchases| :+1: | :+1: |:+1: | :+1: |
| Tracks| :+1: | :+1: |:+1: | :+1: |
| Users
| User roles| :+1: | :+1: |:+1: | :+1: |
| Venues| :+1: | :+1: |:+1: | :+1: |
| Visits| :+1: | :+1: |:+1: | :+1: |

### CFPs

A user with Call for papers role handles all the parts of the conference related to but not limited to hadling talks, events and schedules in the conference.

The following are the permissions of a user  with CFP role for his/her __own conference__ in the admin side:


| Features | Create | Update | Show | Destroy |
| :-------- | :-------: | :-------:|:-------:|:-------|
| Organization
| Conference| | | :+1: | |
| Campaigns
| Cfps| :+1: | :+1: |:+1: | :+1: |
| Comments| | |:+1: | |
| Commercials| :+1: | :+1: |:+1: | :+1: |
| Contacts
| Difficulty levels| :+1: | :+1: |:+1: | :+1: |
| Email settings| :+1: | :+1: |:+1: | :+1: |
| Event| :+1: | :+1: |:+1: | :+1: |
| Event schedules| :+1: | :+1: |:+1: | :+1: |
| Event types| :+1: | :+1: |:+1: | :+1: |
| Events registrations|||:+1: ||
| Lodgings
| payments| :+1: ||||
| Programs| :+1: | :+1: |:+1: | :+1: |
| Registrations
| Registration periods
| Resources|| :+1: |:+1: ||
| Rooms
| Schedules| :+1: | :+1: |:+1: | :+1: |
| Splashpages
| Sponsors
| Sponsorship levels
| Subscriptions
| Targets
| Tickets
| Ticket purchases
| Tracks| :+1: | :+1: |:+1: | :+1: |
| Users
| User roles| :+1:* | :+1:* |:+1: | :+1:* |
| Venues

:+1:* : Can only add the role **CfP** to users Only for users wih role CFP.
### Track organizers

| Features | Create | Update | Show | Destroy |
| :-------- | :-------: | :-------:|:-------:|:-------|
| Organization
| Conference| | | :+1: | |
| Booths
| Campaigns
| Cfps
| Comments
| Commercials| :+1:** | :+1:** | :+1:** | :+1:** |
| Contacts
| Difficulty levels
| Email settings
| Event| :+1:** | :+1:** | :+1:** | |
| Event types
| Lodgings
| Payments
| Programs||| :+1: ||
| Registrations|  |  | |  |
| Registration periods
| Resources|| | |  |
| Rooms
| Schedules| :+1:** |:+1:** | :+1:** | :+1:** |
| Splashpages
| Sponsors
| Sponsorship levels
| Subscriptions
| Targets
| Tickets
| Ticket purchases
| Tracks| | |:+1:** | |
| Users
| User roles| :+1:* | :+1:* |:+1: | :+1:* |
| Venues

:+1:* : Only for users wih role Track Organizer.  
:+1:** : Only if event that belongs to the track(s) of the Track Organizer

### Info desk role

Users with info desk roles are people handling the registration part of the conference. 

The following are the permissions of a user with Info Desk role for his/her __own conference__ in the admin side:

| Features | Create | Update | Show | Destroy |
| :-------- | :-------: | :-------:|:-------:|:-------|
| Organization|||||
| Conference| | | :+1: | |
| Booths
| Campaigns
| Cfps
| Comments
| Commercials
| Contacts
| Difficulty levels
| Email settings
| Event
| Event types
| Lodgings
| Payments
| Programs
| Registrations| :+1: | :+1: |:+1: | :+1: |
| Registration periods
| Resources|| :+1: |:+1: | :+1: |
| Rooms
| Schedules
| Splashpages
| Sponsors
| Sponsorship levels
| Subscriptions
| Targets
| Tickets
| Ticket purchases
| Tracks| 
| Users
| User roles| :+1:* | :+1:* |:+1: | :+1:* |
| Venues

:+1:* : Only for users wih role Info Desk