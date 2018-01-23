Looking for a tool to allow people to quickly setup all the meta-game or outside interaction they need to get people playing their game.  Use as many reliable gems as possible, but remove the configuration needed for them.

Use this process with gem making to generate the custom scaffolding necessary to configure views/controllers based on models - https://www.nopio.com/blog/creating-scaffold-generator-rails/

* sign up process - devise gem
  * user / pass / email collection
  * user authorization
* starting a new instance of a game - ?
  * configuring options
  * inviting players
  * landing pad players 
    * list of framework / admin / game resources
    * list of links by game instance admin
* management of the game instance - [administrate](https://robots.thoughtbot.com/announcing-administrate) gem
  * membership to game instance
  * logs activity 
  * changing of settings
* permissions - pundit gem
  * management of who created game instance
  * who can be admin of game instance
  * who can view which pages
* pagination by default on all dash views - probably included in administrate already