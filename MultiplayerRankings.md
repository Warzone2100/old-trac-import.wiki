# Multiplayer Rankings

This is proposal (with some first, probably stupid design ideas) for introducing a multiplayer ranking system in Warzone2100.

## Rational

The medals in Warzone2100 are nice to look at, but very often they are not very helpful for deciding which teams might be fair or not. Furthermore, they only give an incentive boost when first starting to play Warzone2100. The idea is to introduce a point based ranking system like Elo or Glicko, two popular ranking systems especially used in games like Go or Chess. Warzone2100's balancing is quite stable (e.g. the balance is not being tweaked with every new minor release as far as I know) and Warzone2100 3.1 has a quite reliable and cheat resistent network code now - which should be the major prerequisites and should therefore allow starting to design a more sophisticated ranking system as of Warzone2100 3.1.

*Advantages:*

* Incentive for both new and old players to keep playing Warzone2100.
* Offers a measure to check how quickly one's own skill is improving.
* Helps in forming more fair teams (usually such rating algortihms are able to give an estimate of the likelyhood to win and can therefore help matching players or teams with a 50:50 chance).
* Reduces risk and benefit of a host forming unfair teams, i.e. such a host/team does gain nearly no points for winning against bad players.
* Ranking system can be used for benchmarking AIs, too.
* "Scales" better: The matchmaking at the moment is mostly being made through knowing the other players already thanks to the manageable size of the community. This obviously won't work on larger scale anymore.
* Might help making Warzone2100 the first FLOSS game accepted in and at "professional" leagues and tournaments if such a ranking system (including the gameplay itself) were working reliably.
* Could also improve testing and experimenting with non-"standard" game modes: E.g. a T1, normal game with the default maps will probably have the most players, therefore making it the most difficult to obtain top ranks. While some people might find that they can achieve more in one of the mods for instance.
* The general activity, the mean point differences, the dynamics in points in various ladders for different modes and other information from ladders could be used as an objective measure of whether a mode is attractive/balanced/challenging/...


## Implementation Considerations

Warning - I have nearly no game development experience - therefore most of the things here are probably plain stupid. Feel free to add/improve :).


### Ranking Algorithm

*Elo:*
* Simple (basically just three short & sweet formulas)
* Public domain
* Well tested in practice
* Designed for 1vs1 games

*Glicko(-2):*
* Based on Elo
* Public domain
* Designed for 1vs1 games

*TrueSkill:*
* Based on Glicko
* Pretty new
* Used in a lot of Xbox Live games on the Xbox360
* Software patents @Microsoft - they allow non-commercial use though (but compatibility with GPL etc. might be difficult? And Linux distributions like Debian or Fedora would not include it)
* Can be used for team matches
* Is supposed to converge faster than Elo or Glicko


Additionally it'd need to be decided whether to keep the outcome of every game: Allows switching between and using several ranking algorithms. Or whether to just keep the state of the current ranking result with no further history (all algorithms mentioned above only need the previous rating and the result of the current game to determine a new rating, no history needed; does keeping all game results cause any issues?).

Note: I like such rating algorithms a lot because of their "simplicity". They do not count how long the game lasted, how badly you lost or how many units you killed. Such parameters are nice for things like the medals currently implemented in Warzone2100, but every added parameter in a ranking system would need to be extensively tested and tweaked. The less but therefore more well tested parameters, the more difficult it is for someone to complain about his/her rating and the easier it is to objectively, mathematically argue about it.

### Quitting

One of the challenges is to avoid anyone getting an advantage by quitting shortly before losing the game. If a player has connectivity issues or crashes, then this game should be counted as a loss for the according player.

Probably the easiest way to implement is to introduce dedicated hosting servers. Which could either automatically, periodically show up in a special section of the lobby or could be started transparently when a player "hosts" a game with a selected "Ranked game" checkbox. Disadvantage: Needs fast, expensive extra hardware.

Or an on-demand proxy service: If connection errors were occuring such a service would be used as an on-demand VPN tunnel. The VPN tunnel server is then able to judge again which of the players is responsible for the connection issues - but due to the simple existence of such a proxy it will actually almost never be used as the simple presence will elliminate the incentive to rage quit.

### Judging

With the first suggestion, the dedicated game hosting servers, this is easy to do: These servers run a copy of the original Warzone2100 code (excluding the GUI) and are therefore able to directly determine which player(s) have won.

For the on-demand proxy service suggestion this is a little bit more difficult: Players could use public-private key pairs to acknowledge and sign a common game state periodically (e.g. a signature of a hash of all changes within the last x game steps). If an inconsistency between the game states occures (due to cheating/bugs/syncing issues/...) and one or all of the parties therefore refuse to sign the game state then the game state could be reset to the last uniformly signed game state - which shouldn't be an issue if signatures are made about every 3 seconds or so. However, if a player refuses to accept any new game state updates (e.g. because a player noticed that he's going to lose) then some mechanism would be needed to detect and prove that a player is blocking game updates or that a player is sending invalid game updates... (how does the current network and game state code work like in WZ2100? If it is kind of turn-based, then it should be relatively easy. Otherwise... not).

### Authentication

There should be some (unfinished) patches somewhere which allow authentication via the Warzone2100 forum accounts. Should these accounts be used for the whole authentication or would some automatically generated public-private key pairs make sense to allow portability/decentralization and unregistered, though still ranked games?


### Generic vs. Specific

A ranking service could probably be useful for a lot of FLOSS games (for instance The Battle for Wesnoth, Warmux, Xonotic, Open Arena, 7 Kingdoms Ancient Adversaries, ...) and a combined ranking platform could be useful to additionally increase publicity through each other to multiply each others user base. However coming up with a generic architecture is probably not easy to do, as judging will probably need some neutral entity which knows each specific game protocol.

## Implementation: Ranking Protocol

*TODO: Insert packet formats and detailed ranking protocol here*

# Further notes

Haha, just noticed that actually Xonotic, a GPL'ed first person shooter, already has an Elo rating system. That definitely seems worthy to check out and look at to determine how they prevent cheating. [http://stats.xonotic.org/](http://stats.xonotic.org/)

# Further Readings:

* [[NetworkCode]]
* [https://en.wikipedia.org/wiki/Elo_rating_system](https://en.wikipedia.org/wiki/Elo_rating_system)
* [https://en.wikipedia.org/wiki/Glicko_rating_system](https://en.wikipedia.org/wiki/Glicko_rating_system)
* [https://en.wikipedia.org/wiki/Chess_rating_systems](https://en.wikipedia.org/wiki/Chess_rating_systems)
