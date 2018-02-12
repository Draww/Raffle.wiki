<div align="center"><h1>Actions</h1>

<div align="left">
<b>{} = Required value</b><br><br>
Actions are functions that can be run after certain conditions are met, they can be commands, items, sounds, etc. There is an extensive list of actions that can be performed.
</div><br>

<table style="width:100%">
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Since Version</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>Chance</td>
    <td>Chance out of 100% that this action will be performed</td>
    <td>1.0</td>
    <td>[Chance=] [{action}]</td>
  </tr>
  <tr>
    <td>Delay</td>
    <td>Delays the action to be performed after the delay period in seconds</td>
    <td>1.0</td>
    <td>[Delay={time}] [{action}]</td>
  </tr>
  <tr>
    <td>SyncTask</td>
    <td>Performs the action in sync with the server tick</td>
    <td>1.3.6.2</td>
    <td>[SyncTask][{action}]</td>
  </tr>
  <tr>
    <td>PlayerCommand</td>
    <td>Executes the command as a player</td>
    <td>1.0</td>
    <td>[PlayerCommand] {command}</td>
  </tr>
  <tr>
    <td>ConsoleCommand</td>
    <td>Executes the command as the console</td>
    <td>1.0</td>
    <td>[ConsoleCommand] {command}</td>
  </tr>
  <tr>
    <td>OperatorCommand</td>
    <td>Executes the command as an operator</td>
    <td>1.0</td>
    <td>[OperatorCommand] {command}</td>
  </tr>
  <tr>
    <td>Broadcast</td>
    <td>Broadcasts the following message to the server</td>
    <td>1.0</td>
    <td>[Broadcast] {message}</td>
  </tr>
  <tr>
    <td>Message</td>
    <td>Sends the following message to the player</td>
    <td>1.0</td>
    <td>[Message] {message}</td>
  </tr>
  <tr>
    <td>JSONBroadcast</td>
    <td>Sends the JSON message to the server</td>
    <td>1.0</td>
    <td>[JSONBroadcast] {message}</td>
  </tr>
  <tr>
    <td>JSONMessage</td>
    <td>Sends the JSON message to the player</td>
    <td>1.0</td>
    <td>[JSONMessage] {message}</td>
  </tr>
  <tr>
    <td>Sound</td>
    <td>Plays the sound for the player</td>
    <td>1.0</td>
    <td>[Sound] {sound value}</td>
  </tr>
  <tr>
    <td>VaultGive</td>
    <td>Adds the amount to the players Vault economy balance</td>
    <td>1.0</td>
    <td>[VaultGive] {amount}</td>
  </tr>
  <tr>
    <td>VaultTake</td>
    <td>Takes the amount from the players Vault economy balance</td>
    <td>1.0</td>
    <td>[VaultTake] {amount}</td>
  </tr>
  <tr>
    <td>Teleport</td>
    <td>Teleports the player to the specified coordinates</td>
    <td>1.0</td>
    <td>[Teleport] {world name};{x};{y};{z}</td>
  </tr>
  <tr>
    <td>Teleport(Yaw-Pitch)</td>
    <td>Teleports the player to the specified coordinates</td>
    <td>1.0</td>
    <td>[Teleport] {world name};{x};{y};{z};{yaw};{pitch}</td>
  </tr>
  <tr>
    <td>GiveItem</td>
    <td>Gives the player the specified item</td>
    <td>1.0</td>
    <td>[GiveItem] {material}:{amount}:{item_meta}:{enchantments;level}:{name}:{lores;line2;line3...}</td>
  </tr>
  <tr>
    <td>RemoveItem</td>
    <td>Removes the player the specified item</td>
    <td>1.0</td>
    <td>[RemoveItem] {material}:{amount}:{item_meta}:{enchantments;level}:{name}:{lores;line2;line3...}</td>
  </tr>
  <tr>
    <td>TitleBroadcast</td>
    <td>Displays the title for the server</td>
    <td>1.0</td>
    <td>[TitleBroadcast] {title}</td>
  </tr>
  <tr>
    <td>TitleBroadcast(Subtitle)</td>
    <td>Displays the title & subtitle for the server</td>
    <td>1.0</td>
    <td>[TitleBroadcast] {title};{subtitle}</td>
  </tr>
  <tr>
    <td>Title</td>
    <td>Displays the title for the player</td>
    <td>1.0</td>
    <td>[Title] {title}</td>
  </tr>
  <tr>
    <td>Title(Subtitle)</td>
    <td>Displays the title & subtitle for the player</td>
    <td>1.0</td>
    <td>[Title] {title};{subtitle}</td>
  </tr>
  <tr>
    <td>ActionBarBroadcast</td>
    <td>Displays the action bar message for the server</td>
    <td>1.0</td>
    <td>[ActionBarBroadcast] {message}</td>
  </tr>
  <tr>
    <td>ActionBar</td>
    <td>Displays the action bar message for the player</td>
    <td>1.0</td>
    <td>[ActionBar] {message}</td>
  </tr>
  <tr>
    <td>Bungee</td>
    <td>Sends the player to the specified bungee server</td>
    <td>1.0</td>
    <td>[Bungee] {server}</td>
  </tr>
</table></div>