As of 1.5 mojang introduced a feature called scoreboard teams. This allows plugins to create teams and put players into them. 
 
Every team has the following properties:
* Team name - up to 16 characters long name which is used for sorting in tablist (alphabetically by team name)
* Prefix - name tag prefix displayed on all players in the team
* Suffix - name tag suffix displayed on all players in the team
* Nametag visibility (1.8+) - whether nametag is visible or not
* Collision rule (1.9+) - whether player pushes others or not
* Color (1.13+) - color of name in nametag and glow color
* Team options - two booleans, one allows pvp between players in the same team and the other one allows players to slightly see invisible players in the same team

Players are sorted alphabetically by their team name. Players within the same team are sorted alphabetically by their username. Players with no team are sorted alphabetically by their username above all players with a team.  

By enabling nametag feature in config you enable the whole scoreboard team handling. It is not possible to use any of the above features without assigning players to teams. Therefore, if you enable it, TAB will handle sorting, nametags, glow color, collision etc. Compatibility with other plugins can easily be achieved using placeholders.  

If you want sorting but not nametags, just don't configure any prefix/suffix. If you want another plugin to handle scoreboard teams, configure sorting in that plugin.

To set up compatibility with glow plugins check out [How to make TAB compatible with glow plugins](https://github.com/NEZNAMY/TAB/wiki/How-to-make-TAB-compatible-with-glow-plugins).