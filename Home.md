Project 2 ideas:

Distance Lunch app: Get Me Somethin. LunchTime. Lets Get Lunch. Get Lunch, Gettin Lunch, Getting Lunch - attach user orders to volunteer drivers picking up lunch - drivers can pick to bring users or pick up orders - complex driver profiles - food locations set with admin - specific orders/by-item orders - (extra) transfer money? (add fake credit to users/drivers)

Workflow of a drive:
- Driver declares that he is making a drive to Location X, up to Y days in advanced
	- Driver states whether visitors or pickup only, and limits on all values (visit or pickup not both for ezmode)
- Users can join the drive/add an order, (extra) if they fit any criteria made by the driver, and submit required information
- Joins are allowed while there is room. Driver sets cut-off time where drive becomes final (defaults to 30min before departure, for example)
	- payment transfers are made at this time if selected
	- drive is marked as completed
		- (extra) driver can issue refunds
- Driver executes drive

NOTE: LEARN SQL INDICES
Database/models/logic:
 - locations table for confirmed, admin-level ordering spots
	- contains store info, physical address, by-item menu (with prices, bonus feature if they update automatically)
	- allows for specific by-item orders for users to pay exact amount
 - users table with basic login + info + settings. Email, Display Name, password combo. Id for table
 - drivers table with advanced settings for drivers, attach to user table for login/base level settings
	- drivers can set defaults for accepting payments. i.e. payment options, if required before, wanting $x per order extra, (extra) accepting tips, etc.
	- settings for ppl to come with you, order number cap, $/order cap, etc. Customizable per order
		- (extra) optional "require driver to accept" - drivers must accept every incoming users, not default
		- (extra) saved custom settings per location, such as taking larger or more orders
	- drivers set their work location, (extra) set up what work locations they will take food to
		- (extra) custom settings per work location, such as ppl from company x need to pay first or pay extra
- (extra) custom locations table with driver created locations, allow drivers to share these publicly with other drivers or not
	- by default text-only ordering (i.e. gimme #25, no rice. Will pay $10, rather than by-item order)
		- (extra) drivers can customize locations with manually created menu, submit for edit and addition to global site
		- (extra) users can request location be made admin-level. after enough requests we add to our queue (new table)
- current drives table
	- active/open drives, for edits to be made
	- time approximates included
- completed drives table
	- completed/previous drives, just to have on file
- no change to completed drives
	
- notification on order cancel for user

bonus ideas:
- message system between users (mailbox, not IM) (own table)
- report system for drivers/users (own table)
- rating system for drivers/users (own table)
BARE MINIMUM: user profiles driver profiles admin logins with viewing all info (users, drives, locations) credit transfers setting up and joining drives (of pick up and come with) pick up locations with menus that work completing drives

Description: a paragraph description of your proposal describing the features and any extra techs you want to incorporate

Ever wanted to go out for lunch, but had noone to go with or no way to get there? The solution is here: "Getting Lunch". We will provide a full service web based application for coworkers to easily join or order with each other. This will be accomplished by having users set up "drives" to lunch destinations, and allow other users to "join" the driver or "pick up" from them. Users can view "drives" within their selected company, the time and destination of those drives, and sign up for that "drive". Drivers will have full control and customization of their "drive", users will be able to transfer funds to the driver, and admin accounts will be able to view and manage all data of the application, including current drives, archived drives, users/drivers, and locations/menus.
