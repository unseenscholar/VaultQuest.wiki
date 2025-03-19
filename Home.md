<html><body>
<!--StartFragment--><html><head></head><body><h1><strong>VaultQuest - A Gamify Plugin for Obsidian - Usage Guide</strong></h1>
<p>This plugin adds RPG-style gamification elements to your Obsidian workspace by rewarding experience points (XP), levels, achievements, and items based on your writing and task completion.</p>
<hr>
<h2><strong>1. Installation</strong></h2>
<ol>
<li>Download the <code>vault-quest-release</code> folder into your Obsidian plugin directory:<br>
<code>.obsidian/plugins/vault-quest/</code></li>
<li>Enable the plugin from <strong>Settings → Community Plugins</strong> in Obsidian.</li>
<li>The plugin will initialize and start tracking stats automatically.</li>
</ol>
<hr>
<h2><strong>2. Setting Up the Plugin</strong></h2>
<p><img src="https://github.com/user-attachments/assets/787e82a4-2dac-47ff-9948-8b66e56329eb" alt="Plugin Settings 1"></p>
<ol>
<h3><strong>2.1 Tracking Notes for Task Completion</strong></h3>
<ul>
<li><strong>Tracked Notes</strong>: The plugin monitors selected notes for completed tasks (<code>- [x] Task</code>).</li>
<li>Use the command <strong>"Track Current Note for Tasks"</strong> to add a note.</li>
<li>To stop tracking, use <strong>"Remove Note from Task Tracking"</strong>.</li>
</ul>
<hr>
<h3><strong>2.2 Multipliers &amp; XP System</strong></h3>
<ul>
<li><strong>XP per character</strong>: Earn XP for writing text in Markdown notes.</li>
<li><strong>Base points value</strong>: Points awarded per completed task.</li>
<li><strong>Tag Multipliers</strong>: Assign custom difficulty levels to tasks by tagging them (e.g., <code>#hard</code>, <code>#easy</code>).</li>
</ul>
<hr>
<h3><strong>2.3 Task Assessment &amp; Automation</strong></h3>
<p><img src="https://github.com/user-attachments/assets/e46dd448-a390-4c67-86c8-163faf39eff0" alt="Plugin Settings 2"></p>
<ul>
<li><strong>Scan Completed Tasks</strong>: Manually scan for completed tasks in tracked notes.</li>
<li><strong>Scan Interval (Minutes)</strong>: Set how often the plugin scans for tasks (e.g., every 5 minutes).</li>
<li><strong>Deduct Points for Unchecking Tasks</strong>: If enabled, you lose points for undoing task completion.</li>
</ul>
<hr>
<h3><strong>2.4 AI-Powered Task Scoring (LLM API)</strong></h3>
<ul>
<li><strong>Enable AI Analysis</strong>: The plugin can assess task difficulty and assign points using a local LLM (e.g., GPT-4).</li>
<li><strong>API URL &amp; Key</strong>: Set up access to your AI model (e.g., <code>http://localhost:1234</code>).</li>
<li><strong>Test Connection</strong>: Check if the API is working.</li>
<li><strong>LLM Model Selection</strong>: Choose a model for task analysis.</li>
</ul>
<hr>
<h3><strong>2.5 Rate Limiting (Prevent Overloading the API)</strong></h3>
<ul>
<li><strong>Enable Rate Limiting</strong>: Restricts how often the plugin sends requests.</li>
<li><strong>Requests Per Minute</strong>: Set a safe limit (e.g., 10 requests per minute).</li>
</ul>
<hr>
<h3><strong>2.6 Progress &amp; Achievements</strong></h3>
<p><img src="https://github.com/user-attachments/assets/696bf265-43e8-45a0-b3fd-efd448b8079b" alt="Plugin Settings 3"></p>
<ul>
<li><strong>View Stats</strong>: XP, level, tasks completed, and more.</li>
</ul>
<p><img src="https://github.com/user-attachments/assets/1519c7e9-371f-4708-84f2-9b29de329692" alt="Plugin Settings 4"></p>
<ul>
<li><strong>Achievements</strong>: Track your milestones (e.g., "Write 10,000 characters").</li>
<li><strong>Task Streaks</strong>: Shows your current and longest streak.</li>
</ul>
<hr>
<h3><strong>2.7 Inventory Tab </strong></h3>
<p><img src="https://github.com/user-attachments/assets/e2486557-cadf-43a2-83a4-94c974b55c49" alt="Plugin Settings 5"></p>
<ul>
<li><strong>Enable Inventory Tab</strong>: Unlocks the inventory tab (requires the <strong>Infinite Inventory</strong> item from the Store).</li>
</ul>
<hr>
<h3><strong>2.8 Reset &amp; Debug Options</strong></h3>
<ul>
<li><strong>Reset Completed Tasks</strong>: Clears completed task history.</li>
<li><strong>Reset Progress</strong>: Resets <strong>all</strong> XP, levels, and inventory (⚠️ irreversible).</li>
<li><strong>Enable Debug Mode</strong>: If you own the <strong>"Debugger" title</strong>, you can access debugging tools.</li>
</ul>
<hr>
<h2><strong>3. Customization</strong></h2>
<p><img src="https://github.com/user-attachments/assets/9df5faf9-7c4f-4b1f-a017-fd123c23a02f" alt="Plugin Settings"></p>
<hr>
<h2><strong>4. Commands &amp; Hotkeys</strong></h2>
<p><img src="https://github.com/user-attachments/assets/0284caf6-30c0-4dc6-8c24-4951e6b76e55" alt="Commands"></p>
<p>You can assign hotkeys to the following commands in <strong>Settings → Hotkeys</strong>:</p>

Command | Description
-- | --
Scan Completed Tasks | Finds and assesses completed tasks in tracked notes.
Open Inventory | Opens the inventory (if unlocked).
Open Store | Opens the in-game store where you can buy items.
Track Current Note | Adds a note to tracked tasks.
Remove Note from Tracking | Untracks a note.
Open Debug Menu | Opens debug tools (if you have the "debugger" title).


<hr>
<h2><strong>5. Features</strong></h2>

<h3><strong>5.1 Ribbon Buttons</strong></h3>
<p><img src="https://github.com/user-attachments/assets/c86ae63b-dca1-4849-9473-3d38264774b7" alt="Ribbon Buttons"></p>
<p>The ribbon consists of the following buttons:</p>
<p><strong>Open Stat</strong> - Opens Stat Card Menu.</p>
<p><strong>View Task Storage</strong> - Opens Task Log.</p>
<p><strong>Open Store</strong> - Open Item store to purchase items.</p>
<p><strong>Open Inventory</strong> - Opens the inventory tab if you have the required item.</p>
<p><strong>Scan for Tasks</strong> - Activate manual scanning.</p>
<p><strong>Request</strong> - Make a request to the LLM for a price.</p>
<p><strong>Refresh UI</strong> - Refresh UI elements (status bar) to update information if glitched out.</p>

<h3><strong>5.2 Status Menu</strong></h3>
<p><img src="https://github.com/user-attachments/assets/77746b12-4068-4379-a773-bb018115c84d" alt="Obsidian Status Menu"></p>
<p>Apart from serving as a status display, the Status Menu can be used to activate item effects.</p>
<p><img src="https://github.com/user-attachments/assets/02f1c94a-d1a1-4621-8edc-1ee30f13509e" alt="Status Menu"></p>

<h3><strong>5.3 Complete Tasks</strong></h3>
<p><img src="https://github.com/user-attachments/assets/77746b12-4068-4379-a773-bb018115c84d" alt="Complete Task"></p>
<p>Marked tasks are periodically scanned (only those in tracked files) but can be manually triggered using the command or ribbon button. Just make sure to give it a minute or two to log the status change.</p>
<p>If you want to use the LLM for the point assessment, just set the endpoint in the settings and ensure it is running. Point assignment changes with LLM quality. If the LLM is unavailable, it will fall back to the default point setting.</p>
<p>Completed tasks are logged (accessible from the ribbon) to keep track of rewarded tasks.</p>

<h3><strong>5.4 Store Purchase</strong></h3>
<p><img src="https://github.com/user-attachments/assets/74695918-590c-44f5-b978-7d0df86a1d2f" alt="Store Purchase"></p>
<p>You can purchase items using the points earned by completing tasks and leveling up. Some items unlock features such as Theme customization, LLM requests, and active effects (e.g., <strong>Infinite Inventory</strong> unlocks the inventory tab).</p>

<h3><strong>5.5 LLM Request</strong></h3>
<p><img src="https://github.com/user-attachments/assets/05fed3c9-d61a-49a6-bda3-393b1541f981" alt="LLM Request"></p>
![LLM Request](https://github.com/user-attachments/assets/f760a54e-1974-4d36-beb3-e101981c00ab)

<p>By default, LLM decides the point to be debited for completing the request. Request responses are saved in the folder <code>QuestLog</code>.</p>

<h3><strong>5.6 Theme Settings</strong></h3>
<p><img src="https://github.com/user-attachments/assets/63dc2a17-ccc5-4073-96f7-fd173b456b45" alt="Theme Settings"></p>
<p>There are a number of themes available for purchase from the Item Store. But you first need to purchase the Theme Toggler to enable this option. Themes only change the text flavor and not the color styles for now.</p>

<h3><strong>5.7 Custom Theme Using LLM</strong></h3>
<p><img src="https://github.com/user-attachments/assets/58ec0b99-4a66-4219-94dc-94f4016a1845" alt="Custom Theme Generation"></p>
<p>You can use the LLM to generate custom themes, but the success of the process depends on the LLM used. In my personal testing, it took me over five retries before getting a usable theme from a Llama 3B model with tool use.</p>
<p>Tool use is not exactly a requirement, but it does not hurt to have.</p>
<hr>
</ul>
<h2><strong>6. Achievements</strong></h2>
<ul>
<li>Unlock achievements for various milestones (e.g., <strong>Wordsmith</strong> for writing 10,000 characters).</li>
<li>When unlocked, achievements provide rewards like XP, points, or buffs.</li>
<li>View achievements in <strong>Settings → Gamify Plugin → Achievements</strong>.</li>
</ul>
<hr>
<h2><strong>7. FAQ</strong></h2>
<h3><strong>❓ How do I reset my progress?</strong></h3>
<ul>
<li><strong>Settings → Gamify Plugin → Reset Progress</strong></li>
<li>⚠️ WARNING: This will erase all XP, levels, and items!</li>
</ul>
<h3><strong>❓ How do I gain XP?</strong></h3>
<ul>
<li>Typing text in Markdown files (XP per character setting).</li>
<li>Completing <strong>[x] tasks</strong> in tracked notes.</li>
<li>Unlocking achievements and buying items.</li>
</ul>
<h3><strong>❓ Why do the tasks get assessed right after marking them complete?</strong></h3>
<ul>
<li>The initial plugin version did follow that logic but introduced some bugs with data saving. Currently, it is set to save periodically and on plugin unload. This could cause progress loss from sudden shutdown but till I find a workaround, it's what you get.</li>
</ul>
<h3><strong>❓ How do I unlock the inventory?</strong></h3>
<ul>
<li>You need the <strong>Infinite Inventory</strong> item.</li>
</ul>
<h3><strong>❓ How do I add custom items to the Store?</strong></h3>
<p>Custom items are saved in <code>QuestLog/StoreInventory/items.json</code>. You can modify this file to add custom items. An example item is provided. ⚠️ <strong>Warning:</strong> Use at your own risk. Custom effects may break your vault if used incorrectly.</p>
<h3><strong>❓ How do I add custom Achievements?</strong></h3>
<p>Achievements are saved in <code>QuestLog/Achievements.json</code>. Only one Achievement is added by default. You can download a more extensive list of Achievements and drop it into the <code>QuestLog</code> folder.</p> 
Populated Achievements List:

[Achievements.json](https://github.com/user-attachments/files/19324245/Achievements.json)

<h3><strong>❓ I keep failing to generate responses from LLM. What do I do?</strong></h3>
<p>Honestly, the LLM is a hit or miss depending on the model used. I've used LLaMA 3B models with some success. Most plugin commands require tool-use-capable models to work properly, but I've had it work even with models without it. Better models give better results (obviously). I've used LM Studio to provide the endpoints. In my opinion, using it with JIT model loading and auto-unloading enabled provides the best experience. As long as you select the model to use in the plugin settings, LM Studio will automatically load it and unload it after a timeout.</p>

![image](https://github.com/user-attachments/assets/f2637ffc-9a01-480e-9340-1dcdca892b67)

<h3><strong>❓ Why does my plugin settings look different from one in the demo?</strong></h3>
<p>I have admin mode activated to debug the plugin and some of the items and effects were enabled for convenience. You can unlock most of it if you're resourceful enough.</p>
<hr>
<p>This guide should help you get started! Let me know if you need more details. 🚀</p></body></html><!--EndFragment-->
</body>
</html>