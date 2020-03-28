# PlayerUtils

This utility helps to work with players.\
Version Support: 1.8 - 1.15.1

```java

public void sendActionBar(Player p, String msg) // send to player ActionBar

public void sendTitle(Player p, String title, String subtitle, int fadein, int stay, int out) // send to player Title
public void sendTitle(Player p, String title, String subtitle) // send to player Title

public void sendJSONMessage(Player p, String msg) // send to player JSON Message(Example: Clickable Message)

public void hideFromAll(Player p) // hide the player from everyone
public void hideFromPlayers(Player p, List<Player> fromPlayers) // hide the player from List<Player>
public void hideFromPlayer(Player hidePlayer, Player fromPlayer) // hide the player from Player

public void showFromAll(Player p) // show the player from everyone
public void showFromPlayers(Player p, List<Player> fromPlayers) // show the player from List<Player>
public void showFromPlayer(Player showPlayer, Player fromPlayer) // show the player from Player

public void resetEffect(Player p) // remove ALL potion effects from player

public void clear(Player p) // cleared ALL items, armors from player

public void resetHealth(Player p) // reset health and food from player

public void resetGameMode(Player p) // reset GameMode from player

public void resetWalkSpeed(Player p) // reset walk speed from player

public void resetFlySpeed(Player p) // reset fly speed from player

public void allowFly(Player p, boolean allow) // enable/disable fly player

// Example to usage:
import ru.DarthBoomerPlay_.DarthCore.utils.PlayerUtils;

PlayerUtils.sendTitle(p, "Hi", "", 20, 20, 20);

```