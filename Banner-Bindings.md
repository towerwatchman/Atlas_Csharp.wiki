##BANNER BINDINGS
#v1.0
#05032025

###Text Bindings
RecordID

AtlasID

F95ID

Title

Creator

Engine

Status

Likes

Favorites

Views

Category

Overview

OS

SiteUrl

Tags

Collection

CurrentSelectedVersion

Rating

LatestVersion

Censored

Language

Genre

ReleaseDate

Translations

Voice

ShortName

###Bool Bindings
IsFavorite

#Image Bindings
SmallCapsule

MainCapsule

-------------

### SVG Bindings
## For these you have to use a path and {StaticResource xNAME}

```<Path Data="{StaticResource atlas_logo_s}"
   Fill="{DynamicResource AltasLogo_Foreground}"
   RenderTransformOrigin=".5,.5"
   Margin="0"
   HorizontalAlignment="Center" VerticalAlignment="Center" Stretch="Uniform">
 <Path.RenderTransform>
     <ScaleTransform ScaleX=".85"
                     ScaleY=".85" />
 </Path.RenderTransform>
</Path>
```

#Bindings
atlas_logo_s

atlas_logo_full

home_icon

store_icon

console_icon

profile_icon

settings_icon

notification_icon

friends_icon

down_icon

list_icon

grid_icon

import_icon

refresh_icon

interface_icon

add_icon

library_icon

platforms_icon

appearance_icon

----------------

metadata_icon

customgame_icon

search_icon

database_icon

mac_icon

windows_icon

games_icon

game_icon

videos_icon

music_icon

date_icon

like_icon

views_icon

rating_icon

favorite_icon

### For Testing
All bindings use a FallbackValue when nothing is loaded ex: Text="{Binding Status, FallbackValue=Completed}"

Link to Discord Message: https://discord.com/channels/773924906923851776/1078426553777672262/1347009370696843284