Welcome to the game_enrollment wiki!

_Work in progress_

# Version map

Terms:  It is always rather nebulous picking expressive names ... 

* game instance - what we call each individual game ran by a user of the site.  Other synonyms might be campaign, scenario, episode
* game type - table for describing each instance which `has_many` that `belongs_to` _game instances_
* organization - inside a _game instance_ this is the individual title for a group.  Other synonyms might be country, clan, army. 
* organization type - table for describing each instance which `has_many` that `belongs_to` _organizations_. 
* player character - in the the _game instance_, this is the name we use for the user playing

## Version 1:

1. Minimal registration with user/password assigned to a dash id.  
1. Feature: create a campaign & have it assigned to the user's dash.  Second show in list.
1. Feature: join a _game instance_, either as player of your own or someone else's campaign.  Second, generate default _organization_ & _player character_, which `belongs_to` the dash of the current user.  Third, both defaults (_organization_ & _player character_) should `belong_to` the organization/country
1. Should send data through controllers
1. Should display a html view of dashboard
1. Should display a html view of game instances
1. Should CRUD game_types
1. Should CRUD organization_types



