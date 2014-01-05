controllers take messages

controllers generate commands to send to their characters. AI does this in reaction to getting a message, players do this from input strings.

a person sends a string, which is then parsed into a player_command. this is queued. the scheduler will take one player_command from a player per pass. the player_command is translated into a command then sent to the character.