<html>
<h2>📖 Overview</h2>
<p>Condition keys are used in both <strong>Dialogue</strong> and <strong>Event</strong> files to control when a line or event should appear.<br>
Each key checks specific game state values such as weather, date, items, or player progress.</p>
<p>All conditions are treated as <strong>AND</strong> (all must be true).</p>
<hr>
<h2>📂 Supported Keys</h2>

Key | Full Name | Description | Example Values
-- | -- | -- | --
w | weather | Weather condition | "Sunny", "Rainy", "Snow"
t | time | Time range (24h, no :) | "900-1200"
l | location | NPC/player location | "Town", "Beach"
d | date | Date or day of week | "spring_15", "Mon"
i | item | Required item(s) | 458, [458,460]
f | flag | Quest/mail/recipe/boolean flag | "mail.clubCard", "recipe.Pizza"
e | event | Event completion check | "1001", "!1002"
rel | relation | Relationship condition | { "spouse": "Abigail" }


<hr>
<h2>⚙ Flag Details</h2>
<p>Flags support multiple categories:</p>
<ul>
<li>
<p><strong>Mail</strong> → <code inline="">mail.{id}</code> (e.g. <code inline="">"mail.clubCard"</code>)</p>
</li>
<li>
<p><strong>Event</strong> → <code inline="">event.{id}</code> (e.g. <code inline="">"event.1001"</code>)</p>
</li>
<li>
<p><strong>Special Orders</strong> → <code inline="">order.{id}</code> (active), <code inline="">orderdone.{id}</code> (completed)</p>
</li>
<li>
<p><strong>Recipes</strong> → <code inline="">recipe.{name}</code> (cooking), <code inline="">craft.{name}</code> (crafting)</p>
</li>
<li>
<p><strong>Keys</strong> → <code inline="">bool.RustyKey</code>, <code inline="">bool.SkullKey</code>, <code inline="">bool.TownKey</code></p>
</li>
</ul>
<p>👉 Prefix with <strong><code inline="">!</code></strong> to invert the condition.<br>
Example: <code inline="">"!mail.clubCard"</code> means the player has <strong>not</strong> received that mail.</p>
<hr>
<h2>📝 Examples</h2>
<h3>Dialogue with weather condition</h3>
```json
{
  "Rain always makes me feel a little gloomy.": 
   "w": "Rainy"
  }
}
```
<h3>Dialogue with multiple conditions</h3>
```json
{
 "The spring festival is today! Let's go together.": {
  "d": "spring_15",
  "l": "Town"
 }
}
```
<h3>Event requiring a special order completion</h3>
```json
{
 "8": {
  "2001": {
   "event": "playMusic townTheme/end",
   "f": "orderdone.CommunityCleanup"
  }
 }
}
```
<hr>
<h2>🔗 Next Steps</h2>
<ul>
<li>
<p><a href="">Dialogue States Guide</a></p>
</li>
<li>
<p><a href="">Event Expansion Guide</a></p>
</li>
<li>
<p><a href="">Relationship Cycle</a></p>
</li>
</ul></body></html>
