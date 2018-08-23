## Notes

1. These are the proposed endpoints for ReAPI.  
1. Target variable definitions will be provided soon.  
1. REST URIs params in Express are mapped as `/api/:method/:section/:additional`
1. In the examples below descriptive names may be used in their place for the purposes of explanation.
1. All parameters after the section parameter and POST params get loaded into the target variable.
1. The req argument is included when the request is coming via the REST API and is primarily used for request tracing.  
1. URIs inside of brackets are optional (e.g. `/api/guild/:guild[/:additional]`)

## API Paths and Methods

### /api/topguilds/:section[/:additional]

reapi.get.topguilds(section, target, callback, req)

##### URIs

1. `/api/topguilds/server[/:servername]`  
1. `/api/topguilds/fame`  
1. `/api/topguilds/exp`

### /api/guild/:guild[/:additional]

reapi.get.guild(guild, target, callback, req)

##### URIs

1. `/api/guild/:guild`  
1. `/api/guild/:guild/chars`  
1. `/api/guild/:guild/pets`  
1. `/api/guild/:guild/recentdeaths`  
1. `/api/guild/:guild/formermembers`  
1. `/api/guild/:guild/activity`

### /api/players/:section

reapi.get.players(section, target, callback, req)

##### URIs

1. `/api/players[/fame]`  
1. `/api/players/exp`  
1. `/api/players/accountfame`  
1. `/api/players/graveyard`  
1. `/api/players/skins`  
1. `/api/players/noguild`  
1. `/api/players/oldest`  
1. `/api/players/unnamed`  
1. `/api/players/rank`

###### POST Parameters

1. `page` - Specify a page number  
1. `noPrivate` - Do not include private characters  
1. `condensed` - Do not include full equipment and skin data

### /api/player/:username/:additional

reapi.get.player(username, target, callback, req)

##### URIs

1. `/api/player/:username`  
1. `/api/player/:username/summary`  
1. `/api/player/:username/chars`    
1. `/api/player/:username/skins`  
1. `/api/player/:username/offers`  
1. `/api/player/:username/pets`  
1. `/api/player/:username/graveyard`  
1. `/api/player/:username/graveyardsummary`  
1. `/api/player/:username/famehistory`  
1. `/api/player/:username/rankhistory`  
1. `/api/player/:username/namehistory`  
1. `/api/player/:username/guildhistory`  

###### POST Parameters

1. `condensed` - Do not include full equipment and skin data

### /api/class/:section

##### URIs

1. `/api/class/:class[/:page]`

###### POST Parameters

1. `page` - Specify a page number  
1. `noPrivate` - Do not include private characters  
1. `condensed` - Do not include full equipment and skin data

### /api/chars/:section

##### URIs

1. `/api/chars/top`  
1. `/api/chars/dead`

###### POST Parameters

1. `page` - Specify a page number  
1. `noPrivate` - Do not include private characters  
1. `condensed` - Do not include full equipment and skin data

### /api/recentdeaths[/:page]

###### POST Parameters

1. `bf` - Base Fame (valid: 0, 20, 150, 400, 800, 2000)  
1. `ms` - Maxed Stats (valid: 0, 1, 2, 3, 4, 5, 6, 7, 8)  
1. `page` - Specify a page number  
1. `noPrivate` - Do not include private characters  
1. `condensed` - Do not include full equipment and skin data

### /api/pets/:section

##### URIs

1. `/api/pets/top`  
1. `/api/pets/ability`  