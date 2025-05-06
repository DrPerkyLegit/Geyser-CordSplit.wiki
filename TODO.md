# TODO
- Make sure every position related packet makes it on this list one way or another (i might have missed some + game updates)  
- Find any possible limitations and add them to the [list of limitations](https://github.com/DrPerkyLegit/Geyser-CordSplit/wiki/Limitations)
- Rewrite entire event system to be more like spigot events, should allow 2 funcs, one that takes base event, one takes geyser connection and direct packet, like ServerboundMovePlayerPosPacket  
- Find a way to show the bedrock client the actual cords (maybe with jsonui and bossbar)  


## Unhandled Packets
https://minecraft.wiki/w/Java_Edition_protocol/Packets
### Clientbound

section_blocks_update  
sound  
move_entity_pos  
move_entity_pos_rot  
add_entity  
block_destruction  
block_entity_data  
block_event  
block_update  
damage_event  
entity_position_sync  
explode  
initialize_border  
level_event  
level_particles  
map_item_data  
move_minecart_along_track  
move_vehicle  
open_sign_editor  
player_look_at  
set_border_center  
set_chunk_cache_center  
set_default_spawn_position  
teleport_entity  
chunks_biomes  
forget_level_chunk  

light_update  


### Serverbound
block_entity_tag_query  
interact  
jigsaw_generate  
move_vehicle  
pick_item_from_block  
player_action  
set_command_block  
set_jigsaw_block  
set_structure_block  
set_test_block  
sign_update  
test_instance_block_action  
use_item_on

## Handled Packets

### Clientbound
player_position  
set_chunk_cache_center  
level_chunk_with_light  

### Serverbound
move_player_pos  
move_player_pos_rot  