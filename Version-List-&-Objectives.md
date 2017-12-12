## Version 1:

A) User management

1. Minimal registration with user/password assigned to a dash id.  

B) Campaign management

1. Feature: create a campaign & have it assigned to the user's dash.  Second show in list.
1. Feature: join a _game instance_, either as player of your own or someone else's campaign.  Second, generate default _organization_ & _player character_, which `belongs_to` the dash of the current user.  Third, both defaults (_organization_ & _player character_) should `belong_to` the organization/country
1. The dashboard feature should show _game instances_
  * a user runs
  * a user is participating in
  * all old/inactive (eventually)
1. Should send data through internal engine controllers
1. Should display an internal engine html view of dashboard
1. Should display an internal engine html view of game instances
1. Should CRUD game_types
1. Should CRUD organization_types

## Next Version 

1. Quit campaign button
1. Give up your campaign button
1. Status of user / player active last
1. Omni Auth


