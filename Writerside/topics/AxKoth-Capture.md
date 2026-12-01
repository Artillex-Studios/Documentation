# Capture

### How to win in capture mode?
* You must stay in the koth zone for x seconds without getting knocked out. The winner is the player, who can stay in for the whole capture time.

### Default Capture Koth Config:
<code-block lang="yaml" ignore-vars="true" collapsible="false" show-white-spaces="true">
    <![CDATA[

	# DOCUMENTATION: https://docs.artillex-studios.com/axkoth.html
	# ITEM BUILDER: https://docs.artillex-studios.com/item-builder.html

	display-name: "&#FF0000CAPTURE KOTH"

	# which koth mode should be active? modes:
	# CAPTURE - requires a player to be in the koth zone without getting knocked out for a set time
	# SCORE - every second a player is in the koth zone, their time will increase, at the end the winner will be the player with the most time
	# do not edit this, just create a new koth if you want the other one
	mode: CAPTURE

	# these settings are for the CAPTURE mode
	settings:
	  # the time needed to capture a koth
	  capture-time-seconds: 180
	  # if a player stops capturing the koth, should the timer reset?
	  capture-end-reset-time: true
	  # the max time a koth can run for
	  # set to -1 to make it run until someone wins
	  max-time-seconds: 7200
	  # if the max time is reached, should the player who is currently capturing get the rewards?
	  end-reward-capturer: false

	zone:
	  location1: "world;0.0;0.0;0.0;0.0;0.0"
	  location2: "world;5.0;5.0;5.0;0.0;0.0"

	rewards:
	  - # who should get the reward? PLAYER = the last capturer from team, TEAM = everyone who is part of the team
		scope: "PLAYER"
		# the chance that this reward is given
		chance: 100.0
		items:
		  - material: diamond
			name: "&#00FFFFShiny diamond"
			amount: 1
		# you can use %player% as a placeholder for the player's name
		commands:
		  - "give %player% diamond 3"
		message:
		  - ""

	# set to -1 to make it that everyone in the world can see it
	# set to 0 to make it that everyone on the server can see it
	# how far should the messages.yml broadcasts section messages reach?
	broadcast-distance: 0

	starter:
	  enabled: true
	  material: "BLAZE_POWDER"
	  glow: true
	  name: "&#FF0000%displayName% Koth Starter"
	  lore:
		- " "
		- "&#FF0000Information:"
		- " &#444444❙ &#FFAA66Location: &f%x%; Y%y%; Z%z%"
		- " &#444444❙ &#FFAA66Time: &f%time_formatted%"
		- " &#444444❙ &#FFAA66Max Time: &f%maxTime_formatted%"
		- " "
		- "&#FF0000ᴄʟɪᴄᴋ ᴛᴏ sᴛᴀʀᴛ"

	# set to 0 to disable
	# this is ONLY checked on schedule start & starter use
	minimum-players: 0

	hologram:
	  enabled: true
	  location-offset:
		x: 0
		y: 1.5
		z: 0
	  lines:
		- "&#FF0000&l%displayName%"
		- "&f%capturer% &7| &f%timeLeft_formatted%"

	bossbar:
	  enabled: true
	  only-show-when-capturing: false
	  # set to -1 to make it that everyone in the world can see it
	  # set to 0 to make it that everyone on the server can see it
	  view-distance: 64
	  name: "&#FF0000%displayName% &#DDDDDD| &#FF6600%capturer% &#DDDDDD(%timeLeft_formatted%)"
	  # colors: https://javadoc.io/static/net.kyori/adventure-api/4.11.0/net/kyori/adventure/bossbar/BossBar.Color.html
	  color: RED
	  # styles: https://javadoc.io/static/net.kyori/adventure-api/4.11.0/net/kyori/adventure/bossbar/BossBar.Overlay.html
	  style: NOTCHED_20

	scoreboard:
	  enabled: true
	  only-show-when-capturing: false
	  # set to -1 to make it that everyone in the world can see it
	  # set to 0 to make it that everyone on the server can see it
	  view-distance: 64
	  title: "&#FF0000&l%displayName%"
	  lines:
		- " "
		- "&#FF0000Location:"
		- " &#444444❙ &fX%x%; Y%y%; Z%z%"
		- " "
		- "&#FF0000Capturer:"
		- " &#444444❙ &f%capturer%"
		- " "
		- "&#FF0000Time:"
		- " &#444444❙ &f%timeLeft_formatted%"
		- " "
		- "&#FF0000play.yourserver.com"

	# in this section you can override parts from the messages.yml, for example if you don't want a start message for this koth, set start here to ""
	broadcasts:
	  start: ""
	  started-with-starter: ""
	  stop: ""
	  capture-start: ""
	  capture-status: ""
	  capture-lost: ""
	  captured: ""
	  out-of-time: ""

	# to enable this remove the [] and the # from the next line
	start-commands: []
	#  - "say Koth started!"

	end-commands: []
	#  - "say Koth ended"

	capture-start-commands: []
	#  - "say %capturer_name% is now capturing the %name% koth!"

	capture-end-commands: []
	#  - "say The %name% koth is no longer being captured!"

	# wiki: https://docs.artillex-studios.com/discord-webhook-builder.html
	# make sure to set a webhook url, you can get an url by hovering over a channel > Edit Channel > Integrations > Create Webhook > Copy WebHook Url
	webhook:
	  # your webhook url here
	  url: ""
	  start:
		enabled: true
		content: Get ready!
		username: ""
		avatar-url: ""
		embeds:
		  - title:
			  text: "%name% - STARTED"
			  url: ""
			description: ""
			color: "#FF0000"
			timestamp: "%timestamp%"
			image-url: ""
			thumbnail-url: ""
			video-url: ""
			author:
			  name: ""
			  icon-url: ""
			  url: ""
			footer:
			  icon-url: ""
			  text: ""
			fields:
			  - inline: true
				name: Time
				value: "%timeLeft_formatted%"
	  stop:
		enabled: true
		content: ""
		username: ""
		avatar-url: ""
		embeds:
		  - title:
			  text: "%name% - STOPPED"
			  url: ""
			description: ""
			color: "#CC0000"
			timestamp: "%timestamp%"
			image-url: ""
			thumbnail-url: ""
			video-url: ""
			author:
			  name: ""
			  icon-url: ""
			  url: ""
			footer:
			  icon-url: ""
			  text: ""
			fields:
			  - inline: true
				name: Time
				value: "%timeTaken_formatted%"
	  capture-start:
		enabled: true
		content: ""
		username: ""
		avatar-url: ""
		embeds:
		  - title:
			  text: "%name% - CAPTURE STARTED"
			  url: ""
			description: ""
			color: "#AAFFAA"
			timestamp: "%timestamp%"
			image-url: ""
			thumbnail-url: ""
			video-url: ""
			author:
			  name: ""
			  icon-url: ""
			  url: ""
			footer:
			  icon-url: ""
			  text: ""
			fields:
			  - inline: true
				name: Capturer
				value: "%capturer_name%"
			  - inline: true
				name: Team
				value: "%capturer_team_name%"
			  - inline: true
				name: Time
				value: "%timeLeft_formatted%"
	  capture-end:
		enabled: true
		content: ""
		username: ""
		avatar-url: ""
		embeds:
		  - title:
			  text: "%name% - CAPTURE STOPPED"
			  url: ""
			description: ""
			color: "#FFAAAA"
			timestamp: "%timestamp%"
			image-url: ""
			thumbnail-url: ""
			video-url: ""
			author:
			  name: ""
			  icon-url: ""
			  url: ""
			footer:
			  icon-url: ""
			  text: ""
			fields:
			  - inline: true
				name: Capturer
				value: "%capturer_name%"
			  - inline: true
				name: Team
				value: "%capturer_team_name%"
			  - inline: true
				name: Time
				value: "%timeLeft_formatted%"
	  captured:
		enabled: true
		content: ":tada:"
		username: ""
		avatar-url: ""
		embeds:
		  - title:
			  text: "%name% - CAPTURED"
			  url: ""
			description: ""
			color: "#00FF00"
			timestamp: "%timestamp%"
			image-url: ""
			thumbnail-url: ""
			video-url: ""
			author:
			  name: ""
			  icon-url: ""
			  url: ""
			footer:
			  icon-url: ""
			  text: ""
			fields:
			  - inline: true
				name: Capturer
				value: "%capturer_name%"
			  - inline: true
				name: Team
				value: "%capturer_team_name%"
			  - inline: true
				name: Time
				value: "%timeTaken_formatted%"

    ]]>
</code-block>